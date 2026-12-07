> Proofread by Max.

## Context

[ADR-0019](../../../specs/architecture/adr/0019-pods-read-through-a-graph-query-engine.md) puts a graph query engine between the graph database and all code that uses it. The engine is the crate `crates/graph-query-engine`, laid out like this:

- `src/graph.rs` holds the graph and its read handles: the graph opened in the directory its library client names, the registrations of its clients, the writes and the bulk load. `src/storage.rs` holds that directory: its lock, the bulk load's staging, and the registrations kept while a graph is made again.
- `src/db/` holds the statements on LadybugDB, a module for each part: the schema, the reads, the registry, a key's write and its plan, the bulk load, and the removal of a key, a zone or a partition.
- `src/materialize.rs` holds the write interface's types: a client's registration and ontology, nodes, relations, and the report of what a write left out.
- `src/lib.rs` holds the read interfaces and the types they return; `src/ontology.rs` the registry, `src/shape.rs` shapes, `src/query.rs` the query builder and `src/conform.rs` the check of a value against a shape.
- `src/vector.rs` holds the vector index.
- LadybugDB, its vector extension linked in, comes as a release of MeeFoundation/ladybug, which the workspace's Cargo configuration names (D8).

Every scenario in this change's deltas is a test of the crate, on clients its tests define, and the crate's tests need no application.

This specification leads the code: the crate is implemented, tested and reviewed against it, and the tasks list that work.

## Goals / Non-Goals

**Goals:** specify the engine as a mee-pdn crate that knows nothing of the application built on it: a passive overlay on LadybugDB that takes writes from registered clients, checks them against the ontology, stores them and answers queries over them.

**Non-Goals:** the pod-tools' side, which reads records and decides what to write and when; an application's use of the engine. The proposal lists them.

## Decisions

### D1. Clients write into the engine; the engine calls no one

A client writes its data into the engine through the materialization interface, under keys of its own choosing. A write of a key replaces everything the key held with the nodes and relations written, atomically, and a removal takes it out. The engine calls no client, reads no record and changes no zone except by a write to it. Which of its data a client writes, in what shape and when, is the client's: a pod-tool that gets a change writes it into the engine in the background, and keeps out of the graph whatever it chooses.

**Example:** a notes pod-tool's note `n1` is edited from "vet on Friday" to "vet on Saturday". The pod-tool writes `n1` again with the new value, and the zone holds one note `n1`, "vet on Saturday".

**Rejected alternatives:**

- The engine reading each zone's records through an interface the application implements,, and bringing the graph up to date before it answers.
  - **Cons:** the engine calls out to its clients, like a database that calls a service for its data. It must know when records change, and a read waits for the catch-up. The pod-tool is the first to get a change, so it is the one to write it.
- Every record a node of its own, with no key.
  - **Cons:** an edited note is read twice, as it was and as it is, and every reader has to work out which is current.

### D2. One graph, with partitions and zones as tags

The application makes a graph and decides what it holds: in the app, one graph per identity on a device, holding every pod its person is in. Every node, relation and value carries its partition, and every node, relation and value its zone, the client that wrote it. Every key in the graph is qualified by its partition, written with the partition's length in front, so no partition name and what follows it, a node's kind, key and name among them, run together into another's. A query across partitions is one query over one graph, filtered by partition.

**Example:** the node `n1` of the client `notes` in the partition `ginger` is keyed `6:ginger/n1`, and that client's zone of the partition is `6:ginger/zone/notes`. Alice's graph holds "Ginger" and "Travel" side by side; Bob's holds "Ginger" as his own notes pod-tool wrote it.

**Rejected alternatives:**

- A graph per pod.
  - **Cons:** a query across pods becomes one query per pod, merged by the reader, and most of each graph is overhead, a pod being small.

### D3. The graph is kept on disk, in a directory the library client names

The graph and every vector index are kept in one directory that the library client names when it opens the graph, and they survive a restart as they were written. The engine derives no location and reads none from the environment: the library client knows its sandbox. It writes nothing outside the directory, and a bulk load stages its files there too. On Android, the app names a directory under `getFilesDir()`, its private storage, and the directory's absolute path crosses the uniFFI interface as a string, as mee-core's agent takes its database file (`MeeAgentConfig.ds_url`) and mee-pdn's mobile host takes its storage directory. The SDK exports the engine over uniFFI; this change does not touch it. A key's write or removal is one transaction and survives a kill whole or not at all; a bulk load cut short by a kill is found, when the graph is opened again, as if it never ran. After a start, a client reads the keys its zone holds, each with the revision it wrote it with, and writes and removes what changed (materialization interface).

**Example:** the app starts on Alice's phone and opens the graph in `files/graph`. Her screen reads the notes of "Ginger" at once, as they were before the restart; the notes pod-tool reads its keys and revisions, writes the 2 notes that arrived while the app was closed, and removes the one Bob deleted.

**Rejected alternatives:**

- The graph held in memory and written again after every start.
  - **Pros:** nothing to recover after a kill, and nothing on disk to protect.
  - **Cons:** every start writes every client's whole backlog, and a read before the clients have written sees less.
- The engine choosing the location, such as the process's temporary directory.
  - **Cons:** on Android, Rust's temporary directory is `/data/local/tmp`, outside the app's private storage, and the engine cannot know the app's sandbox.
- A file handle passed across the uniFFI interface instead of a path.
  - **Cons:** uniFFI carries no file or directory type, the graph and its indexes are several files, and LadybugDB opens a database by path.

### D4. Many keys written at once load in bulk; otherwise one key per transaction

A write of many keys at once into zones that hold nothing yet loads in one bulk load when it brings at least 32 nodes: rows are staged as CSV files in the graph's directory and copied into the graph's tables. Every other key is applied in a transaction of its own, its nodes and relations together. A bulk load that fails clears what it loaded, and its keys are applied one at a time, with no smaller bulk load tried first.

**Example:** after the app is installed, the pod-tools write 500 pods of 10 notes each into an empty graph, and they load in one bulk load of 5,000 nodes. The note written next is applied on its own.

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

A client registers with a graph before it writes, with its kind and its ontology: the types its zones hold, each marked embeddable or not, and the relations, each with its name, from-type and to-type. A registration holds for that graph alone, and the engine refuses a write from a kind not registered with it. Registration tells clients apart, the way a service gets a key of its own from a database it shares with others, and checks every write against the client's ontology, a second check, beside the client's own, that its data and its ontology agree. Registering a kind again with the ontology it holds changes nothing. Registering it with another ontology replaces the ontology and keeps the kind's zones and keys, and the engine checks no compatibility between the two: whether the new ontology still fits the data the kind holds, and moving that data to it, is the client's. A new version that stays compatible keeps its kind and writes its data again; a change its data does not fit makes another client, with a kind and zones of its own. That is a rule of correct use, not one the engine enforces. A client that breaks it is a defect of that client, for its developer to fix, and the engine does no inference or garbage collection to make up for it. The apps' clients are our own code, so the defect can be fixed where it is. The engine carries no client: every client registers from its own code, which depends on the engine, never the reverse. Nor does it carry the registry the graph is typed by: the library client provides its layers when it opens the graph.

**Example:** mee-pdn built with the engine alone, its graph opened with mia-ontologies' registry, answers a reader's query for the shape of `mee:PetMedicationRecord:v1` and finds no nodes. A pod-tool that registers and writes makes its data readable with no change to the engine. When notes 1.1 marks `app:Note:v1` embeddable, it registers as `notes` again and writes its notes again into the same zones, replacing them key by key. A forms version whose sections no longer fit the old forms registers as `forms-2`, and the old `forms` client is unregistered, taking its data out.

**Rejected alternatives:**

- One registry for the whole process.
  - **Cons:** two graphs in one process share every registration, and a client registered for one is taken as registered for the other.
- The engine carrying the ontologies of the pod-tools an application ships with.
  - **Pros:** no registration step for those pod-tools.
  - **Cons:** the engine depends on those pod-tools and changes with each of them.
- Refusing another ontology for a registered kind, so a client whose ontology changes unregisters first.
  - **Pros:** the graph's data always has the ontology it was written with registered.
  - **Cons:** every change, a compatible one included, takes the client's whole data out before it is written again, and readers find nothing of it in between.
- The engine checking whether the new ontology fits the data the kind holds.
  - **Cons:** the engine would judge what a change means for data it does not understand, and a wrong judgement either keeps data no ontology fits or takes out data nothing writes again; the client knows its own versions, and the engine does not.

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

A vector index is a store of its own, apart from the graph, made by an owner that hands it texts with vectors it made. The engine makes no vectors and holds no model. An index is kept in the graph's directory (D3) under a name its owner gives it, under an HNSW index by cosine distance, takes entries after it is made, replaces an entry added again under its id, removes entries by id, and stays across restarts until its owner deletes it; it never syncs. A search keeps 1,000 candidates as it walks the index: LadybugDB's default of 200 lost the best match among 50,000 vectors that an exact search ranked first, and 500 found it, at 9 ms a search against 5 ms on the bench machine.

**Example:** an owner indexes the texts it derived from Alice's pods, with vectors made by its own model, and asks for the 10 nearest to a question's vector. It gets 10 entries, each with the partition, text and labels it gave. After the app restarts, it opens the index by its name and makes no vector again.

**Rejected alternatives:**

- An index in a temporary directory, removed when its owner lets go of it.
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

The engine leaves out of the graph, and reports to the writer, a node whose type the client's ontology does not declare or the registry does not hold, a value that does not fit its type's shape, a relation the ontology does not declare, and a node whose name its write holds twice. What is left out keeps nothing else out. A relation to a node not yet written is kept, and leads to nothing until the node is written.

**Example:** a client writes 12 keys, and key 5's value does not fit its type. 11 nodes are stored, and the writer is told key 5 was left out, and why.

**Rejected alternatives:**

- A write refused whole for one node that does not fit.
  - **Cons:** one bad record keeps a pod-tool's whole backlog out of the graph.

### D12. A client reflects its data in the structure that suits it

A client writes nodes and relations in whatever structure suits its data. Each node has a name, a type of the client's ontology, a value of that type's shape, an author, a time and, where the client gives them, a label and a device. The author is the member the client attributes the node to, stored as given; a client that writes on a member's behalf names that member. A claim, a node about a subject, is one shape among them: the graph values claims as data of high quality, and no client is obliged to make them. A subject is a node too, written by a client like any other, usually of a subject type, which has no fields and so the value `{}`, with its name as the node's label. A claim names its subject by zone, key and name, in its own client's zone or another's, as a relation names its target; while no node is there, the claim is about nothing, and it reads its subject once one is written. Other clients understand its data through the ontologies clients register. A relation leads from a node of the same write to a node of the same partition, in any client's zone.

**Example:** a chat pod-tool writes each message as a node about no subject, related to the message it follows. A notes pod-tool writes the subject `ginger`, a `mee:Subject:v1` labelled "Ginger", under its key `ginger`, and "Ginger's flea treatment is due on the 3rd" as a claim about it. When Alice renames Ginger to "Ginger Snap", the notes pod-tool writes the key `ginger` again with the new label, and every claim about Ginger reads the new name without being written again. A document pod-tool edited by two members at once writes the document its operations merge into.

**Rejected alternatives:**

- One claim per key, from the key's newest record.
  - **Cons:** every pod-tool's data becomes claims. Chat's messages are made claims about a subject that exists only to fill the slot.
- A subject named and typed by the claims about it, the newest claim's name winning.
  - **Cons:** the subject belongs to no client, so none can remove it (D14), and its name is whatever the newest claim says: removing that claim brings an old name back.

### D13. Partitions are the application's, and the engine has no access rule of its own

Every write names its partition, and the engine gives a partition no meaning beyond keeping it apart from the others: it does no sync and knows no members. What partitions stand for is the application's: a pod each, a person's private data, or one partition for everything; the interface may call them pods. Data some readers may not read goes into a partition of its own, or is not written to the graph.

**Example:** the app gives each pod a partition of its own and writes a pod's data only into the graphs of that pod's members.

**Rejected alternatives:**

- A node for some members of its pod alone, built only into those members' graphs.
  - **Cons:** the engine knows members, and a write depends on whose graph it lands in. The product has no direct messages, the case this was for ([why](https://github.com/MeeFoundation/pod-ontologies/blob/main/notes/2026-11-27-no-direct-messages.md)).
- Access labels on nodes, filtered at query time.
  - **Cons:** a query path that misses the filter reads what it should not. A partition does the same with the filter every query already has.

### D14. The engine collects no garbage; a client clears up after itself

The engine takes nothing out by a rule of its own. A node stays until the client that wrote it takes it out: by writing its key again without it, by removing the key, or by clearing everything it wrote. Nothing goes because no other node leads to it or is about it any more. A client leaves the graph in one of two ways. It removes its keys one by one and then unregisters, which drops its registration alone. Or it calls `clear_and_unregister`, which takes out everything it wrote, in every partition, and drops its registration, in one transaction. The application removes a partition whole, and the graph names the partitions it holds, so the application finds those it no longer needs. A vector index's owner removes entries by id, and an entry added again under its id replaces the one before. Beyond these calls the engine undoes only its own unfinished writes (D15). The app is ours, and we trust it to make these calls: a client that leaves without them leaves its data behind, and that is a defect of the client, not something the engine looks for. Since no client owns what the engine would make on its own, the engine makes nothing that a client cannot take out: a subject is a node its client writes and removes like any other (D12).

**Example:** the notes pod-tool removes Alice's only note about Ginger. The note goes, and the subject Ginger, which the notes pod-tool wrote under its key `ginger`, stays until the notes pod-tool removes that key too. Later Alice's app drops the medication pod-tool and calls `clear_and_unregister("meds")`: no medication record is left in any partition, and the notes stay. Alice then leaves "Travel", and the app removes that partition: nothing of "Travel" is left on her phone.

**Rejected alternatives:**

- The engine taking out what nothing needs any more: a subject no claim is about, everything a client wrote when it unregisters.
  - **Cons:** a rule inside the engine decides for every client what it still needs, on every write. It cannot know what a client intends: a subject written before its first claim, or kept for a claim about to be written, would go. It makes the engine larger and more fragile, and the client, which sees from outside what it holds, is the one to decide.
- An index that only takes entries and is deleted whole.
  - **Cons:** a deleted note's text stays searchable until the whole index is made again, which costs a model run per text.

### D15. The engine repairs nothing of its own accord

The engine undoes only what its own writes left unfinished: a bulk load cut short, taken out when the graph opens and before a write. A graph opened with another registry is made again (Open Questions). Nothing else is taken out or made again because the engine judges the graph damaged or out of step: a graph it cannot read is reported to the library client and left as it is. Watching for a zone out of step, and repairing it, is the client's, which sees from outside what the engine cannot: which records it holds, and whether its own last run finished. It compares its keys and revisions with what it has, and takes out and writes again what is wrong. The graph is derived data, so the repair of last resort is to write it again from the records.

**Example:** a pod-tool marks a run of its materialization as started, and the app is killed before the run completes. On the next start the pod-tool finds the run started and never completed, clears and unregisters itself, registers again and writes its zones again. The engine took part only as the place written to.

**Rejected alternatives:**

- The engine checking the graph and repairing it by rules of its own: taking out nodes no key holds, or making the graph again when a read fails.
  - **Cons:** the engine cannot tell damage from data it does not understand, and a repair by rule that misjudges takes out data that nothing then writes again. Every rule is code that runs unasked on every device, and makes the engine harder to reason about.

### D16. The engine gives every node its id

A client names each node within its key, and the engine gives it its id: a random UUID, made on the device that holds the graph the first time a key holds a node of that name, and kept through every write of the key again. A node that leaves its key and comes back gets a new id, and so does every node of a graph made again. A relation names its target by zone, key and name, and the engine resolves it against whatever id the target has, so it survives the target's key being written again. A reader holds on to a node past one read by its kind, key and name, which the queries find it again by; an id serves to move between nodes while they are read.

**Example:** in Alice's graph, Info's claim under the key `c-7f3a`, named `c-7f3a`, gets the id `3f9c…`, and keeps it when Alice edits the claim. Bob writes a claim of his own under the key `c-b0b1`, reusing the name `c-7f3a`: it is a second node with an id of its own, and Alice's claim stays. Bob's laptop holds Alice's claim under another id, which nothing on Alice's phone can tell him.

**Rejected alternatives:**

- The client's id, unique within its zone, a node another key holds left out.
  - **Cons:** ids come from records, and a record's id comes from whichever member wrote it. A member who reuses another's id under a key of their own keeps the honest node out on every device that writes the reused one first.
- An id derived from the node's address, a hash of its partition, kind, key and name, with or without the identity.
  - **Pros:** the same id everywhere and after every rebuild, with no read before a write.
  - **Cons:** every input is known to every member of the pod, the identity's `PdnId` included (ADR-0003), so any member computes another's ids and has a recipe to aim at whatever accepts an id from outside. A random id has nothing to compute.
- A new random id on every write of the key.
  - **Cons:** an edit changes the id of every node of its key, so a reader loses the node it was reading, and a relation by id into the key leads to nothing after it is written again.

## Operating conditions

- **Several identities on one node** changes the outcome: the application makes each identity a graph of its own, in a directory of its own, and each client registers with each graph it writes (D2, D3, D7). A directory one open graph holds is refused to another (storage).
- **One device or several** changes nothing in the engine. Each device's graph holds what its clients wrote; that the same data gives the same graph on every member's device is the clients' (Risks).
- **The process ends without warning, the device restarts:** the graph and the indexes are on disk (D3). A key's write, a removal, a bulk load and an index entry cut short by the process's end are each found whole or not at all when the graph is opened again (storage). The clients then bring their zones in step with what they hold.
- **The disk fills:** a bulk load stages its rows as files in the graph's directory, and a full disk fails it. The engine then takes out what the load wrote and applies the keys one at a time (materialization interface, scenarios on a bulk load that fails); those writes, and a vector index's, fail when the disk has no room left for them, and the writer is told.
- **Clocks disagree, and step back:** the engine orders nodes by the time their client gives. Which edit of a key wins is the client's, decided before it writes.
- **Membership moves:** which partitions a reader's handles are made for is the application's. A partition's data stays in the graph until its clients remove its keys.
- **An unstable connection, a device linking late:** no effect. The engine holds only what its clients write; what reaches the device later is written when it arrives.

## Risks / Trade-offs

- **Partitions kept apart by a filter.** Every query of a shared graph is filtered by partition. A query path that misses the filter reads every partition on the device, so every read path has a test that a partition outside its scope contributes nothing.
- **A client that writes differently on different devices** makes two members' graphs differ, and nothing detects it.
- **A graph on disk can fall out of step with its clients.** What changed while the app was closed reaches the graph only once its client writes it after the start (D3), and a client that does not read its keys back keeps what it has since dropped.
- **The graph is protected by the app's sandbox, not encrypted by the engine.** On Android, other apps cannot read the app's private storage, and that is the files' protection for now. A desktop has no such sandbox (Open Questions).
- **Data reaches the graph after its client has it.** Another client reads it some milliseconds later, a backlog longer. How a screen hides that is the UI's (ADR-0019).
- **A vector index is scoped by its owner alone.** A search reaches every entry its owner put in, with no partition filter of the engine's. An owner that indexes a pod its reader may not read lets that reader search it.
- **A kept vector index can fall out of step** with the data its entries were made from, and keeping it in step is its owner's.
- **The vector extension's linking.** The extension is merged into the engine's archive, which the lbug crate links whole into every binary built against the crate, an application for Android among them.
- **LadybugDB from a release.** A build downloads the release's archive for its machine from MeeFoundation/ladybug, which therefore stays public, its releases immutable. The lbug crate checks no digest: a release that cannot change stands in for one. A build for Android names the release's Android archive itself, since the lbug crate picks an archive by the build machine.

## Migration Plan

The crate is new, and nothing in mee-pdn depends on it or changes with it. An application adopts it by depending on it, registering its clients with each graph it makes and writing their data through the interface. pdn-agent, which already uses the crate, changes with it.

## Open Questions

None blocks this change.

- **Does a screen show a change through the engine?** Unresolved, open and non-blocking (ADR-0019, More Information).
- **Encryption at rest on a desktop.** On Android the engine relies on the app's private storage, which other apps cannot read. A desktop has no such sandbox, and whether the graph's files are encrypted there, and with what key, is open. mee-core's agent takes a database encryption password beside its file.
- **The registry changes between app versions.** A graph kept across restarts is opened with the registry of the app version that opens it, and what becomes of nodes whose type the new registry no longer holds is open. It is part of the wider question of ontology versions, and of data written under different versions of the ontologies, left to a separate ADR on the graph data's lifecycle. Until then, a graph opened with another registry is made again, with its clients' registrations and no nodes, and its clients write their data again: the graph is derived data, and writing it again in full is enough for now. A client's own ontology changing is decided (D7): the engine keeps the client's zones under the new ontology and checks nothing, and moving the data is the client's.
- **Type inheritance** may be fragile in edge cases and needs testing on its own (ontology registry, More Information).
- **Links that others follow.** A node id is the graph's own and another on every device (D16), so a link Alice sends Bob, or a citation shown in a pod, names the node by its kind, key and name, or by an ontology URI. Which of these is the public reference, and who resolves it, is open; it moves to the ADR on the graph data's lifecycle.
