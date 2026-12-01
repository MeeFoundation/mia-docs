# Storage

> Proofread by Max

## Purpose

Where the graph query engine keeps its graph and its vector indexes, and what of them survives a restart ([ADR-0019](../../../../architecture/adr/0019-pods-read-through-a-graph-query-engine.md)). The library client, the code that opens the graph (on Android, the app through the SDK's uniFFI binding), names one directory, and the engine keeps everything in it: the graph, every vector index, and the files a bulk load stages. It knows its sandbox, so the engine derives no location of its own. A library client is not one of the clients that register and write ([materialization interface](../materialization-interface/spec.md)), though one program can be both. On Android the app names a directory under `getFilesDir()`, its private storage, which other apps cannot read. The location crosses the uniFFI interface, which the SDK exports, as a string, the directory's absolute path, as mee-pdn's mobile host takes its storage directory. On Android the app's private storage is the files' protection: the engine does not encrypt them. The graph and the indexes survive the app's restart as they were written. The graph is still derived data: a graph that is lost is written again by its clients.

## ADDED Requirements

### Requirement: The library client names the directory, and the engine writes nowhere else

The engine SHALL open a graph in a directory its library client names, and SHALL NOT derive a location of its own or read one from the environment. It SHALL write nothing outside that directory: the graph, every vector index, and the files a bulk load stages SHALL all be in it. Over the uniFFI interface, which the SDK exports, the directory SHALL cross as a string holding its absolute path.

**Example:** the app on Alice's phone names the directory `graph` in its private storage, and hands its absolute path across the uniFFI interface.

```kotlin
val dir = File(applicationContext.filesDir, "graph")
// dir.absolutePath, such as /data/user/0/<app id>/files/graph, crosses as a string
```

The graph, the index the app makes, and the files of the bulk load that writes Alice's notes after she installs the app are all under that directory.

#### Scenario: Everything the engine writes is in the named directory

- **WHEN** a graph is opened in a directory, a client writes 40 keys at once at a threshold of 10, and an index is made with entries
- **THEN** every file the engine wrote is in that directory, and the process's temporary directory holds none of them

### Requirement: A graph survives a restart as it was written

A graph opened again in the directory it was kept in SHALL hold every node, relation and subject its clients wrote before it was closed, each as it was written, and every client's registration. A client registered before SHALL write again with no new registration, and registering again SHALL replace its ontology for the writes that follow. The graph SHALL be typed by the registry it is opened with.

**Example:** the notes pod-tool has written 50 notes into the partition of "Ginger". The app restarts and opens the graph in the same directory. Alice's screen asks for the newest 20 before the pod-tool writes anything, and gets "note 49" down to "note 30", and 50 in all.

#### Scenario: A graph opened again reads as before

- **WHEN** a client registers and writes 50 keys, with relations between their nodes and claims about 5 subjects, and the graph is closed and opened again in the same directory
- **THEN** it returns the same nodes, relations, subjects, finds and counts as before it was closed, and the client writes a new key with no new registration

### Requirement: A write cut short is kept whole or not at all

When the process ends in the middle of a write and the graph is opened again, a key's write or removal SHALL be found whole or not at all, and a bulk load SHALL be found whole or not at all, the subjects it made among them. An entry added to a vector index SHALL likewise be found whole or not at all.

**Example:** the app is killed while its pod-tools' backlog of 5,000 notes loads in bulk. Opened again, the graph holds none of the 5,000, and the pod-tools write them again.

#### Scenario: A bulk load cut short leaves nothing

- **WHEN** the process ends after a bulk load of 40 keys has written some of its tables, and the graph is opened again in the same directory
- **THEN** it holds none of the 40 keys and none of the subjects the load made, and the 40 keys written again read as in a graph they were written to once

#### Scenario: A key's write cut short is kept whole or not at all

- **WHEN** the process ends while a key with 3 nodes and 2 relations is written, and the graph is opened again
- **THEN** the key holds all 3 nodes and 2 relations, or what it held before the write

### Requirement: One directory is held by one open graph

Opening a graph in a directory that another open graph holds SHALL be refused, and the graph that holds it SHALL go on as before.

**Example:** a second process of the app opens the graph in the directory the first holds. It is refused, and the first reads and writes as before.

#### Scenario: A second open of a held directory is refused

- **WHEN** a graph is open in a directory, and another graph is opened in the same directory
- **THEN** the second is refused, and the first reads and writes as before
