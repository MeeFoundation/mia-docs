# Design: pod-tools

> Created by Claude; not proofread yet.

## Context

The record store keeps a pod's records, and the pods service hands them out with their writers and no meaning ([pdn-node pods](../../specs/components/mee-pdn/pdn-node/pods/spec.md)). The graph query engine holds what pod-tools reflect into it and reads no record ([ADR-0019](../../specs/architecture/adr/0019-pods-read-through-a-graph-query-engine.md)). [ADR-0023](../../specs/architecture/adr/0023-pod-tools-every-host-shares-are-part-of-the-platform.md) puts the pod-tools that hosts share into the platform, between the two. Two of them exist already, each inside an application: notes, as a mergeable-document format with a written specification and shared test vectors, and Info, as claims written into the record store and reflected into the graph by an application's own catch-up.

## Goals / Non-Goals

**Goals:**

- One crate that any host links, with notes and Info, and the reading of mergeable-documents they rest on.
- The note format read and written byte for byte as the existing implementation does, held to it by the shared vectors.
- Info's claims on the platform's own claim kind, reflected into the graph by Info itself.

**Non-Goals:**

- A change to the record store, the pods service or the graph query engine.
- A merge for content other than notes, a bound on a note's history, and deletion.
- Anything a person or a model sees.

## Decisions

### D1: One crate, reaching the record store through the host

`crates/pod-tools` holds the three capabilities as modules: `mergeable`, `notes` and `info`. It reaches a pod's record store through the `Records` trait: one identity's access to one pod, with place, append, read, operations and list. The host implements it over the runtime's pods service, or over whatever store it has. The crate depends on `pdn-types`, for the record kinds and references, and on the graph query engine. Its tests implement the trait over a real runtime.

**Example:** on Alice's phone the host implements `Records` for Alice in pod "Ginger" with five calls of `PodsService`: `put_record`, `append_op`, `read`, `read_ops` and `list_records`. A test does the same in about 50 lines (`tests/common/mod.rs`).

**Rejected alternatives:**

- The crate calls the runtime's pods service itself.
  - **Cons:** every host that links the crate builds the runtime, and a host with records elsewhere, such as an application's own prototype store, cannot use it.
- A crate per pod-tool.
  - **Cons:** three components in one change, and the reading of mergeable-documents split from the formats that use it.

### D2: A document is of a format by its placer's header

A pod-tool finds its documents among every mergeable-document of the pod by their operations: a document is of a format when its placer's first operation of that format is a header. Every other operation that decodes is the document's, with its writer, in the store's order. A header by another member, a second header and an operation off the format are counted as malformed. Finding a format's documents reads every operation of every mergeable-document in the pod, since the store labels a record by its kind alone.

**Example:** Bob appends a note header to Alice's shopping list, a mergeable-document of another format. Every reader still reads the list as no note, since Alice, its placer, wrote no note header; Bob cannot turn another member's document into a note.

**Rejected alternatives:**

- Any member's first header marks the document.
  - **Cons:** any member could turn another application's document into a note.
- A record kind of its own for each format.
  - **Cons:** a change to the record store, which ADR-0023 keeps free of formats.

### D3: A note is a causal tree of characters, ordered by Lamport clocks

A note's text is the fold of its batches, as the notes capability states: each character a node hung after the character it was typed after, children newest first by Lamport, batch id and step, deleted characters hidden and kept, each attribute of each character a register the newest step wins. Each operation carries what it depends on: an insert names its parent, a span names its characters, and a step whose parent is not held stays unseen until it is. No wall clock orders anything. The format is the existing implementation's, version 2, byte for byte, and `tests/vectors/notes.txt` holds the shared vectors every implementation reads alike.

**Example:** Alice and Bob each type at the end of "Hello" while offline, Alice " world" and Bob " there". Each person's run stays whole, since each of their characters hangs after their own previous one, and the two runs sort as blocks: every reader shows "Hello there world" or "Hello world there", the same on every device, by which run has the greater Lamport and batch id.

**Rejected alternatives:**

- An existing CRDT library, such as Automerge, yrs or Loro.
  - **Pros:** a proven merge with documented semantics.
  - **Cons:** its change format replaces the note format, so the existing implementation and every note written with it no longer read; a new dependency under the supply-chain rules.
- An order by the writers' clocks.
  - **Cons:** a clock minutes behind puts its edits in the wrong place, and two clocks that disagree put one edit in two places.

### D4: The merge runs in the pod-tool on every reader

The fold runs in the notes pod-tool, on each reader, from the operations the reader holds and the batches it has written but not read back yet. The platform below stays as it is: the pods service hands out operations, and the crate folds them. A note keeps every operation for as long as the pod lives.

**Example:** Alice's phone holds 120 batches of the note "Trip" and has 1 more she typed a second ago that has not come back from the store. The notes pod-tool folds the 121, and Alice sees her own typing at once.

**Rejected alternatives:**

- The pods service, or pdn-layer, merges and hands out a document's state.
  - **Cons:** the layers that sync records learn every format, against ADR-0023.

### D5: Info's claim is a record of the claim kind

Info places each claim as one record of the platform's claim kind, which is placed once, as a claim is made once. The payload is a JSON object marked `info/1`, holding the claim's id, its subject, its type, its value, and its time and device as the writer gives them, since the pods service hands out a record's writer and payload alone. The writer is the record's member, which the store sets, so a claim cannot say another member made it. A claim record of another format is left alone.

**Example:** Alice's claim that Ginger takes Clavamox is one claim record under Alice's name, about 300 bytes, well under the 1,048,576 a claim takes on a phone.

**Rejected alternatives:**

- An immutable-document wrapped in an envelope of the application's, as the existing implementation stores it.
  - **Cons:** an application's workaround moves into the platform, and a claim then reads as some other kind of record.

### D6: Info reflects its own claims

Info writes its claims and their subjects into the graph itself (`Info::catch_up`): every claim of Info's the pod holds into its zone, `info`, the newest record of a claim id standing, and every subject into a zone of its own, `info:subjects`, as its newest claim names it. A key's revision is the record it stands on, so a key already written is not written again. `Info::make` places a claim and then catches up, so its writer reads it at once. When Info catches up after a start, and after records arrive, is the host's.

**Example:** Bob's phone receives Alice's claim. The next time Bob's host calls `catch_up`, Info reads the pod's claim records, finds one whose record its zone does not hold yet, and writes it with its subject; the claims already written are left as they are.

**Rejected alternatives:**

- The application's catch-up, shared by all its pod-tools, keeps writing Info's zone.
  - **Cons:** Info's reflection then depends on code outside the platform, and every host has to carry it.

### D7: What stays with the host

The host gives Info the ontology's types a claim can carry and the default subject type (`Types`), decides when a batch goes out beyond its being due and when Info catches up, retries a failed write, and builds its screens and its tools for a model over the typed interface. A note is not reflected into the graph: its type belongs to an application's ontology.

**Example:** pdn-agent passes the `mee:` entity types with fields and `mee:Subject:v1`, flushes a note's batch after a pause of a second, and offers Info's `find_claims` and `make_claim` to its model, each a call of the crate.

**Rejected alternatives:**

- The crate carries an ontology and a note type.
  - **Cons:** the platform takes on an application's types, which the graph query engine keeps out too.

## Operating conditions

- **Several devices of one member**: each writes under the member's name with its own author; a note's batches carry random ids, so two devices' batches never collide, and the fold takes them as any two writers'.
- **An unstable connection**: a batch whose parent has not arrived stays unseen until it does; a claim another member made is reflected when it arrives and Info catches up.
- **Clocks that disagree**: a note's order uses no clock. Of two records of one claim id, the one with the later writer's clock stands, so a writer whose clock is ahead wins.
- **A restart**: nothing is kept in memory but the batch being typed, which the host writes before it quits; the graph is caught up from the records again.
- **A membership that moves**: the record store keeps a departed member's operations and claims, and the pod-tools read them as any other.

## Risks / Trade-offs

- Every read of a pod's notes reads every operation of every mergeable-document in the pod, and every catch-up reads every claim record. Fine for hundreds of each; thousands will show.
- Info catches up one pod at a time, so many small pods new to a graph load key by key even where together they are over the graph query engine's bulk threshold. Five new pods of 4 claims each write 20 nodes one key at a time, where pdn-agent's own catch-up, before it moved onto the crate, loaded them in one bulk load.
- Two members who make a claim under the same id at once each place a record; one stands, by the writers' clocks, and the other is kept and not read.
- A host in another language reads notes only through its own implementation, held to this one by the shared vectors alone.

## Migration Plan

pdn-agent, where Info's prototype lives, moves onto the crate: its Info becomes the crate's, and its own copy is deleted once its tests pass against it. Its claims, written as immutable-documents, are not read by the crate: the prototype's pods start empty again.

## Open Questions

None blocking.
