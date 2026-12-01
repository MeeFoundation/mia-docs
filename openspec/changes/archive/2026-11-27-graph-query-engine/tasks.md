# Tasks: graph-query-engine

> Proofread by Max. Edited since to describe the crate as this change implements it, with no earlier version to migrate from; the edits await proofread.

Every scenario in this change's deltas is a test of `crates/graph-query-engine`, on clients its tests define, and a test must fail with its mechanism removed.

## 1. Specification

- [x] 1.1 ADR-0019: pods read pod data through a graph query engine
- [x] 1.2 Deltas: materialization interface, ontology registry, queries, vector index, storage
- [x] 1.3 Glossary: `architecture/language/pod-tool.md`
- [x] 1.4 ADR-0019, the four specs and the glossary proofread by Max
- [x] 1.5 The storage spec, and the edits for it in the materialization interface and the vector index, proofread by Max

## 2. The crate implements this design

- [ ] 2.1 The engine reads no record and calls no client: no record source, no catch-up before reads, no callback into a client (D1)
- [ ] 2.2 Clients register with a graph, with kind and ontology; a write from a kind not registered is refused; no process-wide registry (D7)
- [ ] 2.3 The write interface: write a key, remove a key, write many keys at once, each with the report of what was left out (D1, D4, D11)
- [ ] 2.4 A node id another key of the zone holds is left out and reported, and the key that holds it keeps it (D11)
- [ ] 2.5 Partitions are names the library client gives; no node is for some members alone, and no filter is per identity (D13)
- [ ] 2.6 Handles made for partitions read every client's zone in them; finds, counts and pages narrow by client; a reader is told every registered client's ontology (D5)
- [ ] 2.7 The author stored as given (D12)
- [ ] 2.8 A vector index kept under a name in the graph's directory, opened by it after a restart and deleted by its owner, leaving no files (D9)
- [ ] 2.9 The graph opened in a directory its library client names and kept there across restarts, registrations included; nothing written outside it, a bulk load's staging included; a second open of a held directory refused (D3, storage)
- [ ] 2.10 A key's write, a removal, a bulk load and an index entry cut short by the process's end found whole or not at all when the graph is opened again, tested by ending a child process in the middle of each (storage)
- [ ] 2.11 A key written with an optional revision; a client reads its own zone's keys and revisions (materialization interface)
- [ ] 2.12 Every scenario of the deltas written as a test: a bulk load that fails after writing, tested by failing the load at a named table; a bulk load that cannot stage its files, as on a full disk; a partition outside a handle contributing nothing, for every read path
- [ ] 2.13 The crate's CLAUDE.md and its line in mee-pdn's CLAUDE.md describe this design

## 3. The crate in mee-pdn

- [x] 3.1 `crates/graph-query-engine` in mee-pdn, named in the workspace's members, with its tests; nothing else in mee-pdn changes but the member line (`Cargo.toml`), the release of MeeFoundation/ladybug the lbug crate links (`.cargo/config.toml`) and the crate's line in `CLAUDE.md`; CI does not change
- [x] 3.2 The crate passes mee-pdn's toolchain, lints and dependency policy (`rust-toolchain.toml`, `clippy.toml`, `deny.toml`): clippy with the workspace's lints, `cargo fmt --check` and `cargo doc` clean on the pinned toolchain; every crate it adds comes from crates.io under a license `deny.toml` allows, and CI's `cargo deny check` checks advisories
- [x] 3.3 The crate pins LadybugDB, `lbug = "=0.22.1"`, chosen for its vector index on Android, and no type of LadybugDB's is in its interface (D8)
- [x] 3.4 A binary built against the crate for Android links the vector extension and searches an index (design, Risks): pdn-agent's Android app, built against an earlier revision of the crate in mee-pdn, indexed 584 texts and answered from vector search on a phone (RMX3710)
- [x] 3.5 The release `v0.22.1-mee.1` of MeeFoundation/ladybug is published, public and immutable, its Android archive checked on a phone before publishing; mee-pdn's CI builds and tests the crate against it

## 4. Gates

- [ ] 4.1 `openspec validate --all` and `python3 -I scripts/check-docs.py` pass
- [ ] 4.2 Every scenario of the deltas is a passing test of the crate, run in mee-pdn with no application: `cargo test -p graph-query-engine`
- [ ] 4.3 mee-pdn's CI passes on the changed crate
