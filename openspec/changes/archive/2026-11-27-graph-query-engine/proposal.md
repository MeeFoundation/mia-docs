# Proposal: graph-query-engine

> Proofread by Max.

## Why

[ADR-0019](../../../specs/architecture/adr/0019-pods-read-through-a-graph-query-engine.md) puts a graph query engine between the graph database and all code that uses it: pod-tools write records, and every reader queries the pods' data as a graph through the engine. This change specifies the engine, as the mee-pdn crate `graph-query-engine`.

The engine is a passive overlay on LadybugDB, used like a database: registered clients write their data into it, and it checks that data against the ontology, stores it and answers queries over it. It calls no client, reads no record and decides nothing about when data arrives. It knows nothing of the application built on it, and it can be embedded on its own, by any code that wants its data queryable through an ontology. None of LadybugDB is in what its users see.

**Example:** Alice opens the notes of "Ginger", which holds 50 of them. The notes pod-tool wrote each note into the engine as it had it, Bob's among them as they reached her phone. Her screen asks the engine for the newest 20 and gets "note 49" down to "note 30", and 50 in all. Bob's phone, whose notes pod-tool wrote the same notes into its own engine, gets the same page.

## What Changes

- **Materialization interface.** The engine's write interface. A client, a pod-tool or any other producer of data, registers with a graph, with its kind and its ontology, and then writes its data under keys of its own choosing: a write replaces what a key held, and a removal takes it out. A client reflects its data as nodes and relations in the structure that suits it; a claim, a node about a subject, is one shape among them, and a subject is a node its client writes. Every write names its partition, which the application chooses and may call a pod. What does not fit the client's ontology is left out and reported to the writer, and many keys written at once load in bulk. The engine takes nothing out by a rule of its own: a client removes what it wrote, key by key or all at once when it leaves, and the application removes a partition whole. The engine depends on no client.
- **Ontology registry.** The graph is typed by mia-ontologies with the application ontology on top, loaded into the graph, a type read as each type it extends. Any code can check a value against its type's shape.
- **Queries.** A handle reaches only the partitions it was made for, and every client's zone in them. Through it a reader finds, counts and pages through nodes by type, field, subject and the client that wrote them, follows their relations, and reads which types are present in each partition and how much is claimed about each subject. Every result says which partition, client, author, time and device it is from. A handle takes no writes.
- **Vector index.** An owner indexes texts with vectors it made, replaces and removes them by id, and finds the texts nearest to a vector. An index is kept on its device across restarts until its owner deletes it, and it runs on every platform the app is built for, with nothing to install.
- **Storage.** The graph and the vector indexes are kept in one directory the library client names, and survive the app's restart. On Android that is a directory under `getFilesDir()`, the app's private storage, and its absolute path crosses the uniFFI interface as a string. The engine writes nothing outside it, a bulk load's staging included. A write the process's end cuts short is kept whole or not at all. A client reads the keys its zone holds, with the revision it wrote each with, to bring its zone in step after a start.

## Out of Scope (deferred)

- **The pod-tools' side:** reading their records, deciding what to write into the engine and when, bringing their zones in step after a start, and what their records stand for. These belong to the pod-tools, and to the tool-focused crate proposed next.
- **Whether a screen shows a change through the engine or before it reaches it.** Unresolved, open and non-blocking (ADR-0019, More Information).
- **An application's use of the engine:** which partitions it makes and what they stand for, which handles each reader gets, what it indexes and how it makes vectors.
- **Operating conditions with no effect here:** an unstable connection and a device linking late change nothing in the engine, which holds only what its clients write. The others are walked in the design.

## Capabilities

### New Capabilities

- `components/mee-pdn/graph-query-engine/materialization-interface`: how a client registers and writes its data into the engine, and what the engine does with it.
- `components/mee-pdn/graph-query-engine/ontology-registry`: the types the graph is typed by, and the check of a value against its type.
- `components/mee-pdn/graph-query-engine/queries`: what the engine answers, and within which partitions.
- `components/mee-pdn/graph-query-engine/vector-index`: search by meaning over texts and the vectors their owner made.
- `components/mee-pdn/graph-query-engine/storage`: where the graph and the indexes are kept, and what survives a restart.

### Modified Capabilities

None.

## Impact

- **A new crate in mee-pdn**, `crates/graph-query-engine`, on LadybugDB ([ADR-0001](../../../specs/architecture/adr/0001-ai-assistant-data-storage.md)), which brings a C++ library behind a foreign-function boundary into the workspace, built with its vector extension linked in. The crate is the only code that depends on LadybugDB; none of LadybugDB's types are in its interface.
- **The workspace's build.** LadybugDB comes prebuilt, with the vector extension linked in, as a release of MeeFoundation/ladybug; the workspace's Cargo configuration names the release, and the lbug crate downloads its archive. CI and the rest of mee-pdn do not change.
- **The SDK** exports the engine to the app over uniFFI, its reads and the graph's directory, which crosses as a string, as mee-pdn's mobile host takes its storage directory. That is the SDK's change; this one does not touch the SDK.
