---
status: proposed
date: 2026-12-15
---
# Pod-tools every host shares are part of the platform

> Created by Claude; not proofread yet.

## Context and Problem Statement

A pod's members keep their content in it through [pod-tools](../language/pod-tool.md): a note, a chat, structured information about the people and things the pod is about. Each pod-tool writes its content as records into the pod's record store and reads it back from there. The platform stores, admits and syncs those records and gives them no meaning: a payload is opaque bytes, and a mergeable-document's operations reach a reader as they were written, unmerged.

So far each application carries its own pod-tools. Two applications that show the same note must then decode the same bytes and merge the same operations into the same text, or a note Alice edits in one application reads differently to Bob in another. Keeping two implementations in step takes a written format, shared test vectors and a test of each implementation against them, and it still breaks with the first change that lands on one side only.

How do the pod-tools of every host read and write a pod's content alike?

## Decision Drivers

* Every member reads a pod's content the same way, whichever application they use: the same records give the same note and the same claims.
* A mergeable-document reads the same on every device, whatever order its operations arrived in, and keeps every member's concurrent edits.
* The record store and the pods service stay as they are: they give a record no meaning and work with no pod-tool present.
* A pod-tool reflects its content into the graph through the graph query engine's interface, as every pod-tool does ([ADR-0019](0019-pods-read-through-a-graph-query-engine.md)).
* What a person sees and what a model sees of a pod-tool stay the application's: screens, timers, tool descriptions and permissions.

## Considered Options

* A pod-tool that hosts share is a component of the platform, above the record store, which every host links.
* Each application implements the pod-tools it needs, against written formats and shared test vectors.
* The pods service decodes and merges records, and hands a reader a document's state.

## Decision Outcome

Chosen option: "A pod-tool that hosts share is a component of the platform", because one implementation of a format and its merge reads alike everywhere it is linked, with no second implementation to keep in step.

* **It is above the record store.** A shared pod-tool owns its records' format, the merge of its mergeable-documents, and its reflection into the graph. The record store and the pods service learn nothing of it.
* **It reaches the record store through the host.** The host gives it one identity's access to one pod, and every record it writes is under that identity's own name, as the pods service writes every record. It depends on no host.
* **It merges on every reader.** The merge of a mergeable-document runs in the pod-tool that owns the document's format, on each reader, from the operations the reader holds. What the merge needs travels in the operations themselves.
* **Its types are the host's.** The ontology a pod-tool's data is typed by is the host's, as it is for the graph query engine: the pod-tool names which of its types it uses.
* **What people and models see is the host's.** The component offers a typed interface, and each host builds its screens, its timers and its tools for a model on it.

**Example:** Alice edits the note "Trip" on her phone while Bob edits it on his laptop, each in a different application that links the same notes pod-tool. Both applications decode both members' operations with the same code and fold them by the same rules, so both show "Hello brave world", with "world" in bold.

### Consequences

* Good, because a format and its merge have one implementation, and a fix reaches every host that links it.
* Good, because the record store and the pods service stay free of every format.
* Bad, because a host that cannot link the component, such as one written in another language, still carries an implementation of its own, held to the component only by the shared test vectors.
* Bad, because every reader merges for itself: a document's state is computed on each device from all of its operations.
* Neutral, because a pod-tool only one application uses stays that application's, and moves into the platform when a second host needs it.

## Validation

The decision holds when every implementation of a shared format reads that format's test vectors alike, two members' concurrent edits of one document read the same on both their devices, and the record store and the pods service build and pass their tests with no pod-tool present.

## Pros and Cons of the Options

### A component of the platform, above the record store

* Good, because a format, its merge and its reflection into the graph are written, tested and fixed once.
* Good, because the layers that sync records stay as they are.
* Bad, because a host in another language cannot link it.

### Each application implements its own pod-tools

* Good, because each application keeps its own language and its own release cadence.
* Bad, because every format and merge has as many implementations as there are applications, and a change has to land in all of them before any member writes with it.

### The pods service decodes and merges records

* Good, because every reader of the pods service gets a document's state with no code of its own.
* Bad, because the layer that syncs records learns every format, and each new pod-tool changes it.

## More Information

The open change `pods-mergeable-document-merge` asks which merge a mergeable-document takes and where it runs. For notes, the change `pod-tools` takes a merge of the platform's own, run in the notes pod-tool on every reader, with each operation naming what it depends on.
