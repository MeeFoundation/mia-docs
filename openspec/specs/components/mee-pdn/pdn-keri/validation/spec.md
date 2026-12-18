# Identity KEL validation

## Purpose

The rules [ADR-0017](../../../../architecture/adr/0017-keri-identity-layer.md) sets over the establishment events of an identity's [KEL](../../../../architecture/language/kel.md), which every device and every [witness](../../../../architecture/language/witness.md) applies on top of [kerita](../../kerita/key-state/spec.md)'s validation: the rules that read no receipt, the receipts of the previous witnesses, and the order in which an event is refused or waits.

## Requirements

### Requirement: An identity state is a fold of the KEL with its role statements
The crate SHALL fold a KEL, given as its establishments in order, into an identity state: the [key state](../../../../architecture/language/key-state.md) `kerita` reaches after the latest accepted event, that event's [role statement](../../../../architecture/language/role-statement.md), the [record keys](../../../../architecture/language/record-key.md) that rotations dropped, and the bytes the size limit has counted. Given a state and the establishment that follows it, or no state and an inception, the crate SHALL answer with the next state or with a verdict. A verdict SHALL be one of `kerita`'s, passed on unchanged, or one of 2 of the crate's: the event waits for receipts of the previous witnesses, or the event is refused under a rule, which the verdict names.

**Example:** Alice's KEL of an inception and 2 rotations, given to Bob's phone one event at a time, then again after a restart.

| given | answer |
|---|---|
| the inception, no state | Alice's identity state at 0 |
| rotation 2, the state at 0 | `kerita`'s verdict: waits for the prior event at sequence number 1 |
| rotation 1, the state at 0 | the state at 1 |
| rotation 2, the state at 1 | the state at 2 |
| the 3 establishments as stored, folded from the start | the same state at 2 |

#### Scenario: A stored KEL folds to the state it was accepted into
- **WHEN** the establishments of a KEL, each accepted in turn, are folded again from the first
- **THEN** the fold reaches the same identity state

#### Scenario: A verdict of kerita is passed on
- **WHEN** a rotation is given before the rotation it follows
- **THEN** the crate answers with `kerita`'s verdict that the event waits for the prior event

### Requirement: An identity's KEL holds an inception and rotations, under the establishment-only trait
The inception of an identity SHALL be an `icp` that sets the trait `EO`, under an AID that is the inception's own SAID, with one current key at weight 1, and every later event SHALL be a `rot`. The crate SHALL refuse a `dip`, a `drt`, an inception without `EO`, an inception under another AID, and an inception with more than one current key or with a current key at another weight.

**Example:** inceptions of Alice's identity, whose first device is her phone.

| the inception | outcome |
|---|---|
| `icp`, `EO`, phone key 0 at weight 1 | accepted |
| the same without `EO` | refused: no establishment-only trait |
| the same as a `dip` naming a delegator | refused: a delegated event |
| `icp`, `EO`, phone key 0 and laptop key 0 at 1/2 each | refused: an inception has one current key |
| `icp`, `EO`, phone key 0 as the AID | refused: an AID that is not the inception's SAID |

#### Scenario: An inception with the trait and one key is accepted
- **WHEN** an `icp` sets `EO` and lists one current key at weight 1, and passes every other rule
- **THEN** the crate accepts it

#### Scenario: An inception without the trait is refused
- **WHEN** the same inception sets no trait
- **THEN** the crate refuses it

#### Scenario: An inception under its key as its AID is refused
- **WHEN** an inception names its one current key as its AID, under the count 1 as its threshold, which `kerita` accepts
- **THEN** the crate refuses it

#### Scenario: A delegated rotation is refused
- **WHEN** an event that follows an accepted inception is a `drt`
- **THEN** the crate refuses it, where `kerita` takes a `drt` of an AID nothing delegates as a rotation

### Requirement: Thresholds are one clause of fractional weights, and a next key carries the weight of its role
The threshold of an establishment event's current keys and that of its next keys SHALL each be one clause of fractional weights. Each next key SHALL carry the weight of the role the event's role statement gives it: 1 for recovery by paper and for recovery by the service; 1/2 for the external co-signer; and for a device 1/2, or 1 where the statement lists that device alone and no external co-signer. A role statement SHALL list at most one external co-signer. The crate SHALL refuse an event that breaks any of these.

**Example:** the next keys of Alice's events, and the same with one weight changed.

| next keys and weights | outcome |
|---|---|
| phone at 1, paper at 1: a sole device, no external co-signer | accepted |
| phone at 1/2, laptop at 1/2, paper at 1 | accepted |
| phone at 1/2, external co-signer at 1/2, paper at 1 | accepted |
| phone at 1/2, paper at 1: a sole device at 1/2 | refused: a weight other than its role's |
| phone at 1/2, laptop at 1/2, paper at 1/2 | refused: a weight other than its role's |
| phone at 1, external co-signer at 1/2 | refused: a weight other than its role's |
| the threshold of the next keys the count `2` | refused: no single clause of fractional weights |
| 2 entries of the external co-signer | refused: more than one external co-signer |

#### Scenario: A sole device without an external co-signer carries 1
- **WHEN** an event's role statement lists one device and no external co-signer, and commits to that device's key at weight 1
- **THEN** the crate does not refuse it under this rule

#### Scenario: A sole device at 1/2 is refused
- **WHEN** the same event commits to that device's key at 1/2
- **THEN** the crate refuses it

#### Scenario: A sole device beside the external co-signer at 1 is refused
- **WHEN** an event's role statement lists one device and the external co-signer, and commits to the device's key at weight 1
- **THEN** the crate refuses it, and a rotation that the device's key alone signs is not drafted

#### Scenario: A recovery key below 1 is refused
- **WHEN** a rotation commits to the paper's key at 1/2
- **THEN** the crate refuses it

#### Scenario: A threshold given as a count is refused
- **WHEN** a rotation's threshold of current keys is the count `2`
- **THEN** the crate refuses it, where `kerita` accepts it

#### Scenario: A threshold of 2 clauses is refused
- **WHEN** a rotation's threshold of next keys is 2 clauses of fractional weights
- **THEN** the crate refuses it, where `kerita` accepts it

### Requirement: The current keys of a rotation are its signers, at the weights committed for them
Every current key of a rotation SHALL sign the rotation and SHALL expose a next-key digest of the previous establishment event, and its weight in the rotation SHALL be the weight that event committed at that digest. A rotation that lacks the signature of one of its current keys SHALL wait for signatures, and a signature that exposes no digest SHALL count as no signature of a key under a commitment of the previous event. The crate SHALL refuse a rotation with a current key under no commitment of the previous event, and with a current key at another weight than its commitment's.

**Example:** rotation 2 of Alice's KEL, where rotation 1 committed phone key 2 and laptop key 1 at 1/2 each and the paper at 1.

| current keys of rotation 2 | signed by | outcome |
|---|---|---|
| phone key 2 and laptop key 1 at 1/2 each | both | accepted |
| the paper's key at 1 | the paper | accepted: a recovery rotation |
| phone key 2 and laptop key 1 at 1/2 each | the phone alone | `kerita`'s verdict: waits for signatures |
| phone key 2 at 1 | the phone | refused: another weight than its commitment's |
| phone key 2, laptop key 1 and a key no commitment holds | all 3 | refused: a current key under no commitment |
| phone key 2, laptop key 1 and a key no commitment holds | the phone and the laptop | waits for signatures, though the 2 meet both thresholds |

In rotation 3, signed by the phone, the laptop and the tablet, the tablet's signature under the current-only code exposes no digest: the rotation waits for signatures, though the phone's and the laptop's meet the previous next threshold, and the same signature exposing the tablet's digest is accepted.

#### Scenario: Two devices sign at their committed weights
- **WHEN** a rotation lists as current keys 2 devices' keys, each at the 1/2 the previous event committed, and both sign
- **THEN** the crate does not refuse it under this rule

#### Scenario: A current key at another weight is refused
- **WHEN** a rotation lists at weight 1 a key the previous event committed at 1/2
- **THEN** the crate refuses it

#### Scenario: A current key under no commitment is refused
- **WHEN** a rotation lists a current key whose digest the previous event does not hold, signed by it and by signers that meet both thresholds
- **THEN** the crate refuses it, where `kerita` accepts it

#### Scenario: A current key that has not signed leaves the rotation waiting
- **WHEN** the same rotation carries the signatures that meet both thresholds and not that key's
- **THEN** the crate answers that it waits for signatures, where `kerita` accepts it

#### Scenario: A committed key's signature that exposes nothing counts as none
- **WHEN** a rotation's 3 current keys are each under a commitment, the signatures of 2 of them meet both thresholds, and the third key's signature exposes no digest
- **THEN** the crate answers, under the rules before receipts and under every rule, that it waits for signatures, and accepts the rotation once that signature exposes its key's digest

### Requirement: A next key that is carried forward keeps its role
A next-key digest that an establishment event shares with the previous establishment event SHALL have, in the event's role statement, the role the previous statement gave it. The crate SHALL refuse an event that gives such a digest another role.

**Example:** rotation 2 of Alice's KEL carries the paper's digest forward from rotation 1.

| the role of the paper's digest in rotation 2 | outcome |
|---|---|
| recovery by paper | accepted |
| a device, with a record key | refused: a role changed |
| recovery by the service | refused: a role changed |

#### Scenario: A carried recovery key stays a recovery key
- **WHEN** a rotation carries the paper's digest forward under recovery by paper
- **THEN** the crate does not refuse it under this rule

#### Scenario: A relabelled key is refused
- **WHEN** a rotation carries a device's digest forward under recovery by paper
- **THEN** the crate refuses it

### Requirement: A role statement lists at most 32 devices, and no record key twice or again
A role statement SHALL list at most 32 devices and SHALL list no record key in 2 entries. A record key that an earlier role statement of the KEL listed and a later one left out SHALL be listed by no statement after that. The crate SHALL refuse an event whose statement breaks any of these.

**Example:** role statements of Alice's KEL, whose rotation 5 revoked her old phone.

| the statement | outcome |
|---|---|
| 32 devices | accepted |
| 33 devices | refused: more than 32 devices |
| the laptop's record key in 2 entries | refused: a record key listed twice |
| the old phone's record key, in rotation 6 | refused: a record key that a rotation dropped |
| the old phone's record key, in rotation 7, after a rotation 6 that leaves it out | refused: a record key that a rotation dropped |

#### Scenario: A 33rd device is refused
- **WHEN** a rotation's role statement lists 33 devices, where the same rotation with 32 passes
- **THEN** the crate refuses it

#### Scenario: A record key in 2 entries is refused
- **WHEN** a role statement lists one record key in 2 entries
- **THEN** the crate refuses the event

#### Scenario: A dropped record key is refused for good
- **WHEN** a rotation drops a device, and a later rotation lists that device's record key
- **THEN** the crate refuses the later rotation, and a fold of the stored KEL refuses it too

### Requirement: A device's keys are P-256 keys
The inception's current key, and every current key of a rotation that exposes a digest whose role is a device, SHALL be a P-256 key under `1AAJ`. A device's record key is one by the role statement's form. The crate SHALL refuse an event that carries a device's key of another type. The rule reads a key's type: where the key is held is no part of an event.

**Example:** rotation 2 of Alice's KEL, signed by her phone and her laptop.

| the keys | outcome |
|---|---|
| phone key 2 and laptop key 1, both P-256 | accepted |
| laptop key 1 an Ed25519 key, committed by its digest in rotation 1 | refused: a device's key of another type |
| the paper's key an Ed25519 key, in a recovery rotation | accepted: the rule names devices |
| the inception's current key an Ed25519 key | refused: a device's key of another type |

#### Scenario: An Ed25519 inception key is refused
- **WHEN** an inception lists an Ed25519 key as its one current key, signed by that key
- **THEN** the crate refuses it, where the same inception under a P-256 key is accepted

#### Scenario: An Ed25519 key in a device's slot is refused
- **WHEN** a rotation's signer exposes a device's digest with an Ed25519 key that matches the digest
- **THEN** the crate refuses the rotation, where `kerita` accepts it

#### Scenario: An Ed25519 recovery key is accepted
- **WHEN** a recovery rotation is signed by an Ed25519 key that matches the paper's digest
- **THEN** the crate does not refuse it under this rule

### Requirement: An event lists at least 3 witnesses under non-transferable AIDs, with a majority as its threshold
The witness list an establishment event sets SHALL hold at least 3 witnesses, each under a non-transferable code, `B` or `1AAI`, and the event's witness threshold SHALL be a majority of that list: the smallest count above half. The crate SHALL refuse an event that breaks any of these.

**Example:** establishment events of Alice's KEL.

| the list the event sets | witness threshold | outcome |
|---|---|---|
| 3 witnesses under `B` | 2 | accepted |
| 5 witnesses under `B` | 3 | accepted |
| 4 witnesses under `B` | 3 | accepted |
| 2 witnesses under `B` and a P-256 one under `1AAI` | 2 | accepted |
| 3 witnesses under `B` | 3 | refused: a threshold other than a majority |
| 3 witnesses under `B` | 1 | refused: a threshold other than a majority |
| 2 witnesses under `B` | 2 | refused: fewer than 3 witnesses |
| 2 witnesses under `B` and one under `D` | 2 | refused: a witness under a transferable code |

#### Scenario: Three witnesses with threshold 2 are accepted
- **WHEN** an event sets a list of 3 witnesses under `B` with witness threshold 2
- **THEN** the crate does not refuse it under this rule

#### Scenario: A P-256 witness under 1AAI is accepted
- **WHEN** a rotation cuts 1 of 3 witnesses under `B` and adds a P-256 witness under `1AAI`, with witness threshold 2
- **THEN** the crate does not refuse it under this rule

#### Scenario: A rotation that cuts to 2 witnesses is refused
- **WHEN** a rotation cuts 1 of 3 witnesses and adds none
- **THEN** the crate refuses it

#### Scenario: A threshold of every witness is refused
- **WHEN** an event sets a list of 3 witnesses with witness threshold 3
- **THEN** the crate refuses it

#### Scenario: A witness under a transferable code is refused
- **WHEN** a rotation adds a witness whose prefix is under `D`
- **THEN** the crate refuses it, where `kerita` accepts it

### Requirement: A KEL with its role statements stays within 1,048,576 bytes
The texts of a KEL's events, as their signatures cover them, and the texts of the role statements those events anchor SHALL sum to at most 1,048,576 bytes. Signatures and [receipts](../../../../architecture/language/receipt.md) SHALL stay outside the sum. The crate SHALL refuse the event that takes the sum past the limit, and the answer SHALL be the same whichever signatures and receipts the event's message carries.

**Example:** a rotation of 436 bytes with a role statement of 168 bytes, 604 in sum, after KELs of 2 lengths.

| the KEL before it | the rotation's message | the sum | outcome |
|---|---|---|---|
| 1,047,972 bytes | with 2 receipts | 1,048,576 | accepted |
| 1,047,972 bytes | with 3 receipts | 1,048,576 | accepted: receipts are outside the sum |
| 1,047,976 bytes | with 2 receipts | 1,048,580 | refused: over the size limit |

#### Scenario: A KEL at the limit is accepted
- **WHEN** a rotation brings the sum to exactly 1,048,576 bytes
- **THEN** the crate does not refuse it under this rule

#### Scenario: A KEL past the limit is refused
- **WHEN** a rotation takes the sum past 1,048,576 bytes
- **THEN** the crate refuses it, and it accepts the rotations before it

#### Scenario: Receipts do not move the sum
- **WHEN** the rotation at the limit is given once with 2 receipts and once with 3
- **THEN** the crate answers the same both times

### Requirement: A rotation needs receipts from a majority of the previous witnesses
A rotation SHALL be accepted only once the witnesses whose receipts it carries include a majority of the witnesses the previous establishment event lists, beside the receipts `kerita` counts against the list the rotation sets. A witness SHALL count by an indexed signature that verifies into the list the rotation sets, or by a receipt couple attached to the rotation whose AID one of the 2 lists holds and whose signature verifies under that AID; it SHALL count once, whichever forms its receipt comes in. A couple under an AID that neither list holds SHALL count for nothing and SHALL not be verified. A rotation short of that majority SHALL get the verdict that it waits for receipts of the previous witnesses. An inception has no previous list.

**Example:** rotation 13 of Alice's KEL moves her from Tellipod's witnesses T1, T2 and T3 to her company's A1, A2 and A3, with witness threshold 2.

| receipts attached to rotation 13 | `kerita` | the crate |
|---|---|---|
| A1's and A2's indexed signatures, T1's and T2's couples | accepted | accepted: 2 of T1, T2 and T3, and 2 of A1, A2 and A3 |
| the same, with T3's couple in place of T2's | accepted | accepted |
| A1's, A2's and A3's indexed signatures alone | accepted | waits for receipts of the previous witnesses |
| A1's and A2's indexed signatures, T1's couple | accepted | waits for receipts of the previous witnesses |
| the first row, with T2's couple signed by another key | accepted | waits for receipts of the previous witnesses |
| A1's indexed signature, T1's and T2's couples | waits for receipts | `kerita`'s verdict, passed on |

A rotation that replaces T3 alone with T4 needs no couple: T1's and T2's indexed signatures are a majority of both lists. With T1's and T4's indexed signatures and one under T2's index that another key made, `kerita` passes over the third and accepts the rotation on the first 2, and the crate counts T1 alone of the previous list: the rotation waits for receipts of the previous witnesses.

#### Scenario: Couples of 2 removed witnesses complete the previous majority
- **WHEN** a rotation that replaces all 3 witnesses carries 2 indexed signatures of the new witnesses and the couples of 2 of the previous witnesses
- **THEN** the crate accepts it

#### Scenario: The new witnesses alone leave the rotation waiting
- **WHEN** the same rotation carries the indexed signatures of all 3 new witnesses and no couple
- **THEN** the crate answers that it waits for receipts of the previous witnesses, where `kerita` accepts it

#### Scenario: A couple that does not verify counts for nothing
- **WHEN** the rotation carries one previous witness's couple and a second couple under a previous witness's AID with another key's signature
- **THEN** the crate answers that it waits for receipts of the previous witnesses

#### Scenario: A witness that stays counts toward both lists
- **WHEN** a rotation replaces 1 of 3 witnesses and carries the indexed signatures of the 2 that stay
- **THEN** the crate accepts it with no couple attached

#### Scenario: An indexed signature that does not verify counts for nothing
- **WHEN** a rotation replaces 1 of 3 witnesses and carries the indexed signatures of one witness that stays and of the one added, and an indexed signature at the other stayer's index that another key made
- **THEN** the crate answers that it waits for receipts of the previous witnesses, where `kerita` accepts it

#### Scenario: One witness under 2 forms counts once
- **WHEN** a rotation that replaces all 3 witnesses carries one previous witness's couple twice and no other previous witness's receipt
- **THEN** the crate answers that it waits for receipts of the previous witnesses

### Requirement: The rules before receipts are answered apart, and a broken rule is refused before any wait
The crate SHALL answer 2 questions about an establishment. The first SHALL apply every rule of this spec and of the role statement's that reads no receipt, and SHALL answer with the identity state the event reaches once receipted; a witness asks it before it receipts an event. The second SHALL apply the receipt rules too. Under either, an event that breaks a rule SHALL be refused whatever receipts it lacks, so that no caller keeps it waiting.

**Example:** rotation 2 of Alice's KEL, in 3 forms, with no receipt attached.

| rotation 2 | the rules before receipts | every rule |
|---|---|---|
| links a tablet | Alice's identity state at 2 | `kerita`'s verdict: waits for receipts |
| the same, with the paper committed at 1/2 | refused: a weight other than its role's | refused: a weight other than its role's |
| the same, signed by the phone alone | `kerita`'s verdict: waits for signatures | `kerita`'s verdict: waits for signatures |

#### Scenario: A witness is answered without receipts
- **WHEN** a rotation that passes every rule is given with no receipt, under the rules before receipts
- **THEN** the crate answers with the identity state the rotation reaches

#### Scenario: A rule-breaking rotation without receipts is refused, not held
- **WHEN** a rotation that lowers the paper's weight is given with no receipt, under every rule
- **THEN** the crate refuses it under the rule on weights, and does not answer that it waits for receipts
