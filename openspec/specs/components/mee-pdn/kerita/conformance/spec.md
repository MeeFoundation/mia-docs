# Kerita conformance

## Purpose

How kerita and [kerita-cesr](../../kerita-cesr/crate/spec.md) are held to keripy, the reference implementation: one pinned oracle in a container, kerita's, writing a committed corpus for each crate whose every vector says where it came from, the check in both directions, the nightly run, and fuzzing. What the crates do is specified in the [encoding](../encoding/spec.md), [key-state](../key-state/spec.md) and [primitives](../../kerita-cesr/primitives/spec.md) specs; this spec says how a disagreement with keripy is found.

## Requirements

### Requirement: The oracle is keripy at one pinned commit, run in a container
The oracle SHALL be keripy at one commit of its main line, named in one file of the crate, and SHALL run only inside a container image built from that commit, on a base image named by its digest, with the Python packages keripy's install resolves to frozen in one file beside the pin, so that the oracle moves only with the pin. What the oracle produces SHALL be committed as the crate's corpus, so that an ordinary `just test` runs the corpus without Python, a network or a container. A keripy test the oracle harvests that fails SHALL be named in the corpus, since what it built is missing from it, and the corpus check SHALL fail while one is named. The oracle SHALL record every event a keripy validator is given, through keripy's `Kevery` or through a `Kever` a test drives itself, and a keripy test file the corpus takes KELs from that yields none SHALL fail the regeneration.

**Example:** where the oracle's pieces live and who reads them.

| file | holds | read by |
|---|---|---|
| `crates/kerita/oracle/KERIPY_PIN` | one commit, such as `94f5423a32e907f3837e49d35758fe7acb0cb1d1` | the image build |
| `crates/kerita/oracle/constraints.txt` | the Python packages keripy's install resolves to at that commit, such as `pytest==9.1.1` | the image build |
| `crates/kerita/oracle/` | the image's definition and the generators that import keripy | the image |
| `crates/kerita/tests/corpus/` | the vectors of events, messages, KELs and streams, kerita's KELs and the fuzz inputs | `just test` |
| `crates/kerita-cesr/tests/corpus/` | the vectors of primitives, indexed signatures and count codes, keripy's and those of `cesr-rs` | `just test` |

#### Scenario: The corpus runs without Python
- **WHEN** `just test -p kerita -p kerita-cesr` runs on a machine without Python and without a container daemon
- **THEN** every corpus test runs, and none is skipped

#### Scenario: The image takes only a commit
- **WHEN** the oracle's image is built with a pin that is not a full commit hash
- **THEN** the build fails before keripy is fetched

#### Scenario: A keripy test that fails is named
- **WHEN** a keripy test the oracle harvests fails at the pin
- **THEN** the regenerated corpus names it, and the corpus check fails

#### Scenario: A KEL source that yields no KEL fails the regeneration
- **WHEN** a keripy test file the corpus takes KELs from yields no KEL, as `test_partial_rotation_v2.py` does when the recorder does not see the `Kever` its test drives
- **THEN** the regeneration fails, naming the file

### Requirement: Every corpus vector names its source and its expected outcome
Every vector of the corpus SHALL name where it came from — a keripy test copied verbatim, a keripy test whose scenario the oracle replayed in KERI 2.00, a generator of the oracle, or a corpus of `cesr-rs` — with the keripy commit, and the file and test or generator it came from. It SHALL hold keripy's outcome and the crate's expected one: the same outcome, or unsupported for a vector outside the subset the crate reads. An event a keripy test builds with keripy's checks turned off, as a test builds one for the key state to refuse, SHALL hold the outcome those checks give, which is how keripy's parser reads it.

**Example:** 2 vectors of the corpus.

| source | input begins with | keripy's outcome | the crate's expected outcome |
|---|---|---|---|
| keripy `94f5423a…`, `tests/core/test_serdering.py`, `test_keri_native_dumps_loads`, copied | `-FAu0OKERICAACAAXicp…` | read, SAID `ENcf5ii15MsVCx7wxKi4muIodYJULhkOaEbvbz4cF3d4`, 188 bytes | the same |
| keripy `94f5423a…`, `tests/core/test_weighted_threshold.py`, `test_weighted`, replayed in KERI 2.00 | an inception under `[["1/2","1/2","1/2"],["1","1"]]` | accepted | the same |

#### Scenario: A vector without a source fails the corpus check
- **WHEN** a vector of the corpus names no source or no keripy commit
- **THEN** the corpus check fails, naming the vector

#### Scenario: A vector outside the subset expects unsupported
- **WHEN** a keripy test carries an event the crate does not read, such as one signed with a secp256k1 key
- **THEN** its vector holds keripy's outcome and the crate's expected outcome unsupported, and the crate answers unsupported

#### Scenario: An event built with keripy's checks off holds what its checks answer
- **WHEN** a keripy test builds an event with its checks turned off, such as `test_kever`'s inception under a non-transferable prefix that lists a next-key digest
- **THEN** its vector holds keripy's refusal, and the crate refuses it

### Requirement: The crate and keripy agree in both directions
For every [KEL](../../../../architecture/language/kel.md) of the corpus that keripy produced, the crate SHALL reach the [key state](../../../../architecture/language/key-state.md) keripy reached, and SHALL refuse every event keripy refused; an event keripy refuses as it reads it, before any key state, the crate SHALL refuse as it reads it too. For every KEL the crate's own tests produce, keripy SHALL reach the key state the crate reached, and SHALL refuse every event the crate refused. The corpus SHALL hold, in both directions, KELs on P-256 keys for what the [key-state](../key-state/spec.md) spec names: an establishment-only KEL whose rotation commits to other weights than its current keys carry, a partial rotation under weighted thresholds whose signatures carry 2 different indices, a digest seal in every establishment event, a change of [witness](../../../../architecture/language/witness.md)es whose cut witness's receipt is a couple, and a delegated inception that an establishment-only delegator approves with a rotation by a [key event seal](../../../../architecture/language/key-event-seal.md). It SHALL hold as well, for each rule of the key state that refuses an event, a KEL of the crate's holding an event the rule refuses beside one keripy accepts. One rule of keripy's stays outside the comparison: keripy holds apart an event of a validator's own, witnessed or delegated [AID](../../../../architecture/language/aid.md) that arrives from another source (`MisfitEventSourceError`), a rule the key-state spec gives the caller; the KELs resting on it, from keripy's `test_misfit_escrow` and `test_misfit_escrow_delegated`, are held apart, and none of their steps is compared. A deviation of the crate's from keripy SHALL be listed in its vector with its reason, and the check SHALL match keripy up to the deviating step, SHALL assert there the crate's answer and keripy's, and SHALL fail when the replay never reaches that step. Four are listed. The crate does not implement superseding recovery, so it answers a rotation of keripy's that supersedes accepted events as likely duplicitous. It takes a delegated event's approval from the seal in its delegator's KEL and never reads a seal source couple, since the KERI specification makes that seal the approval and a source couple a reference to it. It counts a listed witness's receipt couple attached to the event toward the witness threshold, since the KERI specification makes a non-transferable witness's couple its receipt. And it counts a key or a witness once toward a threshold, however many codes its signature comes under, since a threshold counts the keys and the witnesses that sign.

**Example:** one KEL in each direction.

| KEL | written by | folded by | compared |
|---|---|---|---|
| keripy's partial rotation test, replayed in KERI 2.00 | keripy | the crate | current keys, next-key digests, thresholds, witness list, sequence number |
| an establishment-only identity: inception by one key, rotation 1 by that key alone committing to weights of 1/2, rotation 2 by 2 keys each under 2 indices, rotation 3 changing its witnesses | the crate | keripy, in the oracle's image | the same |
| an inception under another key's basic prefix, then the inception of that key | the crate | keripy, in the oracle's image | the first refused, the second accepted |

**Example:** the deviations listed, by the marker that follows the deviating step in a vector's reason, as `step 7: superseding recovery`.

| marker | the deviating event | the crate | keripy |
|---|---|---|---|
| `superseding recovery` | a rotation superseding an accepted event | likely duplicitous | accepted |
| `unsourced delegation` | a delegated `dip` without a seal source couple, after the rotation of its delegator that approves it | accepted | waits for its delegator: held back until its escrow pass |
| `seal source couple elsewhere` | the same `dip` with a couple naming rotation 1 of its delegator, which anchors no seal of it, where rotation 2 approves it | accepted | waits for its delegator: drops the couple, then holds the `dip` back until its escrow pass |
| `seal source couple at 0` | the same `dip` with a couple naming its delegator's inception | accepted | refused: no delegating event sits at sequence number 0 |
| `receipt couple` | an inception under witness threshold 1, its one witness's receipt a couple attached to it | accepted | waits for receipts: it reads the couples attached to an event only once it accepts the event |
| `one key counted once` | an inception under count threshold 2 over 2 keys, signed by one key under the codes `E` and `F`; a rotation under next threshold 2, signed by one committed key under `E` and `2E`, both exposing its slot | waits for signatures | accepted: one committed key rotates the AID |
| `one witness counted once` | an inception under witness threshold 2, receipted by one witness under the codes `A` and `B` | waits for receipts | accepted |

#### Scenario: A KEL keripy wrote folds to keripy's key state
- **WHEN** the crate folds a KEL of the corpus that keripy wrote
- **THEN** it reaches the key state the vector records from keripy

#### Scenario: A KEL the crate wrote folds to the crate's key state in keripy
- **WHEN** the oracle folds a KEL the crate wrote
- **THEN** keripy reaches the key state the crate reached

#### Scenario: A KEL resting on keripy's source rule is held apart
- **WHEN** a KEL of the corpus meets keripy's `MisfitEventSourceError`
- **THEN** the check counts it apart and compares none of its steps

#### Scenario: A listed deviation is asserted at its step
- **WHEN** a vector lists a deviation at one of its steps, such as `step 1: receipt couple`
- **THEN** the check matches keripy up to that step, asserts there the crate's answer and keripy's that the deviation names, and fails when the replay ends before that step

#### Scenario: An event keripy refuses, the crate refuses
- **WHEN** the crate is given an event of the corpus that keripy refused, such as a rotation signed by a key the prior event never committed to
- **THEN** the crate refuses it or answers that it waits, as keripy did

#### Scenario: An event keripy refuses as it reads it, the crate refuses as it reads it
- **WHEN** keripy, folding a KEL the crate wrote, refuses one of its events as it reads it, such as an inception under another key's basic prefix
- **THEN** the crate refuses the same event as it reads it

### Requirement: The oracle runs every night against the committed corpus
A nightly job SHALL regenerate the corpus from the pinned keripy and SHALL run the check in both directions. A regenerated corpus that differs from the committed one, and a disagreement in either direction, SHALL fail the job. The pin SHALL move only through a change that commits the regenerated corpus with it.

**Example:** 3 nights.

| night | pin | keripy's main line | the job |
|---|---|---|---|
| 1 | `94f5423a…` | at `94f5423a…` | passes |
| 2 | `94f5423a…` | moved on | passes: the pin holds the oracle |
| 3 | moved to a later commit, without the corpus regenerated | | fails: the regenerated corpus differs from the committed one |

#### Scenario: A drifted corpus fails the nightly job
- **WHEN** the corpus regenerated from the pin differs from the committed corpus
- **THEN** the nightly job fails and shows the difference

#### Scenario: A disagreement in either direction fails the nightly job
- **WHEN** keripy folds a KEL the crate wrote to a key state other than the crate's
- **THEN** the nightly job fails

### Requirement: A vector of `cesr-rs` enters the corpus only when the oracle reproduces it
A vector taken from a corpus of `cesr-rs` SHALL enter the crate's corpus only when the oracle produces the same output for the same input. A vector the oracle does not reproduce SHALL stay out, listed with the oracle's output beside it.

**Example:** 2 primitives from the corpora of `cesr-rs`.

| vector | the oracle | in the crate's corpus |
|---|---|---|
| a P-256 key under code `1AAJ`, 48 characters | the same 48 characters | yes, naming both sources |
| a vector whose expected bytes differ from what the oracle produces | other bytes | no, listed with both outputs |

#### Scenario: A reproduced vector is admitted
- **WHEN** the oracle produces the output a `cesr-rs` vector expects
- **THEN** the vector enters the corpus, naming `cesr-rs` and the keripy commit that reproduced it

#### Scenario: A vector the oracle disagrees with is kept out and listed
- **WHEN** the oracle produces another output for a `cesr-rs` vector
- **THEN** the vector stays out of the corpus and is listed with both outputs

### Requirement: Every parser entry point is fuzzed, and a crash becomes a corpus case
Every entry point that reads bytes — a primitive, kerita-cesr's, and an attachment group, an event and a stream of events, kerita's — SHALL have a fuzz target, all of them in kerita's fuzz crate, `crates/kerita/fuzz`. The event target SHALL count an event read that does not write back to the bytes it was read from as a crash. A nightly job SHALL fuzz every target. An input that crashes the crate SHALL be stored as a corpus case that every ordinary `just test` replays on the workspace's own toolchain.

**Example:** an input found by fuzzing the event entry point.

```
1. the nightly fuzz job finds an input that crashes the event parser, and fails
2. the fix commits the input as a corpus case beside the fix
3. every `just test` from then on reads that input and expects a refusal
```

#### Scenario: A stored crash is replayed by an ordinary run
- **WHEN** `just test -p kerita` runs
- **THEN** every stored crash input is read again, and each is refused without a crash, and every event input the event target reads writes back to its bytes

#### Scenario: A crash found by fuzzing fails the nightly job
- **WHEN** the nightly fuzz job finds an input that crashes the crate
- **THEN** the job fails and keeps the input

### Requirement: A failed comparison names the field that differs
When the crate's bytes for a vector differ from keripy's, the failure SHALL name the first field that differs and SHALL show both events rendered field by field.

**Example:** the crate writes the inception of `test_keri_native_dumps_loads` with a wrong current threshold.

```
corpus case keripy 94f5423a… tests/core/test_serdering.py::test_keri_native_dumps_loads
first difference: kt
  keripy:  MAAB   kt = 1
  crate:   MAAC   kt = 2
```

#### Scenario: A byte difference is reported by field
- **WHEN** the bytes the crate writes for a vector differ from keripy's
- **THEN** the failure names the first differing field and renders both events field by field
