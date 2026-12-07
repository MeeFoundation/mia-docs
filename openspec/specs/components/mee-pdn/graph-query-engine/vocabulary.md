# Graph query engine: vocabulary

> Proofread by Max.

The terms the graph query engine's specs use, each with one meaning. They are the engine's, not the platform's: a pod-tool is a client of the engine, and a pod is what the app makes a partition of, but the engine knows neither ([ADR-0019](../../../architecture/adr/0019-pods-read-through-a-graph-query-engine.md)). The `crate` and `library` are used interchangeably here as `/mee-pdn/crates/graph-query-engine`. 

The examples follow one case throughout: on Alice's phone, the app opens a graph for her. Her notes pod-tool and her chat pod-tool write into it, and her pods "Ginger" and "Travel" are partitions of it.

## Who uses the engine

| term | meaning | in the example |
|---|---|---|
| library client | The code that opens a graph in a directory it names, and closes it. On Android, the app, through the SDK's uniFFI binding. | the app on Alice's phone, which opens her graph in a directory under `getFilesDir()` |
| client | Code that registers with a graph and writes data into it. A graph has many clients; the library client may be one of them. | the notes pod-tool, the chat pod-tool |
| kind | A client's name, unique within a graph. It names the client's zone in every partition. A kind tells clients apart and proves nothing: the engine runs inside its library client's process and authenticates no caller, so any code that names a kind writes and reads as that client. | `notes`, `chat` |
| registration | A client's kind with its ontology: the types it writes, each marked embeddable or not, and the relations it writes, each with its name, the type it leads from and the type it leads to. Kept with the graph. | `notes` writes `app:Note:v1` and no relation |
| reader | Code that reads the graph through a handle. A client is a reader too when it reads. | Alice's notes screen, a question across her pods |
| owner | The code that makes a vector index and puts entries in it. | the app's search by meaning over Alice's notes |

Schematically:
EllepodApp{`client`}->EllepodCode{`library client`}->Tool{`kind`:"notes"}-writes_into->`Zone{anything produced by}`

## Where data is

| term | meaning | in the example |
|---|---|---|
| graph | One database, kept in the library client's directory, holding the registry, the clients' registrations and every partition. In the app, one graph for each identity on a device. | Alice's graph on her phone |
| registry | The types and fields the graph is typed by. It is provided by the `client`s | mia-ontologies, with the application ontology on top. The library client provides it when it opens the graph, and it is loaded when the graph is made. `app:Note:v1` and its field `content` |
| partition | A named part of the graph, kept apart from every other. The application chooses what a partition stands for; the engine gives it no other meaning. | the partition `ginger`, for the pod "Ginger" |
| zone | Everything one client wrote in one partition: every node and relation there stamped with that client's kind. A zone records who wrote what; it keeps nothing from a reader of its partition. | the notes of `Tool {notes}` in `ginger` |
| key | The client's name for one unit of its writes within a zone. Writing a key replaces everything the key held; removing it takes everything out. A key may hold several nodes. | the key `n1`, holding the note `n1`; the key `thread`, holding three messages |
| revision | A string the client writes with a key and reads back with it. The engine stores it and gives it no meaning. | the version of the record the note was made from |
| vector index | A store of texts and the vectors their owner made, kept by name in the graph's directory, apart from the graph. | the index `notes` |
| entry | One text in a vector index, with its id, partition, labels and vector. | the text of the note `n1` |

## What data is

| term | meaning | in the example |
|---|---|---|
| node | One value of a registry type, written by a client under a key, with a name the client gives it, unique within the key. The engine gives it an id: random, kept while its key holds the node, new when the graph is made again, and another in every graph. It may carry a label, what its readers call it. A reader holds on to a node by its kind, key and name, or finds it by a query, never by an id kept from an earlier read. | the note `n1` under the key `n1`, "vet on Friday" |
| relation | A named link from a node to a node of the same partition, in the same zone or another. | the message `m2` `follows` `m1` |
| subject | Who or what claims are about, in one partition: a node like any other, written and removed by its client, usually of a subject type, which has no fields, with its name as its label. If a subject is a user then it uses PdnId as an identifier (see ADR0002, ADR0003) [TODO: validate and prove] | Ginger the cat: the node `ginger` the notes pod-tool wrote, labelled "Ginger", in `ginger` |
| claim | A node about a subject, which it names by the subject's zone, key and name. While no node is there, the claim is about nothing. | the note `n1`, about Ginger |
| author | The member a client attributes a node to, stored as given. | Bob, for his note |

## How data is read and written

| term | meaning | in the example |
|---|---|---|
| handle | What a reader reads through: fixed when it is made to a set of partitions, and reading every client's zone in them. | the handle on `ginger` the app gives the pod "Ginger" |
| write | A client's write of one key, or of many at once, replacing what each key held. | `notes` writing `n1` with its new text |
| bulk load | Many keys written at once into zones that hold nothing yet, loaded together. | the notes of 500 pods after the app is installed |
| left out | What a write did not store because it does not fit: a type the client did not register, a value that does not fit its type, a name its write holds twice, a relation not registered. Reported to the writer. | a medication record whose `medication` is not a list |
