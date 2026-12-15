# Kerita crate

## Purpose

A subset of [KERI](https://trustoverip.github.io/kswg-keri-specification/) as a crate of the workspace, `kerita`: what it depends on and what it never does, the license it carries, and what it took from whom. [ADR-0017](../../../../architecture/adr/0017-keri-identity-layer.md) uses part of the subset. The subset may hold more of KERI than ADR-0017 uses where compatibility with keripy asks for it, as it holds interaction events, delegation and weighted thresholds of several clauses: a KEL keripy writes with them reaches the same key state here, and keripy's tests of them carry over. The CESR primitives it reads are those of [kerita-cesr](../../kerita-cesr/crate/spec.md), a crate of their own; what ADR-0017 adds on top of KERI is `pdn-keri`'s and the other crates' that consume kerita. The crate is usable on its own, outside the platform, as an implementation of a subset of KERI: what the subset holds behaves as keripy does, what it does not hold is answered as unsupported, and widening the subset is weighed by its cost rather than taken by default. What the crate reads, writes and decides is in the [encoding](../encoding/spec.md) and [key-state](../key-state/spec.md) specs; how it is held to the reference implementation is in the [conformance](../conformance/spec.md) spec.

## Coverage of the KERI specification

How deep kerita reaches into the [KERI specification](https://trustoverip.github.io/kswg-keri-specification/), at commit `fbdd4a6` of trustoverip/kswg-keri-specification, section by section. The informative sections are not tracked: 1 to 8, 10.1, 10.8, 11.1, 11.4.1, 11.4.2, 11.5 and 12; 11.7 and 11.8 are rated as wholes. What CESR itself defines is rated in [kerita-cesr](../../kerita-cesr/crate/spec.md)'s spec.

✅ implemented as the section defines it; ◐ part of it, the part the note names; ❌ absent, answered as unsupported where the crate meets it; n/a nothing to implement.

| section | kerita | note |
|---|---|---|
| 9.1.1 KERI field labels for data structures | ✅ | as native fields in a fixed order |
| 9.1.2 Compact KERI field labels | n/a | the rationale for short labels |
| 9.1.3 Special label ordering requirements | ◐ | no 1.x version string; `EO` alone among the traits |
| 9.2.1 Seal Count Codes | ◐ | `-Q`, `-S`, `-T` and their big forms |
| 9.2.2 Digest seal | ✅ |  |
| 9.2.3 Merkle Tree root digest seal | ❌ | `-R` refused as unsupported |
| 9.2.4 Source Event seal | ◐ | attached, naming a delegator's approving event; refused in an anchor list |
| 9.2.5 Key Event seal | ✅ |  |
| 9.2.6 Latest establishment event seal | ❌ | `-U` refused as unsupported |
| 9.2.7 Registrar Backer seal | ❌ | `-V` refused as unsupported |
| 9.2.8 Typed seal | ❌ | `-W` refused as unsupported |
| 9.3.1 Inception Event Message Body | ◐ | native CESR body only |
| 9.3.2 Delegated Inception Event Message Body | ◐ | as 9.3.1 |
| 9.3.3 Interaction Event Message Body | ◐ | as 9.3.1 |
| 9.3.4 Rotation Event Message Body | ◐ | as 9.3.1 |
| 9.3.5 Delegated Inception Event Message Body | ◐ | as 9.3.1; the section repeats 9.3.2 |
| 9.3.6 Delegated Rotation Event Message Body | ◐ | as 9.3.1 |
| 9.4.1 Receipt Message Body | ◐ | native CESR only; read and written back, never built |
| 9.5.1 Routed Services | n/a | descriptive |
| 9.5.2 Routing Security | n/a | rationale |
| 9.5.3 Reserved field labels in routed messages | ❌ | routed messages are outside the subset |
| 9.5.4 Query Message Body | ❌ | as 9.5.3 |
| 9.5.5 Reply Message Body | ❌ | as 9.5.3 |
| 9.5.6 Prod Message Body | ❌ | as 9.5.3 |
| 9.5.7 Bare Message Body | ❌ | as 9.5.3 |
| 9.5.8 Exchange Transaction Inception Message Body | ❌ | as 9.5.3 |
| 9.5.9 Exchange Message Body | ❌ | as 9.5.3 |
| 9.6.1 Indexed Signatures | ◐ | on key events only; a transferable witness's signature is accepted, as keripy accepts it |
| 9.6.2 Non-indexed signatures | ◐ | receipt couples, counted from listed witnesses alone |
| 9.6.3 Endorsements | ❌ | a couple from outside the witness list counts for nothing |
| 9.6.4 Sealing | ✅ | digest and key event seals |
| 9.6.5 Receipt Signatures | ◐ | `rct` read; its signatures count once the caller moves them onto the event |
| 9.6.6 Receipt Seals | ❌ | a seal attached to `rct` is ignored |
| 10.2 Pre-rotation | ✅ |  |
| 10.3 Inception event pre-rotation | ✅ |  |
| 10.4 Rotation using pre-rotation | ✅ |  |
| 10.5 Fractionally weighted threshold | ◐ | more keys than weights accepted, as keripy accepts them; nested weight maps refused |
| 10.6 General Pre-rotation | ✅ | partial and augmented rotation |
| 10.6.1 Reserve Rotation | ✅ |  |
| 10.6.2 Custodial Rotation | ✅ |  |
| 10.6.3 Surprise Quantum Attack Recovery (SQAR) | ◐ | zero weights work; no post-quantum key type |
| 10.7 Cooperative Delegation | ✅ | the delegator's events come from the caller |
| 11.2.1 Verifier | ✅ |  |
| 11.2.2 Validator | ✅ |  |
| 11.2.3 Duplicity | ◐ | a rival at a taken position flagged before its signatures are checked; no proof of duplicity |
| 11.2.4 Event Types and Classes | ✅ |  |
| 11.2.5 Validator Roles and Event Locality | ◐ | controller, witness and remote validator; locality is the caller's |
| 11.2.6 Validation Rules | ◐ | no rule for a delegator; seals on receipts are not applied |
| 11.3.1 First Seen Policy | ✅ | the first-seen ordinal is left to the caller's store |
| 11.3.2 Reconciliation | ❌ | nothing is superseded, so there is no fork to reconcile |
| 11.3.3 Superseding Recovery | ❌ | a rival replaces nothing |
| 11.3.4 Superseding Rules for Recovery at a given location, SN (sequence number). | ❌ |  |
| 11.4.3 Witness Designation | ✅ |  |
| 11.4.4 Witnessing Policy | ◐ | the witness role accepts an event to receipt; the receipt itself is the caller's |
| 11.4.5 Immunity and Availability | ❌ | the witness threshold is the caller's to set |
| 11.4.6 Security Properties | ◐ | witness threshold enforced, rival flagged; no watchers, jurors or judges |
| 11.6.1 CESR Field Encodings | ◐ | the version field and flat weights; no date-time or route |
| 11.6.2 Key Event Messages | ◐ | digest and key event seals, flat weights |
| 11.6.3 Receipt Messages | ◐ | read and written back, never built |
| 11.6.4 KERI Routed Messages | ❌ | routed messages are outside the subset |
| 11.6.5 Query Message | ❌ | as 11.6.4 |
| 11.6.6 Reply Message | ❌ | as 11.6.4 |
| 11.6.7 Prod Message | ❌ | as 11.6.4 |
| 11.6.8 Bare Message | ❌ | as 11.6.4 |
| 11.6.9 Exchange Transaction Inception Message | ❌ | as 11.6.4 |
| 11.6.10 Exchange Message | ❌ | as 11.6.4 |
| 11.7 Out-Of-Band-Introduction (OOBI) | ❌ |  |
| 11.8 BADA (Best-Available-Data-Acceptance) Policy | ❌ |  |

## Beyond the specification

What kerita does that no section of the KERI specification defines:

- a KERI 1.0 event is refused as unsupported;
- an event is built from its fields, and the bytes to sign are handed to the signer;
- no I/O, no clock, no randomness and no secret key;
- escrow is a verdict naming what the event waits for, and the event is the caller's to keep;
- a parse is bounded by the caller's limits before it reads;
- refusals are kept apart: malformed, unsupported, invalid, over the limit;
- a read event is written back to its bytes, or refused;
- a prefix's rules are checked as the event is read;
- conformance with keripy is checked in both directions, on a committed corpus;
- every parser entry point is fuzzed, and a crash is kept as a corpus case;
- an annotator renders an event field by field and names the first field that differs from keripy's.

## Requirements

### Requirement: The crate is a leaf of the workspace
The crate SHALL be a member of the workspace at `crates/kerita`, named `kerita`, and SHALL depend on no other crate of the workspace than `kerita-cesr`. Its product build SHALL depend on no async runtime, no network crate and no storage crate. It SHALL build for every target the workspace builds for, the mobile targets included. Its fuzz targets, a crate of the workspace that drives kerita-cesr's entry point beside its own, SHALL build from the workspace's lock, so that the dependency audit of `deny.toml` covers them.

**Example:** what the product build's dependency tree may and may not hold.

| dependency | in the product build |
|---|---|
| `kerita-cesr`, `blake3`, and through kerita-cesr `p256` 0.14 and `ed25519-dalek` 3 | yes |
| `pdn-types`, `data-layer`, `pdn-node`, `pdn-keri` | no |
| `tokio`, `iroh`, `redb` | no |

#### Scenario: The dependency tree names no workspace crate
- **WHEN** the dependency tree of `kerita`'s product build is listed
- **THEN** it holds no other crate of the workspace than `kerita-cesr`, no async runtime, no network crate and no storage crate

#### Scenario: The fuzz targets' dependencies pass the dependency audit
- **WHEN** `just audit` runs, or the pipeline's dependency audit
- **THEN** it checks the fuzz targets' dependencies against `deny.toml` as part of the workspace's tree

#### Scenario: The crate builds for the mobile targets
- **WHEN** `just build-mobile` builds for `aarch64-linux-android`, `aarch64-apple-ios` or `aarch64-apple-ios-sim`, with that target's C compiler, as the pipeline's Android job does for Android
- **THEN** `kerita`, and `kerita-cesr` under it, build for that target beside the mobile facade

### Requirement: The crate holds no secret key
No public item of the crate's product build SHALL take, hold or return a secret key. To have an event signed, the crate SHALL hand the caller the exact bytes to sign and SHALL take the signature back. A key that signs in tests SHALL be reachable only from the crate's tests.

**Example:** a laptop signs a rotation of an identity's [KEL](../../../../architecture/language/kel.md); its key lives in the laptop's TPM.

```
1. the laptop's node asks the crate for the rotation's bytes to sign
2. the TPM signs those bytes with the laptop's P-256 key; the crate never sees the key
3. the node hands the signature to the crate, which verifies it against the
   laptop's current key and attaches it at the laptop's index
```

#### Scenario: No public item takes a secret key
- **WHEN** the public items of the crate's product build are listed
- **THEN** none of them takes, holds or returns a secret key

#### Scenario: A signature made outside the crate is attached
- **WHEN** the caller hands back a signature made over the bytes the crate gave it, by the key the event's key state expects at that index
- **THEN** the crate attaches it, and a signature over other bytes is refused

### Requirement: The crate does no I/O, reads no clock and draws no randomness
The crate's product build SHALL read no file, open no connection, read no clock and draw no randomness. Its results SHALL be determined by its inputs alone: the same bytes and the same [key state](../../../../architecture/language/key-state.md) SHALL yield the same result on every device and in every run.

**Example:** Bob's phone and Carol's laptop each fold Alice's KEL of 9 events. Both reach the same current keys, the same next-key digests and the same [witness](../../../../architecture/language/witness.md) list, whatever their clocks read and whichever ran first.

#### Scenario: The product build pulls in no source of randomness
- **WHEN** the dependency tree of the crate's product build is listed
- **THEN** it holds no crate whose job is to draw randomness or read the system clock

#### Scenario: Two folds of one KEL agree
- **WHEN** the same KEL is folded twice, in 2 separate processes
- **THEN** both folds reach the same key state

### Requirement: The crate carries its license and its provenance
The crate SHALL be licensed Apache-2.0 and SHALL carry a `LICENSE` file. Its `NOTICE` SHALL name keripy, under Apache-2.0, as the source of the test cases copied from it, and `cesr-rs` from devrandom-labs, under MIT OR Apache-2.0, as the source of the corpora its oracle admits vectors from into kerita-cesr's corpus. The fork of `cesr-rs` and its upstream commit are kerita-cesr's provenance. Its `README.md` SHALL say what the crate reads and decides and where its name comes from.

**Example:** what the crate's provenance files hold after the fork is taken.

| file | holds |
|---|---|
| `NOTICE` | keripy, WebOfTrust, Apache-2.0: test cases; `cesr-rs`, Joel DSouza, MIT OR Apache-2.0: the corpora under `oracle/cesr-rs/` |
| `README.md` | the events, algorithms and answers of the subset; the name: *-ita* is the Spanish diminutive suffix, so Kerita is "little KERI" |

#### Scenario: The notice names both sources
- **WHEN** the crate's `NOTICE` is read
- **THEN** it names keripy and `cesr-rs`, each with its license and what the crate took from it

#### Scenario: The README names where the name comes from
- **WHEN** the crate's `README.md` is read
- **THEN** it says in one line that *-ita* is the Spanish diminutive suffix and Kerita is "little KERI"

### Requirement: The crate's guidance carries the clean-room rule
The crate's `CLAUDE.md` SHALL state the rule every agent and model working in the crate follows: never open, fetch, search or quote the source, tests or docs of keriox — THCLab's keri-core, keri-controller, keri-sdk, cesrox and teliox — or of any project whose license is not on the allow list of `deny.toml`, and read a project's license from its metadata before opening any of its files. It SHALL name keripy, under Apache-2.0, as the reference whose test cases are copied verbatim with their source file and keripy commit recorded.

**Example:** an agent looking for how another implementation encodes a dual-indexed P-256 signature reads `cesr-rs` (MIT OR Apache-2.0) and keripy (Apache-2.0), and never opens `cesrox` (EUPL-1.2).

#### Scenario: The rule is in the crate's guidance
- **WHEN** `crates/kerita/CLAUDE.md` is read
- **THEN** it names keriox and its crates as never to be opened, ties every other project to the allow list of `deny.toml`, and names keripy as the reference to copy test cases from
