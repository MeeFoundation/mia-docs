> **Created by Claude, awaiting proofread.** Not reviewed by a human - do not submit or circulate as approved.

## Context

[ADR-0019](../../../specs/architecture/adr/0019-pods-read-through-a-graph-query-engine.md) puts a graph query engine between the graph database and all code that uses it. The engine is the crate `crates/graph-query-engine`. After the changes the Migration Plan lists, it is laid out like this:

- `src/db.rs` holds the graph on LadybugDB: the registrations of its clients, the writes, the bulk load, the queries, the loading of the registry and the read handles.
- `src/materialize.rs` holds the write interface's types: a client's registration and ontology, nodes, relations, and the report of what a write left out.
- `src/lib.rs` holds the read interfaces and the types they return; `src/ontology.rs` the registry, `src/shape.rs` shapes, `src/query.rs` the query builder and `src/conform.rs` the check of a value against a shape.
- `src/vector.rs` holds the vector index.
- LadybugDB, its vector extension linked in, comes as a release of MeeFoundation/ladybug, which the workspace's Cargo configuration names (D8).

Every scenario in this change's deltas is a test of the crate, on clients its tests define, and the crate's tests need no application.

The code in the open pull request is the earlier prototype, in which the engine read records and brought the graph up to date before each read. This specification leads the code: the crate changes to it before it merges (Migration Plan).

## Goals / Non-Goals

**Goals:** specify the engine as a mee-pdn crate that knows nothing of the application built on it: a passive overlay on LadybugDB that takes writes from registered clients, checks them against the ontology, stores them and answers queries over them.

**Non-Goals:** the pod-tools' side, which reads records and decides what to write and when; an application's use of the engine. The proposal lists them.

## Decisions

### D1. Clients write into the engine; the engine calls no one

A client writes its data into the engine through the materialization interface, under keys of its own choosing. A write of a key replaces everything the key held with the nodes and relations written, atomically, and a removal takes it out. The engine calls no client, reads no record and changes no zone except by a write to it. Which of its data a client writes, in what shape and when, is the client's: a pod-tool that gets a change writes it into the engine in the background, and keeps out of the graph whatever it chooses.

**Example:** a notes pod-tool's note `n1` is edited from "vet on Friday" to "vet on Saturday". The pod-tool writes `n1` again with the new value, and the zone holds one note `n1`, "vet on Saturday".

**Rejected alternatives:**

- The engine reading each zone's records through an interface the application implements, and bringing the graph up to date before it answers. This was the prototype.
  - **Cons:** the engine calls out to its clients, like a database that calls a service for its data. It must know when records change, and a read waits for the catch-up. The pod-tool is the first to get a change, so it is the one to write it.
- Every record a node of its own, with no key.
  - **Cons:** an edited note is read twice, as it was and as it is, and every reader has to work out which is current.

### D2. One graph, with partitions and zones as tags

The application makes a graph and decides what it holds: in the app, one graph per identity on a device, holding every pod its person is in. Every node, relation, subject and value carries its partition, and every node, relation and value its zone, the client that wrote it. Every key in the graph is qualified by its partition, written with the partition's length in front, so no partition name and node id run together into another pair's key. A query across partitions is one query over one graph, filtered by partition.

**Example:** the node `n1` of the client `notes` in the partition `ginger` is keyed `6:ginger/n1`, and that client's zone of the partition is `6:ginger/zone/notes`. Alice's graph holds "Ginger" and "Travel" side by side; Bob's holds "Ginger" as his own notes pod-tool wrote it.

**Rejected alternatives:**

- A graph per pod.
  - **Cons:** a query across pods becomes one query per pod, merged by the reader, and most of each graph is overhead, a pod being small.

### D3. The graph is held in memory

The graph lives in memory, in the process that uses it. Nothing of it is kept across a restart, and nothing needs recovering after a kill. After a start, each client writes its data into the graph again, in bulk (D4).

**Example:** the app starts on Alice's phone. Its pod-tools write what they hold of "Ginger" and "Travel" into a new graph. When the app is killed, the graph goes with it.

**Rejected alternatives:**

- A graph kept on disk across restarts.
  - **Pros:** a start writes no backlog.
  - **Cons:** after a kill, each client needs a way to tell how far the graph got, and what it holds that the client no longer does. Open (Open Questions).

### D4. Many keys written at once load in bulk; otherwise one key per transaction

A write of many keys at once into zones that hold nothing yet loads in one bulk load when it brings at least 32 nodes: rows are staged as CSV files in a temporary directory and copied into the graph's tables. Every other key is applied in a transaction of its own, its nodes and relations together. A bulk load that fails clears what it loaded, and its keys are applied one at a time.

**Example:** after a start, the pod-tools write 500 pods of 10 notes each into an empty graph, and they load in one bulk load of 5,000 nodes. The note written next is applied on its own.

**Rejected alternatives:**

- Every key applied on its own.
  - **Cons:** each key's transaction commits on its own, some 50 ms a key on a phone's storage, so a backlog of 5,000 keys takes about 4 minutes.

### D5. A handle's partitions are fixed when it is made

A reader gets a handle from the code that serves it, made for a set of partitions. Every query through the handle is filtered to those partitions, and no query names others. A handle reads every client's zone in its partitions; a query can narrow to one client's zone, to ask what that client wrote.

**Example:** a question across Alice's pods reads through a handle made for "Ginger" and "Travel". A question that mentions a third pod still reads only those two. The `meds` pod-tool, reading in "Ginger", reads the `notes` pod-tool's notes there too.

**Rejected alternatives:**

- The partitions named in each query.
  - **Cons:** whatever drives the query, a model reading a person's words among them, could name a pod its person did not let it read.
- Handles made for some zones of a partition alone.
  - **Cons:** the product has no reader that may read some of a pod's data and not the rest. A zone records which client wrote what. A client that keeps some data from the pod's other clients does not write it to the graph.

### D6. Types are read from the registry in the graph

The registry is loaded into the graph once, when the graph is made, and every type, shape and generalization is read from there.

**Example:** a reader asks for the shape of `mee:PetMedicationRecord:v1` and gets it from the graph's type tables, the same tables its nodes are typed by.

**Rejected alternatives:**

- Each reader reading the registry's files.
  - **Cons:** two places a type comes from, which can disagree.

### D7. Clients register with a graph, and the engine depends on none

A client registers with a graph before it writes, with its kind and its ontology: the types its zones hold, each marked embeddable or not, and the relations, each with its name, from-type and to-type. A registration holds for that graph alone, and the engine refuses a write from a kind not registered with it. Registration tells clients apart, the way a service gets a key of its own from a database it shares with others, and checks every write against the client's ontology, a second check, beside the client's own, that its data and its ontology agree. The engine carries no client: every client registers from its own code, which depends on the engine, never the reverse.

**Example:** mee-pdn built with the engine alone answers a reader's query for the shape of `mee:PetMedicationRecord:v1` and finds no nodes. A pod-tool that registers and writes makes its data readable with no change to the engine.

**Rejected alternatives:**

- One registry for the whole process. This was the prototype.
  - **Cons:** two graphs in one process share every registration, and a client registered for one is taken as registered for the other.
- The engine carrying the ontologies of the pod-tools an application ships with.
  - **Pros:** no registration step for those pod-tools.
  - **Cons:** the engine depends on those pod-tools and changes with each of them.

### D8. The engine owns the graph database

The crate is the only code that depends on LadybugDB. Its interfaces carry none of LadybugDB's types, its query language or its schema, and no code outside it opens a LadybugDB database, for the graph or for anything else. The crate pins LadybugDB's version and links it as a release of MeeFoundation/ladybug: LadybugDB built with the vector extension linked in, for every platform the app is built for, published as immutable GitHub releases with build provenance.

**Example:** an application built on the crate names no `lbug`. Its clients register and write through the crate, it makes each graph through the crate, and it indexes and searches texts through the crate.

**Rejected alternatives:**

- LadybugDB built from source in the workspace, with the vector extension assembled into its source tree.
  - **Pros:** nothing outside mee-pdn to keep.
  - **Cons:** about 20 minutes of compiling LadybugDB in every clean build and in every CI job that tests the crate, and build plumbing in mee-pdn that is about LadybugDB, not about mee-pdn. mee-pdn's developers decided against it.
- The vector index left with the application, on a LadybugDB database of its own.
  - **Pros:** the engine stays about the graph alone.
  - **Cons:** a second client of LadybugDB outside the engine, which pins the version and links the vector extension a second time, and which a change of database breaks.
- A connection handed out for queries the engine does not offer.
  - **Cons:** every caller that takes it depends on the schema and the query language, and can read past the partition filter or write into the graph outside the interface (ADR-0019).

### D9. Search by meaning is an index of its owner's, kept on its device

A vector index is a store of its own, apart from the graph, made by an owner that hands it texts with vectors it made. The engine makes no vectors and holds no model. An index is kept in the device's storage under a name its owner gives it, under an HNSW index by cosine distance, takes entries after it is made, and stays across restarts until its owner deletes it; it never syncs. A search keeps 1,000 candidates as it walks the index: LadybugDB's default of 200 lost the best match among 50,000 vectors that an exact search ranked first, and 500 found it, at 9 ms a search against 5 ms on the bench machine.

**Example:** an owner indexes the texts it derived from Alice's pods, with vectors made by its own model, and asks for the 10 nearest to a question's vector. It gets 10 entries, each with the partition, text and labels it gave. After the app restarts, it opens the index by its name and makes no vector again.

**Rejected alternatives:**

- An index in a temporary directory, removed when its owner lets go of it. This was the prototype.
  - **Cons:** every start makes every vector again, a model run per text on a phone.
- Vectors kept on the graph's nodes.
  - **Cons:** the graph holds what clients write, the same for every member who holds the same data. An index holds what one owner derived with one model and one model version, and differs from device to device.

### D10. Handles take no writes

A handle reads. Data enters the graph only through the materialization interface, from a registered client. A pod-tool that writes typed values checks each with the engine's value check (ontology registry), writes its record to the record store, and writes into the engine what the record stands for.

**Example:** a pod-tool keeping medication records is asked to record `{"species": "cat"}` as `mee:PetMedicationRecord:v1`. The engine's check refuses it at `value.species`, and the pod-tool writes nothing.

**Rejected alternatives:**

- The engine writing a record for the pod-tool through the handle.
  - **Cons:** the engine writes records and knows a pod-tool's record format, which ADR-0019 and D7 rule out.

### D11. What does not fit is left out and reported

The engine leaves out of the graph, and reports to the writer, a node whose type the client's ontology does not declare or the registry does not hold, a value that does not fit its type's shape, a relation the ontology does not declare, and a node whose id another key of its zone holds. What is left out keeps nothing else out. A relation to a node not yet written is kept, and leads to nothing until the node is written.

**Example:** a client writes 12 keys, and key 5's value does not fit its type. 11 nodes are stored, and the writer is told key 5 was left out, and why. A client that writes `n1` under the key `b`, while key `a` holds `n1`, is told `n1` was left out, and key `a` keeps it.

**Rejected alternatives:**

- A write refused whole for one node that does not fit.
  - **Cons:** one bad record keeps a pod-tool's whole backlog out of the graph.
- The later write of a duplicate id wins.
  - **Cons:** two keys clash in silence, and a removal of one key takes the other's node. Better to refuse and let the client choose another id.

### D12. A client reflects its data in the structure that suits it

A client writes nodes and relations in whatever structure suits its data. Each node has an id, a type of the client's ontology, a value of that type's shape, an author, a time and, where the client names one, a device. The author is the member the client attributes the node to, stored as given; a client that writes on a member's behalf names that member. A claim, a node about a subject, is one shape among them: the graph values claims as data of high quality, and no client is obliged to make them. Other clients understand its data through the ontologies clients register. A relation leads from a node of the same write to a node of the same partition, in any client's zone.

**Example:** a chat pod-tool writes each message as a node about no subject, related to the message it follows. A notes pod-tool writes "Ginger's flea treatment is due on the 3rd" as a claim about the subject `ginger`. A document pod-tool edited by two members at once writes the document its operations merge into.

**Rejected alternatives:**

- One claim per key, from the key's newest record.
  - **Cons:** every pod-tool's data becomes claims. Chat's messages are made claims about a subject that exists only to fill the slot.

### D13. Partitions are the application's, and the engine has no access rule of its own

Every write names its partition, and the engine gives a partition no meaning beyond keeping it apart from the others: it does no sync and knows no members. What partitions stand for is the application's: a pod each, a person's private data, or one partition for everything; the interface may call them pods. Data some readers may not read goes into a partition of its own, or is not written to the graph.

**Example:** the app gives each pod a partition of its own and writes a pod's data only into the graphs of that pod's members.

**Rejected alternatives:**

- A node for some members of its pod alone, built only into those members' graphs.
  - **Cons:** the engine knows members, and a write depends on whose graph it lands in. The product has no direct messages, the case this was for ([why](https://github.com/MeeFoundation/pod-ontologies/blob/main/notes/2026-11-27-no-direct-messages.md)).
- Access labels on nodes, filtered at query time.
  - **Cons:** a query path that misses the filter reads what it should not. A partition does the same with the filter every query already has.

## Operating conditions

- **Several identities on one node** changes the outcome: the application makes each identity a graph of its own, and each client registers with each graph it writes (D2, D7).
- **One device or several** changes nothing in the engine. Each device's graph holds what its clients wrote; that the same data gives the same graph on every member's device is the clients' (Risks).
- **The process ends without warning, the device restarts:** the graph is in memory (D3), so a kill loses nothing the clients do not hold, and the clients write their data again after the start. A vector index is kept on disk (D9). The scenarios test an index closed and opened again, not one killed in the middle of a write; what it holds after a kill is what LadybugDB recovers.
- **The disk fills:** a bulk load stages its rows as files, and a full disk fails it. The engine then takes out what the load wrote and applies the keys one at a time, in memory (materialization interface, scenarios on a bulk load that fails). A vector index's writes fail with LadybugDB's error.
- **Clocks disagree, and step back:** the engine orders nodes by the time their client gives. Which edit of a key wins is the client's, decided before it writes.
- **Membership moves:** which partitions a reader's handles are made for is the application's. A partition's data stays in the graph until its clients remove its keys or the process ends.
- **An unstable connection, a device linking late:** no effect. The engine holds only what its clients write; what reaches the device later is written when it arrives.

## Risks / Trade-offs

- **Partitions kept apart by a filter.** Every query of a shared graph is filtered by partition. A query path that misses the filter reads every partition on the device, so every read path has a test that a partition outside its scope contributes nothing.
- **A client that writes differently on different devices** makes two members' graphs differ, and nothing detects it.
- **A start writes the backlog.** After every start, the clients write all their data into the graph again, in bulk (D3, D4), and a read before they have written sees less.
- **Data reaches the graph after its client has it.** Another client reads it some milliseconds later, a backlog longer. How a screen hides that is the UI's (ADR-0019).
- **A vector index is scoped by its owner alone.** A search reaches every entry its owner put in, with no partition filter of the engine's. An owner that indexes a pod its reader may not read lets that reader search it.
- **A kept vector index can fall out of step** with the data its entries were made from, and keeping it in step is its owner's.
- **The vector extension's linking.** The extension is merged into the engine's archive, which the lbug crate links whole into every binary built against the crate, an application for Android among them.
- **LadybugDB from a release.** A build downloads the release's archive for its machine from MeeFoundation/ladybug, which therefore stays public, its releases immutable. The lbug crate checks no digest: a release that cannot change stands in for one. A build for Android names the release's Android archive itself, since the lbug crate picks an archive by the build machine.

## Migration Plan

The crate is new, and nothing in mee-pdn depends on it or changes with it. The crate in the open pull request is the prototype, and changes to this design before it merges:

- the record-source interface, the record type, version tracking, the catch-up before reads and the materialization callback go (D1);
- clients register with a graph, with kind and ontology, in place of the process-wide registry (D7);
- the write interface: write a key, remove a key, write many keys at once, each with the report of what was left out (D1, D4, D11);
- a node id another key of the zone holds is left out (D11);
- partitions are names the caller gives, the per-member nodes and the per-identity filter go (D13);
- handles are made for partitions and read every zone in them, and finds, counts and pages narrow by client (D5);
- the author is stored as given (D12);
- a vector index is kept under a name, opened by it and deleted by its owner (D9);
- the crate's CLAUDE.md and its line in mee-pdn's CLAUDE.md describe this design.

An application adopts the crate by depending on it, registering its clients with each graph it makes and writing their data through the interface. pdn-agent, which drives the prototype, changes with it.

## Open Questions

None blocks this change.

- **Does a screen show a change through the engine?** Unresolved, open and non-blocking (ADR-0019, More Information).
- **Should the graph be kept on disk across restarts?** A start would then write no backlog, at the cost D3 names. Nothing in the interface changes either way.
- **Should an owner remove entries from a kept index?** The vector index spec has an index take entries and be deleted whole. Kept across restarts, an index outlives the data its entries were made from, such as a note deleted or a pod left. Today its owner deletes the index and makes it again.
- **Type inheritance** may be fragile in edge cases and needs testing on its own (ontology registry, More Information).
