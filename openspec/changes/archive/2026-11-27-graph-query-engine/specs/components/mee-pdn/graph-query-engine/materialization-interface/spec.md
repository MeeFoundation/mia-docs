# Materialization interface

> Proofread by Max. Edited since: the engine collects no garbage, a client clears up after itself (`unregister`, `clear_and_unregister`), and a subject is a node its client writes, named by zone, key and name, with a label; the edits await proofread.

## Purpose

The interface through which data enters the graph query engine's graph ([ADR-0019](../../../../architecture/adr/0019-pods-read-through-a-graph-query-engine.md)). Its clients are the producers of that data: [pod-tools](../../../../architecture/language/pod-tool.md) in the app, or any code that wants its data queryable through the ontology. A client registers, and then writes its data as nodes and relations, key by key, into partitions. The engine checks every write against the client's ontology, a second check, beside the client's own, that the client's data and its ontology agree. The engine is the passive side: it validates what it is given, stores it and answers queries over it. It calls no client, reads no record and decides nothing about when data arrives. Turning records into nodes, and deciding when to write them, is the client's.

The terms (client, kind, partition, zone, key, revision, node, relation, subject, claim) are defined in the engine's [vocabulary](../vocabulary.md). The app gives each pod a partition of its own. The graph values claims as data of high quality, and no client is obliged to make them. Clients understand each other's data through the types and relations their ontologies declare.

## ADDED Requirements

### Requirement: A client registers before it writes

A client SHALL register with a graph before it writes to it, with its kind and its ontology. Its kind tells it apart from every other client of that graph and names its zone in every partition. Its ontology is the types its zones hold, each marked embeddable or not (and, if possible, "embeddable how?"), and the relations its zones hold, each with its name, the type it leads from and the type it leads to. A registration SHALL hold for the graph it was made with alone. Registering a kind again with the ontology it holds SHALL change nothing. Registering it with another ontology SHALL replace the ontology it holds and keep its zones and their keys. The engine SHALL NOT check whether the new ontology still fits the data the kind holds, and SHALL take none of that data out: moving the kind's data to its new ontology is the client's, and a client that registers a change its data does not fit, and leaves the data as it was, is a defect of that client. A client whose new version stays compatible, such as notes 1.1 after notes 1.0, keeps its kind, its zones and its keys, and writes its data again under the new ontology. A version whose change its data does not fit is another client and registers under a kind of its own. The engine SHALL refuse a write from a kind that is not registered. A reader SHALL be told the ontology of every client registered with the graph.

**Example:** a notes pod-tool registers with Alice's graph.

| part | value |
|---|---|
| kind | `notes` |
| ontology | one type, `app:Note:v1`, embeddable, and no relation |

#### Scenario: A client registered while the app runs is read like any other

- **WHEN** a pod-tool the engine was not built with registers as `notes`, and writes the note "Ginger's flea treatment is due on the 3rd" into the partition of "Ginger"
- **THEN** a reader of that partition finds the note beside the data of the other clients, with nothing in the reader written for that pod-tool

#### Scenario: A reader is told every registered client's ontology

- **WHEN** two clients have registered with Alice's graph, and a reader of the partition of "Ginger" asks for the ontologies
- **THEN** it is told both, with their types and relations

#### Scenario: A kind registered again with another ontology keeps its zone

- **WHEN** `meds` has written 3 keys into the partition of "Ginger", registers again with the ontology it holds, then with its type marked embeddable, and writes the same 3 keys again
- **THEN** the first registration changes nothing; after the second, the graph holds the new ontology for `meds` and `meds` still holds its 3 keys, and the 3 keys written again are stored again rather than counted as unchanged

#### Scenario: A write from an unregistered kind is refused

- **WHEN** code that has not registered writes a node as the kind `meds`
- **THEN** the write is refused, and the graph holds nothing of it

### Requirement: A client writes a key at a time, and the engine calls no client

A client SHALL write its data under keys of its own choosing, one zone at a time. A write of a key SHALL replace everything that key held in the zone with the nodes and relations written, and removing a key SHALL take out everything it held. Replacing or removing a key SHALL take out its nodes, their values and its relations, and nothing else: a node under another key stays, whatever led to it or was about it. A reader SHALL see a key as it was before a write or as it is after, never part of each. A key written with the same nodes and relations it holds SHALL change nothing. The engine SHALL NOT call a client, read a record or a client's state, or change a zone except by a write to it.

**Example:** the notes pod-tool in the partition of "Ginger" writes each change as it has it.

| step | the pod-tool writes | the zone holds |
|---|---|---|
| Alice writes "vet on Friday" and "wet food at 07:30" | `n1` and `n2`, one node each | `n1` "vet on Friday", `n2` "wet food at 07:30" |
| Alice edits `n1` to "vet on Saturday" | `n1`, its new node | `n1` "vet on Saturday", `n2` "wet food at 07:30" |
| Bob's deletion of `n2` reaches Alice's phone | the removal of `n2` | `n1` "vet on Saturday" |

#### Scenario: A key written again is replaced whole

- **WHEN** a key whose node relates to another node is written again with the node holding a new value and no relation
- **THEN** the zone holds the node with its new value, and the relation is gone

#### Scenario: A removed key takes out what it held

- **WHEN** a client removes a key
- **THEN** the zone holds nothing for that key, and everything else in it stays

#### Scenario: The same write twice changes nothing

- **WHEN** a client writes a key with the nodes and relations it already holds
- **THEN** nothing is added, replaced or taken out

### Requirement: A client reflects its data in the structure that suits it

A write SHALL carry nodes and relations. Each node SHALL have a name of the client's choosing, unique within its key, a type its client's ontology declares, a value, its author and its time; it MAY name the device it was written on. The author is the member the client attributes the node to, and the engine stores it as given and checks nothing about it. A client that writes on a member's behalf names that member as the author, as the member's own writes do ([why](https://github.com/MeeFoundation/pod-ontologies/blob/main/assistant.md)). A node MAY carry a label, what its readers call it, stored as given. A node MAY name a subject, the node it is about, by its zone, key and name, in its client's own zone or another's, and a node that names one is a claim. A subject SHALL be a node like any other, written and removed by its client, usually of a subject type, whose value is `{}`; a claim whose subject is not written SHALL read as about nothing until it is. A node that names no subject SHALL be found, counted and followed like any other node. Each relation SHALL have a name its client's ontology declares, SHALL lead from a node of the same write, and SHALL lead to a node of the same partition, named by its zone, its key and its name, in the client's own zone or in another client's.

**Example:** a chat pod-tool declares the type `app:Message:v1` and the relation `follows`, from `app:Message:v1` to `app:Message:v1`. A pod-tool that reads text from photos declares `app:UnstructuredText:v1` and the relation `read-from`, from `app:UnstructuredText:v1` to `app:Attachment:v1`. In the partition of "Ginger":

| zone | key | what is written |
|---|---|---|
| `notes` | `ginger` | the node `ginger`, a `mee:Subject:v1` labelled "Ginger", with the value `{}` |
| `notes` | `n1` | the node `n1`, an `app:Note:v1` by Alice, "flea treatment on the 3rd", about the node `ginger` under the key `ginger` |
| `chat` | `m1` | the node `m1`, an `app:Message:v1` by Alice, "vet on Friday?", about no subject |
| `chat` | `m2` | the node `m2`, an `app:Message:v1` by Bob, "I'll take her", about no subject, and `m2` `follows` the node `m1` under the key `m1` |
| `photos` | `p7` | the node `p7`, an `app:Attachment:v1`: Alice's photo of the vet's invoice |
| `ocr` | `t1` | the node `t1`, an `app:UnstructuredText:v1` read from `p7`, and `t1` `read-from` the node `p7` under the key `p7` of the zone `photos` |

#### Scenario: Messages are read with no subject

- **WHEN** the chat pod-tool writes two messages as the nodes `m1` and `m2`, with `m2` following `m1`
- **THEN** a reader finds both by their type, follows `m2` to `m1`, and finds no claim among them

#### Scenario: A claim about a subject not written is about nothing until it is

- **WHEN** the notes pod-tool writes the note `n1` about Ginger before any client has written the subject Ginger, and the subject is written later
- **THEN** `n1` reads as about nothing, with no subject read, until the subject is written, and then reads Ginger with no write of its own

#### Scenario: A subject is named by its own node

- **WHEN** two notes are about Ginger, and the client that wrote the subject writes its key again with the label "Ginger Snap"
- **THEN** both notes read their subject as "Ginger Snap", with no note written again, and the subject keeps its id

#### Scenario: A relation leads into another client's zone

- **WHEN** the text node `t1` of the zone `ocr` is `read-from` the photo `p7` of the zone `photos`
- **THEN** a reader of the partition follows `t1` to `p7`

#### Scenario: The author is the one the client names

- **WHEN** a client writes a node with Bob as its author, and Alice reads its zone
- **THEN** the node's author is Bob, and its client is the one whose zone it is in

### Requirement: The engine gives every node its id

The engine SHALL give each node its id: random, made on the device that holds the graph and derived from nothing a client or a member writes, the first time a key holds a node of that name. A node SHALL keep its id while its key holds it, through every write of the key again. A node that leaves its key and comes back, and every node of a graph made again, SHALL get a new id. The same name under two keys of a zone SHALL be two nodes, each with an id of its own, and a relation SHALL lead to its target by the target's zone, key and name, never by its id. An id serves to move between nodes while they are read; whatever is kept longer, or shown to another member or device, SHALL name a node by its kind, key and name, which the [queries](../queries/spec.md) find it again by. The generated node id is therefore not used for creating references, since it is not considered a stable id.

**Example:** in Alice's graph of "Ginger", Info writes Alice's claim under the key `c-7f3a` with the name `c-7f3a`, and the graph gives it the id `3f9c…`. Alice edits the claim, the key is written again, and the claim keeps `3f9c…`. Bob writes a claim of his own under the key `c-b0b1`, reusing the name `c-7f3a`: it gets an id of its own, and both claims are stored. On Bob's laptop, Alice's claim has another id.

#### Scenario: The same name under two keys is two nodes

- **WHEN** the notes pod-tool writes the key `a` holding the note `n1`, by Alice, and the key `b` holding a note also named `n1`, by Bob
- **THEN** nothing is left out, each key holds its own `n1` under an id of its own, and removing `b` leaves `a`'s `n1` as it was

#### Scenario: A node keeps its id while its key holds it

- **WHEN** the key `a` is written holding `n1`, then written again holding `n1` with a new value and `n2`, then holding `n2` alone, then holding `n1` and `n2`
- **THEN** `n1` keeps its first id through the second write, `n2` keeps its id throughout, `n1` comes back under a new id, and another graph written the same gives `n2` another id

#### Scenario: A relation follows its target written again

- **WHEN** the message `m2` follows `m1`, and the key `m1` is removed and written again
- **THEN** `m2` follows nothing in between, and follows `m1` again once it is written, under its new id

### Requirement: A client reads what its zone holds

The keys a zone holds SHALL be read by naming its kind and its partition, each key with the revision it was written with, where it was written with one, and no key of another zone. A revision is the client's own string, and the engine stores it as given and gives it no meaning. The engine authenticates no caller: a kind tells clients apart and proves nothing, so whoever names a kind reads that zone's keys, as whoever names a partition reads it through a handle. The graph is kept across restarts ([storage](../storage/spec.md)), so this is how a client brings its zone in step with its data after a start: it writes the keys whose revision moved, and removes the keys it no longer holds.

**Example:** after a restart, the notes pod-tool of "Ginger" holds `n1` at revision 4 and `n3` at revision 1. The graph holds `n1` at revision 3 and `n2` at revision 2. The pod-tool writes `n1` and `n3`, and removes `n2`.

#### Scenario: A client reads its keys and their revisions

- **WHEN** a client writes the keys `n1` at revision 3 and `n2` at revision 2 into a partition, and another client writes `m1` into the same partition
- **THEN** the first client reads `n1` at 3 and `n2` at 2, and no `m1`

### Requirement: What does not fit is left out and reported

The engine SHALL leave out of the graph, and report to the writer as left out:

- a node whose type its client's ontology does not declare or the registry does not hold, or whose value does not fit its type's shape, as the [ontology registry](../ontology-registry/spec.md) checks it;
- a node whose name its write holds twice;
- a relation its client's ontology does not declare, and a relation that leads from a node left out or from a node of another type than the one it declares.

What is left out SHALL NOT keep out the nodes and relations written beside it. A relation whose target is not in the graph, or is neither of the type it declares nor of a type that extends it, SHALL be kept, and SHALL lead to nothing until a target of that type is written.

**Example:** a medication pod-tool writes 12 keys, one node of `mee:PetMedicationRecord:v1` each, where the node of key 5 has `{"medication": "not a list"}` for its value and the node of key 6 the type `mee:NoSuchType:v1`. 10 nodes are stored, and the writer is told that keys 5 and 6 were left out, and why.

#### Scenario: Two nodes that do not fit are left out and the other ten are stored

- **WHEN** a client writes 12 keys, one whose node's value does not fit its type and one whose node's type the registry does not hold
- **THEN** 10 nodes are stored, and the writer is told which 2 were left out

#### Scenario: A time that is not a time costs its own node alone

- **WHEN** a client writes 12 calendar events, in one bulk write and key by key, and the event `e05` starts `next Tuesday`
- **THEN** 11 events are stored and `e05` is reported as left out, and once `e05` is written starting `2026-11-28T10:00:00Z` it is stored

#### Scenario: A relation to a node not yet written leads to nothing until it is

- **WHEN** the text node `t1` of the zone `ocr` is written `read-from` the photo `p7`, and the zone `photos` holds nothing yet
- **THEN** `t1` is in the graph, its relation leads to nothing, and it leads to `p7` once the photos pod-tool writes it

### Requirement: Many keys written at once load in bulk

A write of many keys at once into zones that hold nothing yet SHALL load in one bulk load when it brings at least 32 nodes; every other write SHALL be applied key by key, each key in a transaction of its own. A bulk load and the same keys written one at a time SHALL give the same graph. A bulk load that fails SHALL leave nothing it wrote, the subjects it made among them, and its keys SHALL then be applied one at a time, with no smaller bulk load tried first, into the graph writing them one at a time gives.

**Example:** with the threshold set to 10, a client writes the keys of five partitions at once, 4 nodes each, into zones that hold nothing yet. None reaches 10 alone; together they bring 20, and load in one bulk load. Each partition then reads the same nodes, relations and subjects as in a graph the same keys were written to one at a time.

#### Scenario: A backlog loads in bulk

- **WHEN** a client writes 40 keys at once into a zone that holds nothing yet, at a threshold of 10
- **THEN** all 40 load in one bulk load, and read back oldest first, each as it was written

#### Scenario: Many small zones load together

- **WHEN** a client writes 4 keys each into five zones that hold nothing yet, at once, at a threshold of 10
- **THEN** their 20 nodes load in one bulk load, and each zone reads as it does when its keys are written one at a time

#### Scenario: Bulk-loaded and key-by-key are the same graph

- **WHEN** the same 40 keys, with relations between their nodes, are written in bulk into one graph and one at a time into another
- **THEN** both return the same nodes, relations, subjects, finds and counts

#### Scenario: A bulk load that fails after writing leaves nothing

- **WHEN** 40 claims about 5 subjects are written at once into a zone that holds nothing yet, at a threshold of 10, and the bulk load fails after its subjects and nodes are written
- **THEN** the 40 keys are applied one at a time, each claim is read once, and the claims and the 5 subjects, each with its type, read as they do in a graph the keys were written to one at a time

#### Scenario: A bulk load that cannot stage its files falls back to one key at a time

- **WHEN** 40 notes are written at once into a zone that holds nothing yet, at a threshold of 10, and the graph's directory cannot hold the bulk load's files, as on a full disk
- **THEN** the 40 keys are applied one at a time, and each note is read once

### Requirement: Partitions are the application's

Every write SHALL name the partition it is in, and the engine SHALL give a partition no meaning beyond keeping it apart from the others: it does no sync and knows no members. What partitions stand for is the application's: a pod each, a person's private data, or one partition for everything. The engine's interface MAY call its partitions pods. Data some readers may not read SHALL be written to a partition of its own, which their handles are not made for, or not written to the graph at all; the engine SHALL have no access rule of its own on a node or a zone. The same key and name in two partitions SHALL be two nodes.

**Example:** the app gives each pod a partition of its own and writes a pod's data only into the graphs of that pod's members. The product has no direct messages, so no node of a pod is for some of its members alone ([why](https://github.com/MeeFoundation/pod-ontologies/blob/main/notes/2026-11-27-no-direct-messages.md)); data that were would go into a partition of its own, read only by the handles made for it. A pod-tool that keeps some of its data from the pod's other pod-tools does not write it to the graph.

#### Scenario: The same name in two partitions is two nodes

- **WHEN** a client writes a node `n1` into the partitions `a` and `b` of one graph
- **THEN** each partition reads its own `n1`, and removing the key of `n1` in `a` leaves `b`'s

### Requirement: A client clears up after itself, and the engine collects no garbage

The engine SHALL take nothing out of the graph by a rule of its own: a node SHALL stay until the client that wrote it takes it out, whatever other nodes still lead to it or are about it. A client SHALL take out what it wrote by writing a key again, by removing a key, or by clearing everything it wrote. Unregistering a client SHALL drop its registration alone, and what it wrote SHALL stay until it is removed. Clearing and unregistering a client SHALL take out everything it wrote, in every partition, and drop its registration, in one transaction; what other clients wrote SHALL stay, their relations and claims into its zones included. Removing a partition SHALL take out everything in it, every client's zone, and every client SHALL stay registered. The graph SHALL name the partitions it holds anything in, so the application finds those it no longer needs. Every removal is a call that a client or the application makes: a client that leaves calls the engine to say so, and the engine SHALL NOT find out by itself that a client has left.

**Example:** Alice's app drops its medication pod-tool, the notes pod-tool takes out what it wrote one key at a time, and Alice leaves the pod "Travel".

| who calls what | the graph |
|---|---|
| the app calls `clear_and_unregister("meds")` | holds no medication record in any partition; the notes stay, and so does the subject Ginger the notes pod-tool wrote |
| the notes pod-tool removes each of its keys, then calls `unregister("notes")` | holds no note, and no registration of `notes` |
| the app removes the partition of "Travel" | holds nothing of "Travel"; "Ginger" and every registration stay |

#### Scenario: A client cleared and unregistered leaves nothing anywhere

- **WHEN** `meds` has written into "Ginger" and "Travel", `notes` into "Ginger", `pets` the subjects of "Ginger", and `meds` is cleared and unregistered
- **THEN** no medication record is read in either partition, the notes and the subjects are, the graph names "Ginger" alone, and a write from `meds` is refused

#### Scenario: An unregistered client leaves what it did not remove

- **WHEN** `notes` removes its keys and unregisters, and `meds` unregisters with its keys still written
- **THEN** no note is read, the medication records are, and clearing `meds` takes them out

#### Scenario: A subject stays until its client removes it

- **WHEN** the only claim about Ginger is removed
- **THEN** the subject Ginger is still found, with no claim about it, and it is gone once the client that wrote it removes its key

#### Scenario: A removed partition leaves nothing

- **WHEN** the graph holds "Ginger" and "Travel", and the partition of "Ginger" is removed
- **THEN** the graph names "Travel" alone, "Ginger" holds no node or key, "Travel" reads as before, and `notes` writes into "Ginger" again with no new registration

### Requirement: The engine depends on no client

The engine SHALL carry no client: every node and relation in its graph SHALL have been written by a client registered through this interface. With no client registered, the engine SHALL load its registry and answer every query, with nothing to read.

**Example:** the engine opened with no client. A reader gets the shape of `mee:PetMedicationRecord:v1`; a find of that type in the partition of "Ginger" returns no nodes, and its count is 0. A pod-tool registers and writes, and the next read finds its data.

#### Scenario: The engine answers with no client registered

- **WHEN** the engine runs with no client registered, and a reader asks for a type's shape and for the nodes of a partition
- **THEN** it gets the shape, and no nodes
