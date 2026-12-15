---
status: proposed
date: 2026-12-08
---
# Pod-tools write, replace and remove their own graph data, and write it again from the records when it is lost

> **Proofread by Max.**

## Context and Problem Statement

Readers (any consumer of the query api) read pod data through the graph query engine ([ADR-0019](0019-pods-read-through-a-graph-query-engine.md)). Each [pod-tool](../language/pod-tool.md) writes its records into the pod's record store (KV), which syncs among the pod's members. On each device, the pod-tool then reflects its records into the graph: it turns them into nodes and relations and writes them through the engine, one key at a time. A key is the unit a pod-tool writes and replaces, and the pod-tool chooses it: usually one item, such as a note, with every record written for that item. The graph is kept on the device across restarts.

The graph's data therefore has a lifecycle of its own, beside the records':

* It comes in when a pod-tool reflects a record.
* It is replaced when the records behind it change, or when the pod-tool is updated to another ontology.
* It leaves when 
  - a record is deleted, which leaves the record's tombstone in the record store, 
  - when a pod-tool is taken out of a pod or out of the app, 
  - when Alice leaves a pod, 
  - and when the app ships another registry of types.
* It has to survive failures: the app dies in the middle of a write, the disk fills, power is lost and the graph's file is damaged, or a second process opens the same graph.

ADR-0019 makes the engine passive: it calls no pod-tool and reads no record. So the engine cannot tell data still wanted from data no longer wanted, or data lost from data never written. Who drives each step of the lifecycle, what each failure leaves behind, and how lost data comes back?

**Example:** Alice's app replaces its forms pod-tool with a new one whose ontology the old forms do not fit. The old forms' nodes have to leave every pod's part of the graph. The engine cannot see that nobody wants them any more, so unless someone removes them, they stay for good.

## Decision Drivers

* The graph is derived. Every node was made from records the record store still holds, so whatever the graph loses can be made again.
* The engine cannot see a pod-tool's records, so only the pod-tool can tell what its part of the graph should hold.
* A rule that guesses wrong is worse than no rule. A rule that removes data it misjudges loses it, and nothing writes it again.
* A failure must never leave a half-written key. After a crash a key holds its new content or its old content, never a mix, so the pod-tool can tell exactly what to write again.
* The pod-tools and the app are our own code. A pod-tool that breaks the lifecycle is a defect to fix in that pod-tool, not a case for the engine to handle.
* Writing a pod-tool's data again is affordable at today's sizes.

## Considered Options

* The engine manages the lifecycle by rules of its own.
* Each pod-tool drives its own data's lifecycle by explicit calls, and the app drives what spans pod-tools.
* Data moves between ontology versions in place.

## Decision Outcome

Chosen option: "Each pod-tool drives its own data's lifecycle by explicit calls, and the app drives what spans pod-tools", because only the pod-tool sees both its records and what it wrote, and writing derived data again from its source cannot lose anything.

The engine does only what it is told, and every write it takes is whole or not at all. The rest of this section follows the data through its life.

**Example:** the life of one of Alice's notes on her phone, in the pod "Ginger".

| what happens | who does what | what the graph holds |
|---|---|---|
| Alice writes the note "flea treatment on the 3rd" | the notes pod-tool writes the note's key | the note, about the subject Ginger |
| Alice edits the note | the notes pod-tool writes the key again | the edited note, under the same node id |
| an app update changes the notes ontology | the notes pod-tool registers its new ontology, then writes every key again | the same notes, under the same node ids, in the new shape (or, deemed just as good - pod-tool invokes full cleanup and then creates the nodes again)|
| the app is killed while 500 notes are written | nothing at once; the engine drops its own unfinished bulk write when the graph opens | all of a key or none of it, for every key |
| the app starts again | the notes pod-tool compares its keys with its records, and writes what is missing | all 500 notes |
| Alice deletes the note, the only one about Ginger | the notes pod-tool removes the note's key, then the subject Ginger it wrote | neither |
| the notes pod-tool is taken out of "Ginger" | the notes pod-tool removes all its data in "Ginger" | no note in "Ginger"; other pods' notes stay |
| Alice leaves "Ginger" | the app removes the partition of "Ginger" | nothing of "Ginger" |

### Coming in

* **Only a pod-tool writes, and only its own data.** It writes through the engine's interface, one key at a time. Every node belongs to one pod-tool and one key, so it can always be traced to the pod-tool that wrote it and removed by it. A subject, the thing claims are about, is a node like any other, written by a pod-tool.
* **The engine gives every node its id, and nothing kept outside the graph uses it.** A pod-tool names a node within its key, and the engine gives it a random id on the device. The node keeps that id while its key holds it, and gets a new one when the graph is built again. Anything kept longer than one read, such as a citation or a saved search result, names the node by pod-tool, key and name, and finds it again by them. The id cannot come from the data, since records sync to every member of the pod and any member could choose an id that collides with another's. For the same reason it cannot be computed from the node's address: every member knows the pod, the pod-tool, the key and the identity, and could compute another's ids.

### Being replaced

* **Writing a key again replaces exactly what the key held.** Its nodes and relations go and the new ones come in. A node that keeps its name keeps its id. Nothing under another key changes, even if it pointed at a replaced node.
* **Each key carries a revision the pod-tool chooses**, a marker that changes when the key's records change. On catch-up after a start, the pod-tool writes only the keys whose revision differs from what its records give.
* **An ontology change is the pod-tool's to carry through, and the engine checks no compatibility.** A pod-tool that registers again with another ontology keeps its data, and the engine does not ask whether the data fits. A compatible update, such as notes 1.1 after notes 1.0, stays the same pod-tool: it writes its old data again in the new shape. An incompatible one is a new pod-tool: forms 2 registers under a name of its own and writes every pod's forms from their records, and the app clears out forms 1. Two pod-tools may declare the same type, and either may write it. The engine enforces none of this, and a pod-tool that breaks it is a defect for its developer to fix.

### Leaving

* **The engine collects no garbage.** Nothing leaves the graph by a rule of the engine's. A node stays until the pod-tool that wrote it removes it, even if other nodes still point at it. Every removal is a call by a pod-tool or by the app.
* **Each way out has one call and one caller.**

  | data leaves because | what is called | by whom |
  |---|---|---|
  | a record is deleted, or no longer makes a node | the key is written again, or removed | the pod-tool |
  | a pod-tool is taken out of a pod | every key it holds in that pod's partition is removed | the pod-tool |
  | a pod-tool leaves the app, or is replaced by an incompatible one | everything it wrote, in every partition, is cleared in one step, and it is unregistered | the app |
  | Alice leaves a pod, or the device no longer holds it | the pod's partition is removed | the app |
  | the app ships another registry of types | the graph is built again, empty, with every pod-tool still registered | the engine, when it opens the graph |

* **Unregistering drops the registration alone.** A pod-tool that wants to leave its data behind clean either removes its keys first, or asks the engine to clear and unregister it in one step. A pod-tool that leaves without either leaves its data behind, and that is its defect.
* **The record store keeps a tombstone; the graph keeps nothing.** The record store deletes a record by replacing it with a tombstone: the record's content is erased, and what identifies the record stays. The tombstone is never removed, so a device that missed the deletion still converges on it, and the hash chain of the device that wrote the record still leads through it ([ADR-0017](0017-keri-identity-layer.md)). Replacing a claim or an immutable-document is deleting it and writing a new one; a mergeable-document is edited in place. The graph keeps no tombstone: when a record reads as deleted, its pod-tool removes the record's nodes whole. A deletion can later lose acceptance, for example when a device that was revoked wrote it, and the content then comes back; the pod-tool writes the key again, as for any record that arrives. The record store deletes nothing yet: the open change `pods-record-deletion` proposes how it will.

### Surviving failures

* **Every write is whole or not at all.** After a failure or a crash, each of these is found complete or not done:
  * writing or removing one key;
  * a bulk write, which loads many keys into an empty part of the graph at once;
  * clearing a pod-tool's data and unregistering it;
  * building the graph again for another registry, which keeps every pod-tool's registration even if it is cut short;
  * adding an entry to a search index.

  A write of many keys outside a bulk write is whole per key, not as a batch. A crash in the middle keeps the keys already written, and catch-up writes the rest.
* **What each failure leaves, and how the data comes back.**

  | failure | what the graph holds afterwards | who notices | how the data comes back |
  |---|---|---|---|
  | the app dies while a key is written | the key as written, or as before | the pod-tool, on catch-up, by its revision | the pod-tool writes the key again |
  | the app dies during a bulk write | none of the bulk write's keys | the engine, which drops it; then the pod-tool | the pod-tool writes the keys again |
  | the app dies between keys | the keys written before it died | the pod-tool, on catch-up | the pod-tool writes the missing keys |
  | a bulk write fails, as on a full disk | none of the bulk write's keys | the engine | the engine writes the same keys one at a time, at once |
  | part of a key cannot be stored, or does not fit its ontology | the key without that part, marked to be written in full next time | the pod-tool, through the engine's report of what was left out | the next write of the key runs in full; a node that does not fit stays out until its pod-tool is fixed |
  | the app dies while the graph is built again for another registry | every registration, and no data | the engine, when it opens the graph | the engine finishes the rebuild, and the pod-tools write their data again |
  | the app dies while a search index is written | every entry whole or absent; an index cut short while being made opens empty | the index's owner | the owner adds its entries again |
  | power is lost, or the storage fails, and the graph's file is damaged | files the engine cannot read | the engine, which reports the graph unavailable and leaves the files as they are | the app removes the graph and opens a new one; every pod-tool writes its data again |
  | the graph opens, but some reads fail | the graph as it is | each failing read is reported | open (see Open Questions) |
  | a second process opens the same graph | the first process's graph, unchanged | the engine, which refuses the second open | nothing to repair; when the first process ends, crash included, the graph is free again |

* **The engine undoes only its own unfinished work.** It drops an unfinished bulk write, finishes a rebuild it started, and builds the graph again when it is opened with another registry. It repairs nothing else. It never judges the graph damaged or out of step with a pod-tool.
* **A pod-tool notices its own losses.** It compares the keys and revisions the engine holds for it with its records. It can also mark each run of its reflection as started and completed: a run started, never completed and past its timeout means its data is suspect, and the pod-tool writes it again. (If the data sync engine has sync-events, they can potentially be used to trigger the data reconciliation events (key-based, fast))
* **A graph that cannot be read is the app's to replace.** The engine reports it and touches nothing. The app decides to remove the graph and open a new one, and the pod-tools fill it again.
* **Every repair is writing again from the records.** A key, a pod-tool's data or the whole graph, whichever is suspect, is written again from the records it was made from. Writing everything again is the repair of last resort, and it is enough for every case above at today's sizes.

### Consequences

* Good, because the engine holds no rule that can guess wrong and remove data.
* Good, because every step of the lifecycle has one caller, so data left behind points to the call that was missed.
* Good, because a crash leaves every key whole, old or new, so catch-up finds exactly what to write again and no reader ever sees a half-written key.
* Good, because every repair is the same operation, writing again from the records, which is the normal path and already tested as such.
* Bad, because a missed call leaves data in the graph for good. Nothing notices a pod-tool that left without clearing up.
* Bad, because a repair or an ontology change writes a whole pod-tool's data again, and for texts searched by meaning, computes every vector again. That is fine at today's sizes and not at every size.
* Bad, because every pod-tool does its own checking, and one that checks nothing keeps what it lost until the whole graph is built again.
* Bad, because a node id cannot be kept outside the graph, so everything kept names nodes by pod-tool, key and name instead.
* Bad, because "pod-tool left -> data gone" prevents cross-tool data reuse.

## Validation

The decision holds when the graph query engine's specs state the engine's side and its tests prove it:

* The [storage spec](../../components/mee-pdn/graph-query-engine/storage/spec.md) states that a write cut short is whole or not at all, a search index's entries included, that the engine repairs nothing of its own accord, that an unreadable graph is reported and left as it is, and that one graph is held by one process.
* The [materialization interface spec](../../components/mee-pdn/graph-query-engine/materialization-interface/spec.md) states that writing or removing a key takes out what the key held and nothing else, that the engine gives every node its id, that registering again checks no compatibility, that the engine collects no garbage and a pod-tool clears up after itself, and that a failed bulk write falls back to one key at a time.
* The [vector index spec](../../components/mee-pdn/graph-query-engine/vector-index/spec.md) states that an index whose making was cut short opens empty.

Every scenario in those specs is a test of the engine. The tests of a write cut short end a real process at a chosen point of the write, then open the graph again and check what is left.

## Pros and Cons of the Options

### The engine manages the lifecycle by rules of its own

For example, a garbage collector that removes nodes nothing points at, a check that refuses an ontology the stored data does not fit, or a rebuild whenever a read fails.

* Good, because no pod-tool has to clear up after itself or check anything.
* Bad, because the engine cannot tell data no longer wanted from data still wanted, or damage from data it does not understand. A rule that guesses wrong removes data that nothing writes again.
* Bad, because every rule runs unasked on every device, and makes the engine harder to reason about and more fragile.

### Each pod-tool drives its own data's lifecycle by explicit calls, and the app drives what spans pod-tools

* Good, because the pod-tool sees what the engine cannot: its records, and whether its last run finished.
* Good, because writing derived data again from its source loses nothing.
* Bad, because a missed call goes unnoticed, and a repair is coarse: a pod-tool's whole data, or the whole graph.

### Data moves between ontology versions in place

* Good, because nothing is written again from the records, so a migration costs little.
* Bad, because every pair of versions needs a transformation, written and tested, and the engine has to run code that knows its pod-tools' ontologies.
* Neutral, because it can be added later for a pod-tool whose data is too large to write again, without changing the rest of this decision.

## Open Questions

* **When a left pod's partition goes.** The partition can be removed the moment Alice leaves the pod, or at the next start of the app. Until it is removed, the pod's data is still on the device, though no reader reaches it.
* **Links that outlive a rebuild.** When Alice sends Bob a link to a note, the link needs a name that does not change from device to device. Whether that is the node's pod-tool, key and name, or an ontology URI, and who resolves it, is open.
* **Who may write under a key.** A member who writes a record under another member's key writes into the same node, since a pod-tool merges every record under a key. Whether a pod-tool's keys belong to one author is each pod-tool's decision today, and no rule says so.
* **Records written under an older ontology.** Alice's phone runs forms 1 and her laptop forms 2, and the laptop receives forms 1 records through sync. Whether a record names the ontology version it was written under, and what a newer pod-tool does with an older record, is open. The older ontology has to stay available for as long as such records exist.
* **A registry of pod-tools.** A pod-tool identifies itself to the engine by its name alone, which proves nothing. A registry of pod-tools by identity and a hash of each version, shipped with the app, would tell versions apart. Whether it is needed, and where it lives, is open.
* **Run markers.** Is marking a run as started and completed each pod-tool's own, or a shared mechanism of the app's? Where is the marker kept, and what timeout makes a run suspect?
* **Registry changes that keep data.** Another registry builds the whole graph again today. Keeping the nodes whose types the new registry still has would make app updates cheaper, at the cost of deciding what happens to the rest.
* **A write that fails for a reason other than its data.** When a key's write fails, the engine tries each of its nodes alone and writes the key without the ones that fail. That is right for a value the database refuses. A full disk takes the same path, and depending on where it strikes, the key can be written holding less than before, marked to be written in full next time. Whether the engine should tell a full disk from a refused value, and refuse the whole write instead, is open. This was found by reading the engine's code and has not been tested.
* **Partial damage.** A graph that opens but fails some reads reports each failing read. Whether the app should take repeated failures as a sign to build the graph again, and after how many, is open.
