# Kerita CESR crate

## Purpose

The [CESR](https://trustoverip.github.io/kswg-cesr-specification/) 2.00 primitives [kerita](../../kerita/crate/spec.md) reads, as a crate of their own, `kerita-cesr`: what it depends on and what it never does, the license it carries, and what it took from whom. Like kerita, it is usable on its own, outside the platform, within its subset. What it reads and writes is in the [primitives](../primitives/spec.md) spec; it is held to keripy by the corpus the [kerita conformance](../../kerita/conformance/spec.md) spec describes.

## Coverage of the CESR specification

How deep kerita-cesr reaches into the [CESR specification](https://trustoverip.github.io/kswg-cesr-specification/), at commit `bad6edd` of trustoverip/kswg-cesr-specification, section by section. kerita reads its primitives through kerita-cesr and implements the groups a native message is made of; where a section is kerita's, the note says so. The informative sections are not tracked: 1 to 7, 8.1, 8.2, 9.1.1, 9.2.4, 10.6, 10.8, 11.1, 11.2, 11.4.4, 11.6.2, 11.8.4, 11.9 and 12.

✅ implemented as the section defines it; ◐ part of it, the part the note names; ❌ absent, answered as unsupported where the crate meets it; n/a nothing to implement.

| section | kerita-cesr | note |
|---|---|---|
| 8.3.1 Conversions | ◐ | text domain only |
| 8.3.2 Stable Framing Codes in the text domain | ✅ |  |
| 8.3.3 Code characters and lead bytes | ✅ |  |
| 8.3.4 Multiple code table approach | ✅ |  |
| 9.1 Text Code Size | ✅ |  |
| 9.2 Pre-padding before conversion | ✅ |  |
| 9.3 Count or Group Framing Codes | ✅ | the count code alone; kerita reads the groups |
| 9.4 Interleaved non-CESR serializations | ❌ |  |
| 9.5.1 Performant resynchronization with unique start bits | ❌ | kerita tells a text count code from JSON and binary starts |
| 9.5.2 Stream parsing rules | ❌ | kerita reads native text messages |
| 9.6 Compact fixed-size codes | ✅ |  |
| 9.7 Code table selectors | ✅ |  |
| 10.1.1 Small fixed-length raw-size tables | ✅ |  |
| 10.1.2 Large fixed-length raw-size tables | ◐ | selector `1` only; the spec assigns no `2` or `3` code |
| 10.2.1 Small variable-length raw-size tables | ✅ |  |
| 10.2.2 Large Variable-length Raw-size Tables | ✅ |  |
| 10.3 Count Code tables | ✅ |  |
| 10.4 Protocol genus/version table | ◐ | read only; kerita reads it before a message, 2.00 only |
| 10.5 OpCode tables | n/a | no op code is defined; `_` stays reserved |
| 10.7.1 Indexed codes | ◐ | one-letter and `2` selectors, not `0` or `3` |
| 11.3.1 Universal Code table genus/version codes | ◐ | read, never written |
| 11.3.2 Universal Code table genus/version codes that allow genus/version override | ◐ | `-B` and `-C` as count codes; no override |
| 11.3.3 Universal Code table genus/version codes that do not allow genus/version override | ◐ | `-F` and `-J` |
| 11.4.1 KERI/ACDC protocol genus version table | ◐ | reads 1.00 and 2.00, writes neither |
| **11.4.2 Master code table for genus/version `-_AAACAA`** |  | by code family below |
| 11.4.2 · Ed25519 and P-256 keys `D`, `B`, `1AAJ`, `1AAI` | ✅ |  |
| 11.4.2 · secp256k1 and Ed448 keys `1AAB`, `1AAA`, `1AAD`, `1AAC` | ❌ |  |
| 11.4.2 · X25519 and X448 encryption keys `C`, `L` | ❌ |  |
| 11.4.2 · Seeds, private keys and the blinding factor `A`, `J`, `K`, `O`, `Q`, `a` | ❌ | answered as unsupported |
| 11.4.2 · Ed25519 and P-256 plain signatures `0B`, `0I` | ✅ |  |
| 11.4.2 · secp256k1 and Ed448 plain signatures `0C`, `1AAE` | ❌ |  |
| 11.4.2 · Ed25519 and P-256 signatures verified | ✅ | a P-256 signature verifies with either S value |
| 11.4.2 · secp256k1 signatures verified | ❌ |  |
| 11.4.2 · Ed448 signatures verified | ❌ |  |
| 11.4.2 · Blake3-256 digest `E`, read and computed | ◐ | read and written; no public item computes it, kerita does |
| 11.4.2 · The 8 other digests `F` to `I`, `0D` to `0G`, read and computed | ❌ |  |
| 11.4.2 · Numbers `M`, `0H`, `R`, `N`, `S`, `T`, `0A`, `U`; tags `X`, `Y`, `Z`, `0J` to `0O`, `1AAF`, `1AAN`; Base64 strings `4A` to `9AAA` | ✅ |  |
| 11.4.2 · Byte strings, labels, date-times, decimals, booleans, null, escape, empty | ❌ |  |
| 11.4.2 · Ciphers `P`, `1AAH`, X25519 sealed box and HPKE `4C` to `9AAF` | ❌ |  |
| 11.4.2 · Gram heads `0P` to `0S` | ❌ |  |
| 11.4.2 · Fixed-field body `-F` with lists `-J` | ✅ | the count codes; kerita reads the bodies |
| 11.4.2 · Field-map body `-G` and map `-I` | ❌ |  |
| 11.4.2 · Attachments group `-C` with `-K`, `-L`, `-M`, `-S` | ✅ | the count codes; kerita reads the groups |
| 11.4.2 · Seal groups `-Q`, `-T` | ✅ | the count codes; kerita reads the seals |
| 11.4.2 · Body-with-attachments group `-B` | ✅ | the count code alone, unused by kerita |
| 11.4.2 · The other 2.00 count codes `-A`, `-D`, `-E`, `-H`, `-N`, `-O`, `-P`, `-R`, `-U` to `-Z`, `-a` to `-c` | ❌ |  |
| 11.4.2 · CESR 1.0 count codes | ❌ | the spec leaves this table to the reference implementation |
| **11.4.3 Indexed code table for genus/version `--AAACAA`** |  | by algorithm below |
| 11.4.3 · Ed25519 indexed `A`, `B`, `2A`, `2B` | ✅ |  |
| 11.4.3 · secp256k1 indexed `C`, `D`, `2C`, `2D` | ❌ |  |
| 11.4.3 · Ed448 indexed `0A`, `0B`, `3A`, `3B` | ❌ |  |
| 11.5 Version 2.XX string field format | ❌ |  |
| 11.5 Legacy Version 1.XX string field format | ❌ |  |
| 11.6.1 Generation and Verification Protocols | ❌ | kerita computes and checks an event's SAID, Blake3-256 only |
| 11.7.1 Streamable SADs | ❌ |  |
| 11.7.2 Nested Partial Signatures | ❌ |  |
| 11.7.3 Transposable Signature Attachments | ❌ |  |
| 11.8.1 Description and Usage | ❌ |  |
| 11.8.2 CESR Encoding for SAD Path Language | ❌ |  |
| 11.8.3 SAD Path Examples | ❌ |  |

## Beyond the specification

What kerita-cesr does that no section of the CESR specification defines:

- a code outside the subset is answered as unsupported, apart from malformed;
- the P-256 indexed signatures `E`, `F`, `2E` and `2F`, which section 11.4.3 lacks, are read and written as keripy reads and writes them;
- non-zero pad bits and lead bytes are refused;
- a primitive carrying Base64 padding `=` is refused;
- a P-256 signature verifies with either S value;
- no secret key: no key generation and no signing;
- a vector of `cesr-rs` is admitted only when keripy at the oracle's pin reproduces it;
- the primitive entry point is fuzzed, by kerita's `primitive` target.

## Requirements

### Requirement: The crate is a leaf of the workspace
The crate SHALL be a member of the workspace at `crates/kerita-cesr`, named `kerita-cesr`, and SHALL depend on no other crate of the workspace. Its product build SHALL depend on no async runtime, no network crate and no storage crate, and on no crate whose job is to draw randomness or read the system clock. It SHALL build for every target the workspace builds for, the mobile targets included.

**Example:** what the product build's dependency tree may and may not hold.

| dependency | in the product build |
|---|---|
| `p256` 0.14, `ed25519-dalek` 3, `blake3` | yes |
| `kerita`, `pdn-types` | no |
| `tokio`, `getrandom`, `chrono` | no |

#### Scenario: The dependency tree names no workspace crate
- **WHEN** the dependency tree of `kerita-cesr`'s product build is listed, as part of kerita's
- **THEN** it holds no other crate of the workspace, no async runtime, no network or storage crate and no source of randomness or of the clock

### Requirement: The crate holds no secret key
No public item of the crate's product build SHALL take, hold or return a secret key: the crate verifies signatures and makes none. A key that signs in tests SHALL be reachable only from the crate's tests.

**Example:** upstream `cesr-rs` generates key pairs, signs and stretches seeds; the fork drops all of it, and the seed codes that stay in its code tables are outside the subset, so `Primitive::read` answers a seed such as an Ed25519 seed under code `A` as unsupported.

#### Scenario: No public item takes a secret key
- **WHEN** the public items of the crate's product build are listed
- **THEN** none of them takes, holds or returns a secret key

### Requirement: The crate carries its license and its provenance
The crate SHALL be licensed Apache-2.0 and SHALL carry a `LICENSE` file. Its `NOTICE` SHALL name `cesr-rs` from devrandom-labs, under MIT OR Apache-2.0, as the source of the CESR primitives forked from it and of the vectors taken from its corpora, and keripy, under Apache-2.0, as the source of the test cases copied from it. `UPSTREAM.md` SHALL name the commit of `cesr-rs` the fork was taken from and SHALL list every divergence of the fork from that commit.

**Example:** what the crate's provenance files hold.

| file | holds |
|---|---|
| `NOTICE` | `cesr-rs`, Joel DSouza, MIT OR Apache-2.0: CESR primitives and corpus vectors; keripy, WebOfTrust, Apache-2.0: test cases |
| `UPSTREAM.md` | the `cesr-rs` commit taken, `3a02703ab892325b149bf4a477c5209191f12386`; the move to `p256` 0.14 and `ed25519-dalek` 3; the refusal of non-zero pad bits |

#### Scenario: The notice names both sources
- **WHEN** the crate's `NOTICE` is read
- **THEN** it names `cesr-rs` and keripy, each with its license and what the crate took from it

#### Scenario: The fork names its upstream commit
- **WHEN** `UPSTREAM.md` is read
- **THEN** it names one commit of `cesr-rs` and lists the fork's divergences from it

### Requirement: The crate's guidance carries the clean-room rule
The crate's `CLAUDE.md` SHALL state the rule every agent and model working in the crate follows: never open, fetch, search or quote the source, tests or docs of keriox — THCLab's keri-core, keri-controller, keri-sdk, cesrox and teliox — or of any project whose license is not on the allow list of `deny.toml`, and read a project's license from its metadata before opening any of its files. It SHALL name keripy, under Apache-2.0, as the reference whose test cases are copied verbatim with their source file and keripy commit recorded.

**Example:** an agent looking for how another implementation encodes a P-256 key under code `1AAJ` reads `cesr-rs` (MIT OR Apache-2.0) and keripy (Apache-2.0), and never opens `cesrox` (EUPL-1.2).

#### Scenario: The rule is in the crate's guidance
- **WHEN** `crates/kerita-cesr/CLAUDE.md` is read
- **THEN** it names keriox and its crates as never to be opened, ties every other project to the allow list of `deny.toml`, and names keripy as the reference to copy test cases from
