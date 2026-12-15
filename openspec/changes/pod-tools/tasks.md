# Tasks: pod-tools

> Created by Claude; not proofread yet.

Every scenario in this change's deltas is a test of `crates/pod-tools`, on a pod of a real runtime where it reads records, and a test must fail with its mechanism removed.

## 1. Specification

- [x] 1.1 ADR-0023: pod-tools every host shares are part of the platform
- [x] 1.2 Deltas: mergeable-documents, notes, info
- [ ] 1.3 ADR-0023, the three specs, the proposal and the design proofread by Max

## 2. The crate implements this design

- [x] 2.1 The crate reaches the record store through `Records`, which the host implements, and depends on `pdn-types` and the graph query engine alone (D1)
- [x] 2.2 A document is of a format by its placer's header; a header by another member, a second header and an operation off the format are counted as malformed (D2)
- [x] 2.3 The note format, version 2, read and written byte for byte; the shared vectors decode, encode back and refuse the malformed ones (D3)
- [x] 2.4 The fold: the shared folds in either order, concurrent styles both holding, the later step on one attribute winning, a run waiting for its parent (D3, D4)
- [x] 2.5 An editor's changes become steps: keys in a row extend one step, a restyle writes only what changed, a batch is due from 1,000 steps or 256 KiB, and one over 1,048,576 bytes is not written
- [x] 2.6 Info's claim record on the claim kind, marked `info/1`; a claim of another format left alone (D5)
- [x] 2.7 A claim checked before it is placed: its type carried, its value fitting the shape, its id not taken (D5)
- [x] 2.8 Info reflects its claims and their subjects, the newest record of a claim id standing and a subject as its newest claim names it; a made claim reads at once (D6)
- [x] 2.9 Subjects found by id or name, forms derived from shapes and read back with blanks dropped
- [x] 2.10 The crate's CLAUDE.md and its line in mee-pdn's CLAUDE.md describe this design

## 3. The crate in mee-pdn

- [x] 3.1 `crates/pod-tools` in mee-pdn, named in the workspace's members, with its tests; nothing else in mee-pdn changes but the member line and the crate's line in `CLAUDE.md`
- [x] 3.2 The crate passes mee-pdn's lints and checks: `just check` clean, and every crate it uses already in the workspace's lock
- [x] 3.3 pdn-agent's Info runs on the crate, its own copy deleted, and its tests pass

## 4. Gates

- [x] 4.1 `openspec validate --all --strict` and `python3 -I scripts/check-docs.py` pass
- [x] 4.2 mee-pdn's CI passes on the pull request
