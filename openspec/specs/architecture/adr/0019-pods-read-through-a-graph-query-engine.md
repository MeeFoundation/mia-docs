---
status: accepted
date: 2026-11-23
---
# Pods read Pod data through a graph query engine

> **Created by Claude, proofread by Max.** 

## Context and Problem Statement

A pod's data is written as records into the pod's record store, and the record store is what syncs among the pod's members. Each [pod-tool](../language/pod-tool.md), an application unit that keeps one kind of pod content, writes its own records and keeps its own internal state.

Reading that data takes more than looking records up. A pod's screen (conceptually, if we talk about a graphic UI layout and design) shows one pod-tool's data a page at a time, newest first. A search in the app finds a word in the data of several pod-tools at once. 

That graph is derived from the records. Each device builds its own from the records it holds, so the same records give the same graph on every member's device, and a graph that is lost is built again from them. One graph on a device (per 1 person or 1 user) holds every pod its person is in. Both properties break if readers reach the graph database themselves. A reader that writes into the graph creates data no other device has and the next rebuild loses. And every reader depends on the database's schema and query language, so a change to either touches all of them.

How do pods query pod data as a graph without reaching the graph itself?

## Decision Drivers

* A pod's data reaches only a party entitled to it: a pod's screens and pod-tools read that pod alone.
* The record store is the only thing that syncs. The graph on each device follows from the records, and nothing else writes it.
* One query reaches the data of several pod-tools.
* A pod-tool decides which of its state is reflected in the graph and how, and may keep some of it out. A pod-tool added later reaches every reader this way, with no reader changed.
* The engine depends on no pod-tool. Pod-tools use the engine's interface, and the record store and the engine work with no pod-tool present.
* No code outside the engine reaches the graph database, for any purpose, search by meaning included, so none depends on its schema or query language.

## Considered Options

* A graph query engine between the readers and the graph.
* Readers query the graph database directly.
* Each pod-tool answers queries over its own records, with no shared graph.
* The graph syncs among the pod's members, and each reader queries its copy.

## Decision Outcome

Chosen option: "A graph query engine between the readers and the graph", because it is one place that keeps the graph derived from the records and every read within the pods its reader was given, and it answers a query across pod-tools and pods as one query.

The graph query engine is the only way to the graph database:

* **It provides an interface for pod-tools to reflect their internal state as graph representations that conform to the (to their) ontology.** Which state is reflected, and as what, is the pod-tool's to decide; the engine holds only what a pod-tool reflects through the interface and never reaches into a pod-tool's state on its own. The engine calls no pod-tool and reads no record: a pod-tool writes what it reflects into the engine. Whether a screen shows a change through the engine or before it reaches the engine is unresolved, open and non-blocking (More Information).
* **It depends on no pod-tool.** Pod-tools are consumers of that interface, not parts of the engine. The record store and the engine work with no pod-tool present, and a pod-tool is added or removed with no change to the engine.
* **It can keep data apart in partitions.** Data can be subdivided into partitions, such as one for each pod, and the engine's interface may call them pods. Whether and how other data is partitioned, such as a person's private data, is the application's choice. A pod is a unit of sync, which the engine does not do, so the engine gives a partition no meaning beyond keeping it apart from the others. How access is arranged, such as a pod's screens and pod-tools reading that pod alone and a question across a person's pods reading all of them, is the application's design; the engine offers the means to build it.
* **It answers queries.** It finds, counts and pages through the data by type, field, subject, pod-tool and partition, and reads the types the data is typed by.
* **It scopes every query.** The partitions and pod-tools a reader reaches are fixed when the reader is handed its access, by the code that hands it over, and no query widens them.
* **It searches by meaning.** It keeps indexes of texts with the vectors their owner made, and finds the texts nearest to a vector. It makes no vectors itself.
* **It writes no records and takes writes only through its interface.** A write of pod data goes to the record store, through the pod-tool that owns it, and reaches the graph when that pod-tool reflects it.
* **It owns the graph database.** No code outside the engine opens the database or uses its query language; every use of the database is one of the engine's interfaces.

**Example:** Alice opens a list in her pod "Ginger" whose pod-tool holds 50 entries, some written by Bob on his laptop. Bob's entries reached her phone through the record store, and the pod-tool reflected each into the engine as it arrived. Her screen asks the engine for that pod-tool's newest 20, and gets "entry 49" down to "entry 30" and a total of 50. Bob's phone, asking the same of its own engine, gets the same page from the same records.

### Consequences

* Good, because the record store stays the only thing that syncs, and a device's graph can be built again from it at any time.
* Good, because which pods a read reaches is decided in one place, for every reader.
* Good, because a query across pod-tools or across pods is one query.
* Good, because the graph database and its schema can change behind the engine with no reader changed.
* Bad, because data reaches the graph shortly after its pod-tool has it, not at once: an artifact one pod-tool produces is readable by another through the engine some milliseconds later, and a large backlog over a longer time. How a screen hides that delay, as with optimistic updates, is the UI's design, not the engine's.
* Bad, because partitions in one shared graph are kept apart by a filter the engine applies to every query. A query path that misses it reads every partition on the device, so every path needs a test that a partition outside its scope contributes nothing.
* Neutral, because a pod-tool's state is readable only as far as the pod-tool reflects it through the engine's interface. Pod-tools offer no other way to read their state, so what a pod-tool keeps out of the graph no other reader reaches.
* Neutral, as this adr establishes no means to ensure the data race conditions, such as "data is written to the graph but not yet synced to other Alice's devices" - this remains unresolved as out-of-scope for this adr.

## Validation

The decision holds when no code reaches the graph database except through the engine, vector search included, a partition outside a reader's scope contributes nothing to any of its reads, a graph built again from the same records reads the same, and the record store and the engine build and answer queries with no pod-tool present.

## Pros and Cons of the Options

### A graph query engine between the readers and the graph

* Good, because access, consistency with the records and the query language are each handled once.
* Bad, because every reader goes through one component, which must offer every kind of query a reader needs.

### Readers query the graph database directly

* Good, because a reader has the whole query language.
* Bad, because every reader applies the pod filter itself, and one that forgets it reads every pod on the device.
* Bad, because a reader can write into the graph, and what it writes exists on one device only and is gone after a rebuild.
* Bad, because every reader depends on the schema and the query language.

### Each pod-tool answers queries over its own records, with no shared graph

* Good, because there is no graph to keep apart from the records.
* Bad, because a search across pod-tools is one query per pod-tool, merged by the reader.
* Bad, because a pod-tool with more than a screenful of records needs indexes and paging, so each pod-tool ends up with a query engine of its own.

### The graph syncs among the pod's members, and each reader queries its copy

* Good, because a new device receives a graph already built.
* Bad, because two things sync where one is enough, and the two can disagree.
* Bad, because a pod's graph on one device holds data that belongs to one member only, such as that member's embeddings, and it would have to be kept out of what syncs.

## More Information

### Unresolved, open and non-blocking: does a screen show a change through the engine?

Two pathways for a change to reach a screen both make sense. In the first, the screens draw from the engine: a long list of forms is paged and searched by the engine, so the forms pod-tool needs no paging or search of its own and stays passive in this. In the second, the pod-tool is where a change first appears, so a form shows its new value at once and the change syncs after. A pod-tool draws nothing itself, since the screens are React Native or Kotlin, so the second pathway is about what the screen reads first, not about the pod-tool. The two are less at odds than they look: the engine's part, taking writes and answering queries, is the same under either, which is why the question does not block this decision.
