# Mergeable-documents

> Created by Claude; not proofread yet.

## Purpose

How a pod-tool reads the mergeable-documents of its own format among every mergeable-document a pod holds ([ADR-0023](../../../../architecture/adr/0023-pod-tools-every-host-shares-are-part-of-the-platform.md)). The record store labels a record by its kind alone, and any member may append an operation to any mergeable-document ([pdn-node pods](../../pdn-node/pods/spec.md)). So a pod-tool recognises its documents by what their operations say, and counts what it cannot read rather than guessing at it. A pod-tool reaches the record store through an interface its host provides: one identity's access to one pod, writing every record under that identity's own name.

## ADDED Requirements

### Requirement: A document is of a format by its placer's header

A mergeable-document SHALL be of a format when an operation written by the member the record is placed under decodes as that format's header. The first such operation SHALL be the document's header. Every other operation that decodes as one of the format's operations SHALL be the document's, with its writer, in the order the record store lists them. An operation off the format, a header written by any other member, and a header after the first SHALL be counted as malformed and SHALL count for nothing else.

**Example:** in pod "Ginger", Alice places the mergeable-document "milk, eggs", whose first operation is no note header, and the note "Groceries", whose first operation is a note header; she appends "not a note operation" to the note. Bob then appends a note header to each document.

| document | read as a note |
|---|---|
| "milk, eggs" | none: its placer wrote no note header, and Bob's header is not the placer's |
| "Groceries" | the note "Groceries", with 2 operations counted as malformed: Alice's operation off the format and Bob's header |

#### Scenario: A member's header does not make another member's document a note

- **WHEN** Alice places a mergeable-document of another format and a note, appends an operation off the note format to the note, and Bob appends a note header to each
- **THEN** Alice's notes are "Groceries" alone, with 2 operations counted as malformed

### Requirement: A pod-tool reaches a pod's record store through its host

A pod-tool SHALL read and write a pod's records only through the interface its host provides for one identity in one pod: place a record of a kind, append an operation to a mergeable-document, read a record's payload, read a mergeable-document's operations each with its writer, and list the pod's records. Every record and operation SHALL be written under that identity's own name. A pod-tool SHALL depend on no host.

**Example:** on Alice's phone, the host gives the notes pod-tool Alice's access to pod "Ginger", over the runtime's pods service. Every operation the notes pod-tool writes is under Alice's name, and every operation it reads comes with its writer, Alice or Bob.

#### Scenario: Two members edit one document through their hosts

- **WHEN** Alice places a note in a pod through her access, and Bob, a member of the pod on the same node, appends an operation to it through his
- **THEN** both read the note with both operations, each under the name of the member that wrote it
