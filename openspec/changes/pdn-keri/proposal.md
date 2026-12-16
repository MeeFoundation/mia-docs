# Proposal: pdn-keri

## Why

[ADR-0017](../../specs/architecture/adr/0017-keri-identity-layer.md) adds rules on top of KERI: the role of every key, the weight each role carries, the limits on an identity's KEL, the number of its witnesses, and the receipts a change of witnesses needs. `kerita` holds KERI alone and leaves those rules to the crates that consume it, so that its answers stay keripy's ([kerita's design](../archive/2026-11-01-kerita/design.md), D2). A validator built on `kerita` alone therefore accepts every rotation keripy accepts, the ones ADR-0017 exists to refuse among them. The witness, an identity's inception, linking and revocation all ask those rules, so they come first, as a crate of the platform: `pdn-keri`.

**Example:** rotation 2 of Alice's KEL, signed by phone key 2 and laptop key 1, each committed at weight 1/2 by rotation 1 (ADR-0017 DR-11), reaches Bob's phone with the receipts of 2 of her 3 witnesses. The second row is the rotation of DR-3, in which a thief who holds her phone and her laptop lowers her paper's weight.

| rotation 2 | `kerita` | `pdn-keri` |
|---|---|---|
| links a tablet: phone key 3, laptop key 2 and tablet key 1 committed at 1/2, the paper at 1 | accepted | accepted |
| the same, with the paper committed at 1/2 | accepted | refused: a recovery key weighs 1 |
| the same, with its current threshold the count `2` | accepted | refused: a threshold is one clause of fractional weights |
| the same, listing 2 witnesses | accepted | refused: an identity has at least 3 witnesses |
| drops the paper | accepted | accepted, its list of changes naming the dropped recovery key |

The last row is a rule for signers: a second party whose user did not choose to drop the paper refuses to sign (DR-29), and no validator can tell.

## What Changes

A new crate, `crates/pdn-keri`, over `kerita` alone among the workspace's crates and under `kerita`'s discipline: no I/O, no clock, no randomness and no secret key, handing a signer the bytes to sign. It holds:

- **The role statement** — the KERI self-addressing data that every establishment event anchors by a digest seal. It gives each next-key digest of that event its role: recovery by paper, recovery by the service, external co-signer, or device with the device's record key (DR-14).
- **The device id** — a digest over a domain tag, the identity's AID and the device's record key (DR-6).
- **The rules over an establishment event**, applied once `kerita` accepts the event, with the roles read from the role statement of the previous establishment event (DR-8 to DR-15):
  - the inception sets the trait `EO`, and the KEL holds no delegated event;
  - a next-key digest carried forward keeps its role, and every next key carries its role's weight: 1/2 for a device, or 1 for the sole device of an identity without an external co-signer, 1/2 for the external co-signer, 1 for a recovery key, with at most one external co-signer;
  - both thresholds are one clause of fractional weights, and the current keys of a rotation are exactly its signers, each at the weight the previous establishment event committed for it;
  - a role statement lists at most 32 devices, no record key twice, and no record key that an earlier rotation dropped;
  - an event lists at least 3 witnesses, and its witness threshold is a majority of them;
  - the KEL, its role statements counted, stays within a size limit, and an identity over a limit is invalid.
- **The receipts of a change of witnesses** — a rotation that changes the witnesses also needs receipts from a majority of the old witnesses, those the previous establishment event lists (DR-16). `kerita` counts the receipts of the list the rotation sets, and `pdn-keri` counts the old witnesses'.
- **The rules before receipts, on their own** — the rules that apply before any receipt exists are callable apart from the receipt rule, since a witness applies them before it receipts an event (DR-3).
- **A rotation drafted from an act** — linking or revoking a device, a device's replacement of its own record key, adding, replacing or dropping a recovery key, changing the witnesses or the external co-signer. The draft takes its current keys and their weights from its signers' commitments (DR-11), carries every other commitment forward unchanged (DR-12) and writes the role statement, so that it passes the rules above. A refused case in the tests is a valid draft with one field changed.
- **What a rotation changes** — the devices and their record keys, the witnesses and their threshold, the external co-signer and the recovery keys, each derived from the difference with the previous establishment event, and whether the rotation commits again to every recovery key. This is what a second party names in its prompt and checks before it signs (DR-29); the rules over an establishment event do not apply it.

## Not settled here

### The departing witnesses' receipts

The receipt rule depends on the answer, and the rest of the change does not. A witness that a rotation removes has no index into the list the rotation sets, so its receipt cannot come as an indexed signature, the form KERI counts. The question is partly answered: `kerita`'s oracle shows that keripy accepts a rotation which cuts a witness and carries that witness's receipt as a couple beside the receipts of the list it sets, and that keripy does not count the couple (`test_cut_witness_receipt`, kerita's design, "ADR-0017 as it stands"). `kerita` neither counts nor checks a couple whose witness the list does not hold. ADR-0017's section on departures from KERI describes the first option below.

**Example:** rotation 13 of Alice's KEL moves her from Tellipod's witnesses T1, T2 and T3 to her company's A1, A2 and A3.

| | a couple attached to the rotation | an `rct` of its own | a majority of the old witnesses stays listed |
|---|---|---|---|
| rotations | 13 | 13 | 13 and 14 |
| what the KEL carries | rotation 13 with A1's, A2's and A3's indexed signatures, and T1's and T2's couples | rotation 13 with A1's, A2's and A3's indexed signatures, and an `rct` from T1 and one from T2 naming rotation 13 by its SAID | rotation 13 listing T1, T2, A1, A2 and A3 with witness threshold 3, receipted by T1, T2 and A1; rotation 14 listing A1, A2 and A3, receipted by all 3 |
| keripy and `kerita` | accept rotation 13 on A's receipts and count neither couple, so `pdn-keri` checks the couples itself | not verified for an `rct` whose witness the event does not list | count every receipt `pdn-keri` counts |
| what else it costs | the couples stay with the event only because the platform's devices keep them, since no KERI validator counts them | a message apart from the event, which the store of KELs keeps and serves beside it, matched to rotation 13 by its SAID | 2 rotations, each signed by 2 parties with the user present, and between them witnesses of 2 operators, which DR-43 does not allow: DR-16 and DR-43 change |

### The rest belongs to this change's design

- The role statement's fields and encoding, and how it travels with the event that anchors it.
- The domain tags of the device id and of the role statement.
- The size limit of a KEL: ADR-0017 proposes 1 MB or 4,096 events, role statements counted (DR-13).
- Whether a device's key in the key set must be a P-256 key, which DR-2 asks of the hardware and which a validator sees only as a key type.
- How the KELs that `pdn-keri` drafts are held to keripy: through `kerita`'s oracle, which pins keripy, or through `kerita`'s own conformance alone.

## Out of Scope

- **KERI itself** — events, signatures, thresholds, key state, and receipts counted against the list an event sets are `kerita`'s.
- **ADR-0017's messages outside the KEL** — endpoint bindings, key state statements, stamps and fork notices — and records.
- **What a device does with KELs over time** — storing and serving them, the escrow and its shares for each identity and each sender (DR-4), witness time and freshness (DR-15), freezing an identity on duplicity and the proof of duplicity it acts on (DR-16).
- **Signing** — keys in hardware, the user's presence and the code a second party types (DR-2, DR-23, DR-29).
- **Operating conditions** — none of them reaches a library with no I/O, no clock and no state; they reach its callers.

## Capabilities

### New Capabilities

- `components/mee-pdn/pdn-keri/crate`: what the crate depends on and what it never does.
- `components/mee-pdn/pdn-keri/role-statement`: the role statement, its roles and indices, its digest seal, and the device id.
- `components/mee-pdn/pdn-keri/validation`: the rules over an establishment event, the rules before receipts, and the receipts of a change of witnesses.
- `components/mee-pdn/pdn-keri/rotations`: a rotation drafted from an act, and what a rotation changes.

### Modified Capabilities

None.

## Impact

- **`crates/pdn-keri`** (new), depending on `kerita` alone among the workspace's crates, with no crate of the workspace depending on it.
- **The workspace's `CLAUDE.md`** gains the crate in its list, with its own `CLAUDE.md` beside it.
