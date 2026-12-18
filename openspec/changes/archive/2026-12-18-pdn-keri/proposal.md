# Proposal: pdn-keri

## Why

[ADR-0017](../../../specs/architecture/adr/0017-keri-identity-layer.md) adds rules on top of KERI: the role of every key, the weight each role carries, the limits on an identity's KEL, the number of its witnesses, and the receipts a change of witnesses needs. `kerita` holds KERI alone and leaves those rules to the crates that consume it, so that its answers stay keripy's ([kerita's design](../2026-11-01-kerita/design.md), D2). A validator built on `kerita` alone therefore accepts every rotation keripy accepts, the ones ADR-0017 exists to refuse among them. The witness, an identity's inception, linking and revocation all ask those rules, so they come first, as a crate of the platform: `pdn-keri`.

**Example:** rotation 2 of Alice's KEL, signed by phone key 2 and laptop key 1, each committed at weight 1/2 by rotation 1 (ADR-0017 DR-11), reaches Bob's phone with the receipts of 2 of her 3 witnesses. The second row is the rotation of DR-3, in which a thief who holds her phone and her laptop lowers her paper's weight.

| rotation 2 | `kerita` | `pdn-keri` |
|---|---|---|
| links a tablet: phone key 3, laptop key 2 and tablet key 1 committed at 1/2, the paper at 1 | accepted | accepted |
| the same, with the paper committed at 1/2 | accepted | refused: a recovery key weighs 1 |
| the same, with its current threshold the count `2` | accepted | refused: a threshold is one clause of fractional weights |
| the same, listing 2 witnesses | accepted | refused: an identity has at least 3 witnesses |
| the same, with the tablet's record key an Ed25519 key | accepted | refused: a device's keys are P-256 keys |
| drops the paper | accepted | accepted, its list of changes naming the dropped recovery key |

The last row is a rule for signers: a second party whose user did not choose to drop the paper refuses to sign (DR-29), and no validator can tell.

## What Changes

A new crate, `crates/pdn-keri`, over `kerita` alone among the workspace's crates and under `kerita`'s discipline: no I/O, no clock, no randomness and no secret key, handing a signer the bytes to sign. It holds:

- **The role statement** — the KERI self-addressing data that every establishment event anchors by a digest seal, its only seal. It gives each next-key digest of that event its role: recovery by paper, recovery by the service, external co-signer, or device with the device's record key (DR-14).
- **The device id** — a digest over a domain tag, the identity's AID and the device's record key (DR-6).
- **The rules over an establishment event**, applied once `kerita` has checked the event's position and signatures, with the roles read from the role statement of the previous establishment event (DR-8 to DR-15):
  - the inception sets the trait `EO`, takes its own SAID as its AID and has one current key at weight 1, and the KEL holds no delegated event;
  - a next-key digest carried forward keeps its role, and every next key carries its role's weight: 1/2 for a device, or 1 for the sole device of an identity without an external co-signer, 1/2 for the external co-signer, 1 for a recovery key, with at most one external co-signer;
  - both thresholds are one clause of fractional weights, and the current keys of a rotation are exactly its signers, each at the weight the previous establishment event committed for it;
  - a role statement lists at most 32 devices, no record key twice, and no record key that an earlier rotation dropped;
  - a device's key in the key set and its record key are P-256 keys (DR-2): the key of a device's slot is checked where an event carries it in the clear, as a current key, and the record key in the role statement;
  - an event lists at least 3 witnesses, each under a non-transferable AID, and its witness threshold is a majority of them; a section below derives the AID's form from ADR-0017;
  - the KEL, its role statements counted, stays within 1,048,576 bytes, and an identity over a limit is invalid; a section below sets what the size counts.
- **The previous witnesses' receipts** — a rotation also needs receipts from a majority of the witnesses the previous establishment event lists (DR-16). `kerita` counts the receipts of the list the rotation sets, and `pdn-keri` counts the previous list's, a removed witness's as a receipt couple attached to the rotation. A section below sets the rule.
- **The rules before receipts, on their own** — the rules that apply before any receipt exists are callable apart from the receipt rule, since a witness applies them before it receipts an event (DR-3).
- **An inception and a rotation drafted from an act** — the inception of a first device, and a rotation that takes one act or several: linking or revoking a device, a device's replacement of its own record key, adding, replacing or dropping a recovery key, changing the witnesses or the external co-signer. The draft takes its current keys and their weights from its signers' commitments (DR-11), carries every other commitment forward unchanged (DR-12) and writes the role statement, so that it passes the rules above. A refused case in the tests is a valid draft with one field changed.
- **A witness's receipt attached to a rotation** — given a rotation and a witness's signature over it, the crate attaches the receipt in the form its list takes: an indexed signature for a witness of the list the rotation sets, since keripy holds back an event its listed witnesses receipt by couples alone, and a receipt couple for a witness the rotation removes.
- **Held to keripy** — the KELs the crate drafts, their receipts attached, go through `kerita`'s oracle, which pins keripy: keripy accepts each with the key state `kerita` reaches. `kerita`'s oracle gains a test of what keripy does with a removed witness's couple once it accepts the rotation, a case its corpus does not hold.
- **What a rotation changes** — the devices and their record keys, the witnesses and their threshold, the external co-signer and the recovery keys, each derived from the difference with the previous establishment event, and whether the rotation commits again to every recovery key. This is what a second party names in its prompt and checks before it signs (DR-29); the rules over an establishment event do not apply it.

### The size limit of a KEL

The texts of a KEL's events, as their signatures cover them, and the role statements those events anchor, as their SAIDs cover them, sum to at most 1,048,576 bytes (DR-13). Signatures and receipts are outside the sum, so the sum is the same on every device, whichever receipts its copy holds, and a witness reaches it before it receipts an event, among the rules before receipts. This is the one limit on a KEL's length, and it bounds the number of its events with it.

**Example:** rotation 2 of the identity KEL in `kerita`'s corpus, with 2 current P-256 keys, 3 next-key digests and 1 digest seal, is 488 bytes, and each further next-key digest adds 44; a role statement is 60 bytes, and 52 more for each device and 4 for each other key (design D2). A test of the crate holds both sizes of the table.

| identity | a rotation with its role statement | rotations within 1,048,576 bytes |
|---|---|---|
| 2 devices and a paper sheet | 656 bytes | about 1,600 |
| 32 devices, an external co-signer, a paper sheet and the recovery service | 3,756 bytes | about 280 |

**Rejected alternatives:**

- A limit of 4,096 events beside the limit in bytes.
  - **Cons:** it never applies, so no test reaches it: 4,096 events within 1,048,576 bytes are 256 bytes each, and rotation 1 of the corpus's identity KEL, with 1 current key and 3 next-key digests, is 436 bytes before any role statement.
- A limit of 4,096 events alone.
  - **Pros:** an event's sequence number decides it, without the events before it; every identity makes the same number of rotations, whatever the number of its devices.
  - **Cons:** it bounds a KEL's bytes only through its largest event, which these rules leave open in the number of witnesses, of recovery keys and of seals; at 32 devices, 4,096 rotations are at least 14 MB.

### A witness's AID

Every witness an establishment event lists has a non-transferable AID: a prefix that is the witness's key under a code that says the key never changes, `B` for an Ed25519 key and `1AAI` for a P-256 key. An event that lists a witness under another code is refused, by a witness too, since the rule reads the event alone.

ADR-0017 describes a witness as one key that never changes, and the rule holds validators to that description. Whoever retires a witness destroys the witness's key, and an identity replaces a misbehaving witness by a rotation of its own (DR-16): nothing rotates a witness's key. One leaked witness key is a failure the majority absorbs (DR-15), and the keys of an operator the user left keep their power over the positions before the change (Risk 18). No decision gives a witness a KEL. An AID that is one key, with no KEL and no rotation, is what KERI calls non-transferable, and its prefix carries the code that says so. ADR-0017 names neither the term nor the code, and KERI makes a witness's AID non-transferable by custom, so the refusal is this change's rule on top of both.

The form the previous witnesses' receipts take rests on the rule: a receipt couple is KERI's form for a non-transferable AID, verified by the prefix alone, and keripy skips a couple whose AID is transferable.

**Example:** witness 0 of the identity KEL in `kerita`'s corpus, `BOsZtZhR0jEp-RtgEfP38hwCLzvrI5sRC71jJyBUK1Tv`, and the same key under the transferable code.

| the witness an event lists | `kerita` | `pdn-keri` | keripy, given its couple on a rotation that removes it |
|---|---|---|---|
| `BOsZtZhR0jEp-RtgEfP38hwCLzvrI5sRC71jJyBUK1Tv` | accepted | accepted | verifies, keeps and serves it |
| `DOsZtZhR0jEp-RtgEfP38hwCLzvrI5sRC71jJyBUK1Tv` | accepted | refused: a witness's AID is non-transferable | skips it |

**Rejected alternatives:**

- No rule: `pdn-keri` takes as a witness what `kerita` takes.
  - **Pros:** a prefix under either code is one key with no KEL, so nothing an honest device relies on differs.
  - **Cons:** keripy skips the couple of a removed witness whose AID is transferable, so the form of the previous witnesses' receipts holds for a part of the KELs alone; a refusal added once identities exist makes every KEL that lists such a witness invalid.

### The previous witnesses' receipts

A rotation is accepted once the witnesses whose receipts it carries include a majority of the witnesses the previous establishment event lists, beside the majority of the list the rotation sets, which `kerita` counts (DR-16). A witness in the list the rotation sets receipts the rotation as a witness of any event does, and where the previous list holds that witness too, the same receipt counts there. A witness the rotation removes has no index into the list the rotation sets, so its receipt is a receipt couple attached to the rotation: the witness's AID and its signature over the rotation. That is the form KERI gives an endorsement: a signature on an event by an AID that is neither its controller nor one of its witnesses. `pdn-keri` verifies each couple that names a witness of the previous list, since `kerita` neither counts nor checks a couple from outside the list an event sets, and it counts a witness once, whichever form its receipt takes. A rotation that leaves the witnesses as they are has one list, and `kerita`'s count answers for both.

The rule reads the receipts attached to the rotation. An `rct` delivers a receipt, and its signatures count once the caller moves them onto the rotation, as for every receipt `kerita` counts. No device accepts the rotation without the removed witnesses' couples, so whoever stores and serves it keeps them with it.

keripy accepts such a rotation on the receipts of the list it sets, as the vector `test_cut_witness_receipt` of `kerita`'s corpus shows, which answers the point DR-16 leaves to verify. At the commit the oracle pins, keripy also verifies the couple, stores it apart from the witnesses' signatures, where it counts toward no threshold, and serves it attached to the rotation, whether it arrived attached or in an `rct` (`processAttachedReceiptCouples`, `processReceipt`, `cloneEvtMsg`). ADR-0017's section on departures from KERI describes this form as a standard receipt without an index.

**Example:** rotation 13 of Alice's KEL moves her from Tellipod's witnesses T1, T2 and T3 to her company's A1, A2 and A3, with witness threshold 2.

| receipts attached to rotation 13 | `kerita` | `pdn-keri` |
|---|---|---|
| A1's and A2's indexed signatures, T1's and T2's couples | accepted | accepted: 2 of T1, T2 and T3, and 2 of A1, A2 and A3 |
| the same, with T3's couple in place of T2's | accepted | accepted |
| A1's, A2's and A3's indexed signatures alone | accepted | waits: no witness of the previous list receipted it |
| A1's and A2's indexed signatures, T1's couple | accepted | waits: T1 alone of the previous list receipted it |
| the first row, with T2's couple signed by another key | accepted | waits: T2's couple does not verify |
| A1's indexed signature, T1's and T2's couples | waits for receipts | |

A rotation that replaces T3 alone with T4 needs no couple: T1's and T2's indexed signatures are a majority of both lists.

**Rejected alternatives:**

- An `rct` of its own, kept and served beside the rotation.
  - **Cons:** KERI makes an `rct` the delivery of a signature, which a validator verifies as if attached and then attaches to its copy of the event, and keripy stores a couple from either source in one place; kept apart, it is a second message every store of KELs matches to rotation 13 by its SAID, and one that arrives before its rotation needs an escrow of its own, which the KERI specification names as open to spurious references.
- A majority of the previous witnesses stays listed, and the change takes 2 rotations.
  - **Pros:** every receipt that counts is an indexed signature, the only receipt KERI counts toward a witness threshold; no witness receipts a rotation that removes it.
  - **Cons:** rotation 13, listing T1, T2, A1, A2 and A3 with witness threshold 3, needs T1's and T2's receipts both, and rotation 14, listing A1, A2 and A3, needs those of all 3, where the chosen rule takes any 2 of 3 on each side: once T1 has receipted rotation 13 and T2 stops answering, rotation 13 does not complete and no other rotation takes its position, so the identity links and revokes no device until T2 answers again; each of the 2 rotations is signed by 2 parties with the user present; between them the identity lists witnesses of 2 operators, so DR-15, DR-16 and DR-43 change; a stock validator still accepts a rotation without the previous majority, so the rule on top of KERI stays.

## Set by the design

- The role statement's fields and encoding, and how it travels with the event that anchors it (design D2, D3). Its size decides how many rotations fit the size limit, which DR-13 asks to measure, and a test of the crate measures it.
- The domain tags of the device id and of the role statement (design D2, D4).
- Where the vectors of this change live: the crate's KELs in a corpus of its own that `kerita`'s oracle folds, with nothing of the platform in `kerita`'s tree (design D11).

## Out of Scope

- **KERI itself** — events, signatures, thresholds, key state, and receipts counted against the list an event sets are `kerita`'s.
- **ADR-0017's messages outside the KEL** — endpoint bindings, key state statements, stamps and fork notices — and records.
- **Collecting a rotation's receipts** — the order in which a rotation goes to the witnesses it adds and to those it removes, the form in which a witness hands its receipt over, an `rct` among them, and passing the removed witnesses' couples on to the new witnesses and to peers (DR-16).
- **What a device does with KELs over time** — storing and serving them, each rotation with the receipts it is accepted with, the escrow and its shares for each identity and each sender (DR-4), witness time and freshness (DR-15), freezing an identity on duplicity and the proof of duplicity it acts on (DR-16).
- **Signing** — keys in hardware, which no validator sees behind a key's type, the user's presence and the code a second party types (DR-2, DR-23, DR-29).
- **Operating conditions** — none of them reaches a library with no I/O, no clock and no state; they reach its callers.

## Capabilities

### New Capabilities

- `components/mee-pdn/pdn-keri/crate`: what the crate depends on and what it never does.
- `components/mee-pdn/pdn-keri/role-statement`: the role statement, its roles and indices, its digest seal, and the device id.
- `components/mee-pdn/pdn-keri/validation`: the rules over an establishment event, the rules before receipts, and the previous witnesses' receipts.
- `components/mee-pdn/pdn-keri/rotations`: an inception and a rotation drafted from an act, a witness's receipt attached to a rotation, and what a rotation changes.

### Modified Capabilities

None.

## Impact

- **`crates/pdn-keri`** (new), depending on `kerita` alone among the workspace's crates, with no crate of the workspace depending on it.
- **`crates/kerita`** re-exports `kerita-cesr`'s count codes, and its oracle gains one test and folds the KELs `pdn-keri` drafts, in its image and with the keripy it pins.
- **`scripts/`**: `check-keri-graph.sh` holds the crate's product build to `kerita`'s list, `keri-oracle.sh` folds the crate's corpus, `build-mobile.sh` builds the crate; the nightly job runs its tests with the KERI crates'.
- **The glossary** under `architecture/language/` gains the role statement, the record key and the device id.
- **The workspace's `CLAUDE.md`** gains the crate in its list, with its own `CLAUDE.md` beside it.
