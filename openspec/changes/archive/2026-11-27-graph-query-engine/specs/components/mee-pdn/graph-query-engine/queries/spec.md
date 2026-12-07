# Queries

> Proofread by Max. Edited since: the engine's vocabulary is linked, a filter value its field could not hold is refused, a subject is a node its client writes, read with its label, a filter compares as its field's type, a limit of 0 finds nothing, a timestamp reads back in UTC, nodes are ordered by partition, kind, key and name after time, and a node is found again by its key and name; the edits await proofread.

## Purpose

What the graph query engine answers, and for whom ([ADR-0019](../../../../architecture/adr/0019-pods-read-through-a-graph-query-engine.md)). A reader reads through a handle, made for one or several partitions and fixed when it is made. Which handles a reader gets is the application's access design: the app gives a pod's screens and [pod-tools](../../../../architecture/language/pod-tool.md) a handle on that pod's partition, and a question across a person's pods a handle on all of them. A handle reads every client's zone in its partitions; a query can narrow to one client's zone, to ask what that client wrote. Through a handle the reader finds, counts and pages through nodes, follows their relations, and reads the subjects claims are about. Every query runs in the graph, and every result says where it is from. Terms as in the engine's [vocabulary](../vocabulary.md).

## ADDED Requirements

### Requirement: A handle reaches only the partitions it was made for

A handle SHALL read only the partitions fixed when it was made, whatever else the graph holds, and SHALL read every client's zone in them. Which partitions a handle is made for is the application's. The same node id in two partitions SHALL be two nodes, each read only through its own partition.

**Example:** the app gives each pod a partition. "Ginger" (pod-tools `notes` and `meds`) has Alice, Bob and Dan as members; "Travel" (`notes`) has Alice alone. Bob has written the note "vet on Friday" in "Ginger", Dan a medication record for Ginger, and Alice "passport in the top drawer" in "Travel".

| reader | handle on | reads |
|---|---|---|
| Alice in pod "Ginger" | "Ginger" | "vet on Friday" and the medication record |
| Alice in pod "Travel" | "Travel" | "passport in the top drawer" |
| a question across Alice's pods | "Ginger" and "Travel" | all three |
| Dan in pod "Ginger", on his phone | "Ginger" | "vet on Friday" and the medication record, as Alice does |

#### Scenario: A handle on one pod reads that pod alone

- **WHEN** Alice's graph holds the partitions of "Ginger" and "Travel", and she reads in pod "Ginger" through the handle the app gives that pod
- **THEN** every node and subject she reads is in "Ginger"

#### Scenario: A handle across pods reads the partitions it was made for and no other

- **WHEN** Alice's graph holds three partitions, and a question across her pods reads through a handle made for two of them
- **THEN** it reads the nodes of both, each with its partition, and nothing of the third

#### Scenario: A client reads every client's zone in its pod

- **WHEN** the `meds` pod-tool reads in pod "Ginger" through the handle on "Ginger", and the `notes` zone holds "vet on Friday"
- **THEN** it reads the note, though the note is not in its own zone

#### Scenario: Two partitions with the same names keep them apart

- **WHEN** partitions `a` and `b` in one graph hold nodes under the same keys and names
- **THEN** each reads its own nodes and subjects alone, and `b` has no node `claim020` whatever `a` holds

### Requirement: Nodes are found and counted by type, field, subject and client

A find SHALL return the nodes in scope, oldest first by time and then by partition, kind, key and name: of the query's type and matching every one of its filters when a query is given, about one of the given subject nodes, by their ids, when subjects are given, in one client's zone when a kind is given, and at most the query's limit, 50 when the query sets none and none when it is 0. A filter whose value its field could not hold, by the check the [ontology registry](../ontology-registry/spec.md) makes, SHALL be refused when the query is made, naming the field. A find by subject SHALL return claims alone, since no other node is about a subject. A filter follows a path of fields into the node's value and compares the value at its end: equal to, greater than, at least, less than or at most a given value, or, for a list, holding it. A filter SHALL compare as its field's type and convert nothing: a number as a number, a date as a date, and a timestamp as an instant, whatever its offset. A value that is not of the field's type SHALL match nothing. A query's own check of a document SHALL keep the same nodes the graph's filter keeps. A count SHALL return how many nodes in scope match the query, reading no value.

**Example:** in partition `p`, the client `pets` has written 6 subjects, `ginger` and `subject-0` to `subject-4`, the client `meds` 40 claims of `mee:PetMedicationRecord:v1` about 5 of them, half of them with the brand name "Clavamox", and the client `chat` the 2 messages of a chat, about no subject.

| query | result |
|---|---|
| count, `medication.brand_name` equal to "Clavamox" | 20 |
| find, `medication.active_ingredient` holding "Ingredient 7" | `claim007` |
| find, about `subject-3` | 8 claims |
| find, limit 3 | 3 nodes |
| find, limit 0 | no node |
| find, `app:Message:v1` | the 2 messages |
| count, the client `chat` | 2 |

#### Scenario: Filters, subjects, clients and limits are applied in the graph

- **WHEN** a reader finds and counts nodes in a partition of 48 by a field's value, by a list holding a value, by a date at least a given one, by subject, by the client that wrote them and with a limit
- **THEN** each find returns exactly the nodes that match, oldest first and no more than the limit, and each count the number that match

#### Scenario: A time filter compares instants

- **WHEN** a reader filters calendar events by their start time, the events written at `2026-11-21T10:00:00Z`, `2026-11-21T12:00:00+02:00` and `2026-11-21T09:30:00-01:00`, among others
- **THEN** a start time equal to `2026-11-21T10:00:00Z` keeps the first two, since they are the same instant, a start time after it keeps the third of the three, and the query's own check of each event's value keeps the same events as the graph

#### Scenario: A limit of 0 finds nothing

- **WHEN** a reader finds notes with a limit of 0, and asks for a page of them with a limit of 0
- **THEN** both return no node, and the page still says how many notes there are in all

#### Scenario: Nodes about no subject are found by their type

- **WHEN** a reader finds the nodes of `app:Message:v1` in a partition whose chat holds 2 messages about no subject
- **THEN** it gets both messages, and a find of the same partition by any subject returns neither

### Requirement: A node's relations are followed

A reader SHALL follow the relations of a node in scope: the nodes its relations of a given name lead to, and the nodes whose relations of a given name lead to it, oldest first by time and then by partition, kind, key and name, in whichever client's zone they are. A relation to a node the graph does not hold SHALL lead to nothing.

**Example:** in "Ginger", the chat's message `m2` `follows` `m1`, and the text `t1` of the zone `ocr` is `read-from` the photo `p7` of the zone `photos`. Alice reads in pod "Ginger".

| follows | gets |
|---|---|
| `m2`, `follows` | `m1` |
| to `m1`, `follows` | `m2` |
| `t1`, `read-from` | `p7` |

#### Scenario: A relation is followed both ways

- **WHEN** a reader follows `follows` from the message `m2`, and to the message `m1`
- **THEN** it gets `m1` the first time and `m2` the second

#### Scenario: A relation into another client's zone is followed

- **WHEN** a reader of "Ginger" follows `read-from` from `t1` of the zone `ocr`, whose target is in the zone `photos`
- **THEN** it gets `p7`

### Requirement: A node is found again by its key and name

A reader SHALL find a node in scope by its client's kind, its partition, the key it is under and its name, whatever id the graph gives it now. This is how a reader holds on to a node past one read: a node id is not kept when the graph is made again, and is another on every device.

**Example:** Telli cites Alice's claim about Ginger's medication as `info / c-7f3a / c-7f3a` in pod "Ginger". After Alice's graph is made again from the records, the claim has another id, and the citation still finds it.

#### Scenario: A node is found by its key and name after its graph is made again

- **WHEN** a reader finds the claim named `c-7f3a` under the key `c-7f3a` of Info's zone, and the graph is made again from the same records
- **THEN** the same claim is found by its key and name, under a new id, and a name no key holds finds nothing

### Requirement: The types present are counted per partition

A handle SHALL say which types the nodes in its partitions are of, each type with how many nodes each partition holds of it, by type name and then by partition. A type no node in scope is of SHALL NOT be listed.

**Example:** a question across Alice's pods, through a handle on "Ginger" and "Travel".

| type | "Ginger" | "Travel" |
|---|---|---|
| `app:Note:v1` | 3 | 1 |
| `mee:PetMedicationRecord:v1` | 2 | — |

Alice in pod "Travel" gets `app:Note:v1` alone, with 1.

#### Scenario: The types present are counted per partition, within the handle

- **WHEN** a handle on two of the three partitions of Alice's graph asks which types are present
- **THEN** it gets each type with its count in each of its two partitions, and no type that only the third partition holds

### Requirement: A subject says how much is claimed about it

The subjects read SHALL be the nodes that the claims in scope are about, ordered by partition, kind, key and name. Each SHALL carry its node's id, its partition, the kind, key and name it was written under, its label and its type, the number of claims in scope about it, and the names of the types of those claims, each once, in the order of the oldest claim of each type. A subject no claim in scope is about, and a claim whose subject is not written, SHALL make no subject read; a node about no subject SHALL make none either.

**Example:** in "Ginger", the client `pets` wrote the subject `ginger`, labelled "Ginger"; Alice then wrote a note about it, a medication record, and another note. The subject `ginger` reads with the label "Ginger", 3 claims and the types `Note`, then `PetMedicationRecord`.

#### Scenario: A subject carries its claim count and its types

- **WHEN** three claims of two types are about one subject of a partition, and a reader reads that partition's subjects
- **THEN** the subject carries its name, its partition, 3 claims, and the two type names, oldest first

### Requirement: A long list is read a page at a time

A page SHALL return, of the nodes in scope (of one client's zone where one is named, of one type where one is named), those after the offset in order, newest first or oldest first, at most the limit and none when it is 0, and with them the number of nodes in scope in all.

**Example:** Alice has written 50 notes, "note 00" to "note 49", in a partition's `notes` zone. The first page of 20, newest first, runs from "note 49" to "note 30" and says 50 in all; the page at offset 20 starts at "note 29" and holds 20.

#### Scenario: A list of 50 is read 20 at a time, newest first

- **WHEN** a reader asks for a zone's 50 notes 20 at a time, newest first, at offset 0 and then at offset 20
- **THEN** the first page runs from the newest note to the 20th newest, the second starts at the 21st newest, each holds 20, and both say 50 in all

### Requirement: Everything read says where it is from

Each node read SHALL carry its id, its partition, its client's kind, the key it is under and its name, its author, its time in RFC 3339 in UTC, its device where its writer named one, its type and the type's name, its label where its client gave one, its subject where it is a claim whose subject is written (the subject node's id, kind, key, name, label and type), its root value's id as readers address it, `<node id>/value`, and its value as a document, as it was written, a timestamp as the same instant in UTC. Each subject read SHALL carry its partition.

**Example:** the calendar's node `e1` about Ginger, of type `app:CalendarEvent:v1`, written with Alice as its author and her phone as its device, and the value `{"title": "vet", "starts_at": "2026-11-21T10:00:00Z", "place": "Linden Street clinic"}`, is read back with the same value, the kind `calendar` and the device `phone`.

#### Scenario: An event with a time comes back as it went in

- **WHEN** a calendar event with a start time is written and read
- **THEN** its title and start time read as they were written, its kind is `calendar` and its device is the one it was written with

#### Scenario: A time with an offset reads back as the same instant in UTC

- **WHEN** a calendar event starting at `2026-11-21T12:00:00.25+02:00` is written and read, beside one starting at `2026-11-21T10:00:00.0000005Z`
- **THEN** the first reads back as starting at `2026-11-21T10:00:00.250Z`, and the second is left out of the write as finer than a microsecond

#### Scenario: A node reads back exactly as it was written

- **WHEN** 40 claims with nested values and lists are written and read
- **THEN** each reads with its value tree intact, its author, its time, its subject and its root value id `<node id>/value`

#### Scenario: A message reads with no subject

- **WHEN** a chat message about no subject is written and read
- **THEN** it reads with its partition, kind, author, time, type and value, and no subject
