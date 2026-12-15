# Notes

> Created by Claude; not proofread yet.

## Purpose

What a note is and how every reader folds it into the same text ([ADR-0023](../../../../architecture/adr/0023-pod-tools-every-host-shares-are-part-of-the-platform.md)). A note is a text the members of a pod edit together: a [mergeable-document](../mergeable-documents/spec.md) whose first operation is a header with its title, and whose other operations are batches of edits. Each character the note ever held is a node of a causal tree: an insert hangs a run of characters after the character it was typed after, a delete hides characters and keeps them in the tree, and a style step sets one attribute of some characters. The text is a walk of the tree, ordered by Lamport clocks, so it reads the same on every device whatever order the batches arrived in, and no wall clock orders anything. Rich text has three attributes: bold, italic and underline.

## ADDED Requirements

### Requirement: A note's operations have one layout

A note's operations SHALL have the layout below, version 2, integers big-endian. An operation off the layout in any byte, trailing bytes included, SHALL be malformed, and a writer SHALL write no operation a reader would refuse.

Every operation starts with:

| offset | size | field |
|---|---|---|
| 0 | 4 | magic `NOTE` |
| 4 | 1 | version, 2 |
| 5 | 1 | kind: 0 header, 1 batch |

A header goes on with the time it was placed, a u64 of milliseconds since 1970 by the placer's clock, and then the title: 1 to 200 bytes of UTF-8 with no control character. The title does not change.

A batch goes on with:

| size | field |
|---|---|
| 16 | batch id, random |
| 8 | time: milliseconds since 1970 by the writer's clock |
| 2 | step count, at least 1 |
| … | the steps |

A step is its kind's byte and then:

| kind | fields |
|---|---|
| 0 insert | Lamport u64, parent, style u8 (bits: 1 bold, 2 italic, 4 underline; no other bit), text: u32 length and UTF-8, not empty |
| 1 delete | span count u16, at least 1, then the spans |
| 2 style | Lamport u64, attribute u8 (0 bold, 1 italic, 2 underline), on u8 (0 or 1), span count u16, at least 1, then the spans |

A parent is the byte 0 for the start of the note, or the byte 1, a batch id and a u32 scalar index. A span is a batch id, a u32 first index and a u32 end index, which is exclusive and greater than the first.

**Example:** the header of the note "Trip", placed at 1,761,670,000,000 ms, is the 18 bytes `4e4f5445 02 00 0000019a2bb6ed80 54726970`: magic, version, kind, time, title.

#### Scenario: The shared vectors read alike

- **WHEN** the 26 operations of the shared vectors are decoded
- **THEN** the header and the batch decode as the operations they name and encode back to the same bytes, and each of the 18 malformed operations is refused

#### Scenario: A writer writes no operation a reader would refuse

- **WHEN** a batch with an insert of no text, a batch with an empty span, a batch with no step, and a header with a title of 201 bytes are encoded
- **THEN** none is encoded

### Requirement: Every reader folds a note into the same text

A reader SHALL fold a note's batches into its text by these rules, and the text SHALL be the same whatever order the batches arrived in:

- A character is one Unicode scalar, named by its batch's id and its index among the scalars the batch inserted, counted across its insert steps in order.
- An insert step hangs its run after its parent: the run's first scalar is a child of the parent, and each following scalar a child of the one before it.
- The text is a depth-first walk of the tree from the start. A character's children go newest first, by Lamport, then batch id, then the step's index in its batch.
- A delete step hides the characters of its spans, and they stay in the tree: a later insert may hang off a hidden character.
- Each attribute of each character is a register of its own, set by the newest style step on it, by Lamport, batch id and step index. An insert's style holds until a style step on that attribute.
- A span reaches only the characters its batch inserted.
- A run whose parent is not held stays unseen until it is.
- A batch id met twice counts the first time only, in the store's order.

A new step SHALL take a Lamport one above the greatest the writer has seen in the note.

**Example:** Alice writes "Hello world" in batch A with Lamport 1. Bob, having read it, inserts "brave " after the space, with Lamport 2, while Alice, before reading Bob's insert, makes "world" bold with Lamport 2. The space now has two children, Bob's "brave " and the rest of Alice's run, and Bob's is newer, so every reader shows "Hello brave world" with "world" in bold.

#### Scenario: The shared folds read alike in either order

- **WHEN** each of the 6 shared folds is folded in the order given and in reverse
- **THEN** both orders give the fold's text and its style per character

#### Scenario: Concurrent styles on one text both hold

- **WHEN** one writer makes "world" bold and another makes it italic, each with Lamport 2, and the steps arrive in either order
- **THEN** every character of "world" is bold and italic

#### Scenario: The later style step on one attribute wins

- **WHEN** a style step with Lamport 3 turns bold off "ab" and one with Lamport 2 turns it on, arriving in either order
- **THEN** "ab" is not bold

#### Scenario: Two members editing one note read the same text

- **WHEN** Alice writes "Hello world" in a note of a pod, and once Bob has read it, Alice makes "world" bold while Bob inserts "brave " after the space
- **THEN** both read "Hello brave world" with "world" in bold

### Requirement: An editor's changes become steps

A writer SHALL turn an editor's changes into the steps of the batch being typed, and a batch SHALL go out as one operation:

- A replaced range becomes a delete step for the characters it held, and an insert step after the character before it.
- A key typed right after the batch's last character, with no newer step seen since, extends that insert step rather than adding one.
- A change of style becomes one style step per attribute and value that changed, for the characters it changed on. An attribute the change did not touch is not written.

A batch SHALL be due from 1,000 steps or 256 KiB on, whether or not the editor paused. A batch over 1,048,576 bytes, what one operation of a mergeable-document takes on a phone, SHALL NOT be written. When a batch goes out otherwise, and how a failed write is tried again, are the host's.

**Example:** Alice types "Hello" key by key after the start of an empty note. Her batch holds one insert step, of "Hello" with Lamport 1, rather than five.

#### Scenario: Keys typed in a row extend one step

- **WHEN** a writer types "H", "e", "l", "l" and "o", each after the one before
- **THEN** the batch holds one insert step of "Hello"

#### Scenario: A step after a remote edit takes a greater Lamport

- **WHEN** a writer types after reading a batch whose greatest Lamport is 4
- **THEN** the new step's Lamport is greater than 4, and its text comes before the earlier text at the same place

#### Scenario: A restyle writes only what changed

- **WHEN** a writer makes "ab", plain, bold
- **THEN** the batch holds one style step, bold on, and the text folds as bold "ab"

#### Scenario: A replacement deletes and inserts

- **WHEN** a writer replaces the "a" of "cat" with "u"
- **THEN** the note folds as "cut" in either order of the two batches

#### Scenario: A batch over one write is refused

- **WHEN** a writer types a run of 1,048,576 scalars in one batch and writes it
- **THEN** the batch is due, the write is refused as too large, and the note holds its header alone
