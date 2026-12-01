# Queries

> Proofread by Max (copied from the main spec).

## Purpose

What the graph query engine answers, and for whom ([ADR-0019](../../../../architecture/adr/0019-pods-read-through-a-graph-query-engine.md)). A reader reads through a handle, made for one or several partitions and fixed when it is made. Which handles a reader gets is the application's access design: the app gives a pod's screens and [pod-tools](../../../../architecture/language/pod-tool.md) a handle on that pod's partition, and a question across a person's pods a handle on all of them. A handle reads every client's zone in its partitions; a query can narrow to one client's zone, to ask what that client wrote. Through a handle the reader finds, counts and pages through nodes, follows their relations, and reads the subjects claims are about. Every query runs in the graph, and every result says where it is from.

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

#### Scenario: Two partitions with the same node ids keep them apart

- **WHEN** partitions `a` and `b` in one graph hold nodes with the same ids
- **THEN** each reads its own nodes and subjects alone, and `b` has no node `claim020` whatever `a` holds

### Requirement: Nodes are found and counted by type, field, subject and client

A find SHALL return the nodes in scope, oldest first by time and then by node id: of the query's type and matching every one of its filters when a query is given, about one of the given subjects when subjects are given, in one client's zone when a kind is given, and at most the query's limit, 50 when the query sets none. A find by subject SHALL return claims alone, since no other node is about a subject. A filter follows a path of fields into the node's value and compares the value at its end: equal to, greater than, at least, less than or at most a given value, or, for a list, holding it. A count SHALL return how many nodes in scope match the query, reading no value.

**Example:** in partition `p`, the client `meds` has written 40 claims of `mee:PetMedicationRecord:v1`, about 5 subjects, half of them with the brand name "Clavamox", and the client `chat` the 2 messages of a chat, about no subject.

| query | result |
|---|---|
| count, `medication.brand_name` equal to "Clavamox" | 20 |
| find, `medication.active_ingredient` holding "Ingredient 7" | `claim007` |
| find, about `subject-3` | 8 claims |
| find, limit 3 | 3 nodes |
| find, `app:Message:v1` | the 2 messages |
| count, the client `chat` | 2 |

#### Scenario: Filters, subjects, clients and limits are applied in the graph

- **WHEN** a reader finds and counts nodes in a partition of 42 by a field's value, by a list holding a value, by a date at least a given one, by subject, by the client that wrote them and with a limit
- **THEN** each find returns exactly the nodes that match, oldest first and no more than the limit, and each count the number that match

#### Scenario: Nodes about no subject are found by their type

- **WHEN** a reader finds the nodes of `app:Message:v1` in a partition whose chat holds 2 messages about no subject
- **THEN** it gets both messages, and a find of the same partition by any subject returns neither

### Requirement: A node's relations are followed

A reader SHALL follow the relations of a node in scope: the nodes its relations of a given name lead to, and the nodes whose relations of a given name lead to it, oldest first by time and then by node id, in whichever client's zone they are. A relation to a node the graph does not hold SHALL lead to nothing.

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

Each subject read SHALL carry its partition, the number of claims in scope about it, and the names of the types of those claims, each once, in the order of the oldest claim of each type. The same subject id in two partitions SHALL be two subjects. A node about no subject SHALL make no subject.

**Example:** in "Ginger", Alice wrote a note about Ginger, then a medication record, then another note. The subject `ginger` reads with 3 claims and the types `Note`, then `PetMedicationRecord`.

#### Scenario: A subject carries its claim count and its types

- **WHEN** three claims of two types are about one subject of a partition, and a reader reads that partition's subjects
- **THEN** the subject carries its partition, 3 claims, and the two type names, oldest first

### Requirement: A long list is read a page at a time

A page SHALL return, of the nodes in scope (of one client's zone where one is named, of one type where one is named), those after the offset in order, newest first or oldest first, at most the limit, and with them the number of nodes in scope in all.

**Example:** Alice has written 50 notes, "note 00" to "note 49", in a partition's `notes` zone. The first page of 20, newest first, runs from "note 49" to "note 30" and says 50 in all; the page at offset 20 starts at "note 29" and holds 20.

#### Scenario: A list of 50 is read 20 at a time, newest first

- **WHEN** a reader asks for a zone's 50 notes 20 at a time, newest first, at offset 0 and then at offset 20
- **THEN** the first page runs from the newest note to the 20th newest, the second starts at the 21st newest, each holds 20, and both say 50 in all

### Requirement: Everything read says where it is from

Each node read SHALL carry its partition, its client's kind, its author, its time in RFC 3339 in UTC, its device where its writer named one, its type and the type's name, its subject where it is a claim, its root value's id as readers address it, `<node id>/value`, and its value as a document, as it was written. Each subject read SHALL carry its partition.

**Example:** the calendar's node `e1` about Ginger, of type `app:CalendarEvent:v1`, written with Alice as its author and her phone as its device, and the value `{"title": "vet", "starts_at": "2026-11-21T10:00:00Z", "place": "Linden Street clinic"}`, is read back with the same value, the kind `calendar` and the device `phone`.

#### Scenario: An event with a time comes back as it went in

- **WHEN** a calendar event with a start time is written and read
- **THEN** its title and start time read as they were written, its kind is `calendar` and its device is the one it was written with

#### Scenario: A node reads back exactly as it was written

- **WHEN** 40 claims with nested values and lists are written and read
- **THEN** each reads with its value tree intact, its author, its time, its subject and its root value id `<node id>/value`

#### Scenario: A message reads with no subject

- **WHEN** a chat message about no subject is written and read
- **THEN** it reads with its partition, kind, author, time, type and value, and no subject
