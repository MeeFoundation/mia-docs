# Design: pdn-keri

## Context

See proposal.md for why. The state this design starts from:

- **`kerita` holds KERI alone.** `KeyState::accept` takes an AID's key state and a message and answers with the next key state or a verdict that names what the event waits for. It hands its callers what the rules of [ADR-0017](../../../specs/architecture/adr/0017-keri-identity-layer.md) read: the slots that signed an event (`signers`), each with the prior next-key slot its signature exposed; the seals the event anchors; the witness list the event sets and its threshold; the event's text, as its signatures cover it; and the receipts attached to the message, indexed signatures and couples apart. It checks a controller's and a witness's event without receipts.
- **`kerita-cesr` holds the CESR primitives.** Its subset has what a role statement needs: the generic list group `-J`, tags of 1 to 11 characters, P-256 keys under `1AAJ` and Blake3-256 digests under `E`. `kerita` re-exports its `primitive` and `signature` modules.
- **The platform derives its identifiers with Blake3 in its key derivation mode**, under a context string of the form `pdn/pod-id/v1` (`identity_key.rs` of `data-layer`).
- **The oracle folds a crate's KELs by directory.** `oracle.py fold <dir>` reads `<dir>/kels.jsonl`, gives each message to keripy at the commit `KERIPY_PIN` names and records keripy's answer and key state beside it. `scripts/keri-oracle.sh` runs it over `kerita`'s directory.
- **No identity exists.** Nothing consumes `kerita` yet, so every form this design fixes is new.

## Goals / Non-Goals

**Goals:**

- A validator every device and every witness embeds, which refuses each rotation ADR-0017 exists to refuse, by a refusal that names the rule.
- Drafts that pass that validator by construction, so that linking, revocation and the other acts are written once.
- Forms that stay as they are once an identity exists: the role statement's bytes, the device id's derivation, the rule set.

**Non-Goals:**

- Anything a device does over time: storing KELs, the escrow, witness time, freshness, freezing an identity on duplicity.
- Telling a key held in hardware from a key held in a file. A validator sees a key's type.
- Speed. A KEL is at most 1,048,576 bytes.

## Decisions

### D1. A pure core over `kerita`, which re-exports the count codes

The crate is a set of functions from an identity state and an establishment event to the next identity state or a verdict, beside functions that draft an event from an act. It reads no file, opens no connection, reads no clock, draws no randomness and holds no secret key: a draft comes back with the bytes to sign, and the caller brings the signatures. Among the workspace's crates it depends on `kerita` alone, and `kerita` re-exports `kerita-cesr`'s `count` module beside `primitive` and `signature`, since the role statement is a group of primitives under a count code. Outside the workspace it depends on `blake3`, for the role statement's SAID and the device id. `scripts/check-keri-graph.sh` holds its product build to the same list `kerita`'s is held to.

**Example:** Bob's phone is given rotation 2 of Alice's KEL, which links a tablet.

| step | the node | `kerita` | `pdn-keri` |
|---|---|---|---|
| 1 | gives rotation 2 with its role statement and Alice's identity state at 1 | checks position, signatures and both key thresholds | checks the rules of ADR-0017 over the event and its role statement |
| 2 | | counts the receipts of the list rotation 2 sets | counts the receipts of the list rotation 1 set |
| 3 | stores rotation 2 with its role statement and receipts | | answers with Alice's identity state at 2 |

**Rejected alternatives:**

- A dependency on `kerita-cesr` beside `kerita`
  - **Cons:** 2 crates of the workspace under the crate where one serves, and 2 paths to one type.
- A group reader of its own in the crate
  - **Cons:** a second reader of CESR count codes, checked against keripy by nothing.

### D2. The role statement is a generic list group: a domain tag, a SAID, one entry for each next-key digest

A role statement is CESR in the text domain, under genus 2.00: one generic list group, `-J`, that holds, in this order, the domain tag, the statement's SAID, and one entry for each next-key digest of the event that anchors it, in the order of those digests. The domain tag is the 11-character tag `pdn_role_v1`, written `Zpdn_role_v1`. The SAID is a Blake3-256 digest under `E`, taken over the statement's text with the SAID's 44 characters replaced by `#`, as KERI computes an event's. An entry is a 3-character tag that names the role, and a device's entry holds the device's record key after it, a P-256 key under `1AAJ`:

| role | entry |
|---|---|
| device | `Xdev`, then the record key |
| external co-signer | `Xcos` |
| recovery by paper | `Xpap` |
| recovery by the service | `Xsvc` |

Entry `i` gives the role of next-key digest `i`, so a statement has no index to get wrong and gives every digest a role. The reader refuses a statement that is not canonical: another group or tag, a SAID that is not the statement's own, a role tag outside the table, a device's entry without a P-256 key under `1AAJ`, text after the group's end, and a group larger than the limit its caller names, checked before the group is read.

**Example:** the role statement of Alice's rotation 1, whose next keys are phone key 2, the paper and laptop key 1: a rotation keeps the previous order and adds at the end (D8).

```
-JAp                                                   generic list group, 41 quadlets
Zpdn_role_v1                                           the domain tag
ENnZKmq5MItG6GAUPIuwS3FW6N_Ac2IsA9tv9drTtHHf           the SAID
Xdev1AAJA9UKyCtNNVVySNlQ0ngkOn1tn89MeiLaAGxBP2K241eZ   next key 0: a device, the phone's record key
Xpap                                                   next key 1: recovery by paper
Xdev1AAJA-pPXwgueGo_sK6wa6NvBabIWRcXaw_Exki73dZladzv   next key 2: a device, the laptop's record key
```

The statement is 168 bytes: 60 for its frame, 52 for each device and 4 for each other key.

**Rejected alternatives:**

- A JSON document with a `d` field, as ACDC writes self-addressing data
  - **Cons:** a second serialization and its parser in a crate that reads CESR alone; `kerita` refuses a JSON body.
- Entries that carry the index of their digest
  - **Cons:** a statement can then skip a digest or name one twice, and each is one more refusal.
- A list of its own for each entry
  - **Cons:** 4 bytes more for each key, for a boundary the role tag already gives.
- A fixed body under a protocol code of the platform's, as a KERI message has
  - **Cons:** it claims a protocol code that no CESR table holds.

### D3. An establishment event anchors its role statement and nothing else, and the statement follows the event's message

An establishment event of an identity anchors exactly one seal, the digest seal of its role statement: the seal's digest is the statement's SAID, and the statement holds as many entries as the event has next-key digests. The crate takes the two together, as an establishment: the event's message, with its signatures and receipts, and the role statement. In text, the statement follows the message, so a KEL with its role statements is one stream of establishments, and the crate reads one establishment from the start of such a stream and says how many bytes it took. It reads the statement under the largest size a statement of the event's next keys reaches, 14 quadlets and 13 more for each next-key digest, so that a statement is never refused for its size where its event is read, and a statement swollen past its event is refused before it is read. A store or a peer that holds the stream holds everything the validator asks for.

**Example:** rotation 1 of Alice's KEL, as Bob's phone is given it.

```
-F<count>0OKERICAACAAXrot…                         the rotation: 436 bytes of body
-K<count>…                                         the phone's indexed signature
-L<count>…                                         2 witnesses' indexed signatures
-JApZpdn_role_v1E…                                 the role statement, 168 bytes
```

**Rejected alternatives:**

- Other seals beside the role statement's, which the validator leaves alone
  - **Cons:** which seal is the statement's then needs a rule of its own, and a KEL grows with anchors no rule reads; ADR-0017 anchors nothing else in an identity's KEL (DR-8, DR-13).
- The statement and the message as 2 inputs with no text of the pair
  - **Cons:** every store and every transport then frames the pair in its own way.

### D4. The device id is Blake3 in its key derivation mode over the AID and the record key

A device id is the 32 bytes of Blake3 in its key derivation mode, under the context `pdn/device-id/v1`, over the identity's AID followed by the device's record key, each as its CESR text: 44 characters and 48. Both texts have a fixed length, so the two never run into each other, and each carries its code, so a key of another type is another device id. The crate hands the device id out as a Blake3-256 digest under `E`.

**Example:** the device id of a phone whose record key is `1AAJA9UKyCtNNVVySNlQ0ngkOn1tn89MeiLaAGxBP2K241eZ`, in the identity `ECwnGzGtUqz4qJOr4BI88AyFksDnp504hZ_IcVNcpoP5`.

```
context:   pdn/device-id/v1
input:     ECwnGzGtUqz4qJOr4BI88AyFksDnp504hZ_IcVNcpoP51AAJA9UKyCtNNVVySNlQ0ngkOn1tn89MeiLaAGxBP2K241eZ
output:    32 bytes, written ENeot25mW2U71mAyEYOyw45Vb_-9ezJQA9pK6dCHxOcB
```

Mallory, who lists the same record key in her own identity `ELC0iFt9x953Wt9qSWmn_YnHPvVJtq7LV7olAjtIqm9e`, gets `EOcZipEFwrvAnjbZIa2rJYnKqaTedq5OPQO7r3q8N8lS`, since her AID differs (DR-6).

**Rejected alternatives:**

- A plain Blake3 digest of a tag, the AID and the key
  - **Cons:** the platform's other identifiers use the key derivation mode, which keeps a context apart from any input.
- The raw bytes of the key and of the AID as input
  - **Cons:** the codes drop out, so a key's type is no part of the device id.

### D5. An identity state, 2 ways to ask, and a refusal before a wait

The crate folds a KEL into an identity state: `kerita`'s key state after the latest accepted event, that event's role statement, the record keys that rotations dropped, and the bytes the size limit has counted. It answers 2 questions about an establishment that follows a state, or incepts an identity when there is none. The first applies every rule that reads no receipt, and its answer is the state the event reaches once receipted: a witness asks it before it receipts, and a signer asks it of a draft. The second applies the receipt rules too, and a device asks it of an event another node gave it.

Either way the crate first has `kerita` check the event as a witness's, which reads no receipt, and then applies its own rules over the result. Only then does the second question have `kerita` count the receipts of the list the event sets, and count those of the previous list itself. So an event that breaks a rule is refused, whatever receipts it lacks, and no caller keeps it waiting. A verdict is `kerita`'s own, passed on as it is, or one of 2 of the crate's: the event waits for receipts of the previous witnesses, or it is refused under a rule the verdict names.

**Example:** rotation 2 of Alice's KEL, in 3 forms, given to Bob's phone with no receipt attached.

| rotation 2 | the rules before receipts | every rule |
|---|---|---|
| links a tablet | Alice's identity state at 2 | waits for receipts |
| the same, with the paper committed at 1/2 | refused: a weight other than its role's | refused: a weight other than its role's |
| the same, signed by the phone alone | waits for signatures | waits for signatures |

**Rejected alternatives:**

- One question, with `kerita`'s 3 kinds of validator
  - **Cons:** the kind that names the event's creator accepts an event without receipts, where ADR-0017 accepts none before a majority of the witnesses receipts it (DR-15).
- The rules applied once `kerita` has counted the receipts
  - **Cons:** a rotation that lowers the paper's weight and carries no receipt waits for receipts in its caller's escrow, where it holds a part of the sender's share (DR-4).

### D6. The rules over an establishment event

Each rule has a refusal of its own. The rules read the event, its role statement, the signers `kerita` verified, and the previous identity state.

- **The shape of the KEL.** The inception is an `icp` with the trait `EO`, under an AID that is its own SAID, and every later event is a `rot`: a `dip` and a `drt` are refused. The inception has one current key, at weight 1.
- **The role statement.** The event anchors exactly one seal, a digest seal that holds the SAID of the statement given with it, and the statement holds one entry for each next-key digest (D3). A statement lists at most 32 devices, no record key twice, and no record key that an earlier statement of the KEL listed and a later one left out. It lists at most one external co-signer.
- **Thresholds and weights.** The threshold of the current keys and that of the next keys are each one clause of fractional weights. A next key carries the weight of its role: 1 for a recovery key, 1/2 for the external co-signer, and for a device 1/2, or 1 where the statement lists that device alone and no external co-signer.
- **Signers.** Every current key of a rotation signs it and exposes a next-key digest of the previous establishment event, and it carries the weight that event committed at that digest. A rotation that lacks the signature of one of its current keys waits for signatures, and a current key under no commitment is refused, though KERI takes one. A signature that exposes no digest, for its code or its index into the previous next keys, is no signature of a key under a commitment, as `kerita` counts none toward the previous next threshold: the rotation waits for that key's signature, so that the verdict on one event does not turn on how a signature was encoded.
- **Roles that stay.** A next-key digest that the previous establishment event also holds keeps the role the previous statement gave it.
- **Key types.** A current key that exposes a device's digest, and the inception's current key, are P-256 keys under `1AAJ`. A record key is one by the statement's form (D2).
- **Witnesses.** The list the event sets holds at least 3 witnesses, each under a non-transferable code, `B` or `1AAI`, and the event's witness threshold is a majority of that list: more than half.
- **The size limit.** The texts of the KEL's events and of their role statements, this event's among them, sum to at most 1,048,576 bytes.

A rotation changes the commitment of a device that did not sign it without breaking a rule: DR-9 lists no such rule for validators, the drafts carry such a commitment forward (D8), and a second party sees the change named (D10).

**Example:** rotation 2 of Alice's KEL links a tablet, signed by phone key 2 and laptop key 1, each committed at 1/2; each row changes one field of it.

| rotation 2 | refused under |
|---|---|
| as drafted | accepted |
| the paper committed at 1/2 | a weight other than its role's |
| the threshold of the current keys the count `2` | a threshold that is no single clause of fractional weights |
| the paper's digest under the role of a device | a role changed |
| a 33rd device listed | more than 32 devices |
| the tablet's record key the laptop's | a record key listed twice |
| a second seal anchored | a seal beside the role statement's |
| a current key that no commitment holds, beside the signers | a current key under no commitment |
| 1 of Alice's 3 witnesses cut and none added | fewer than 3 witnesses |
| a witness added under the code `D` | a witness under a transferable code |

**Rejected alternatives:**

- A rule that a device which stays and does not sign keeps its commitment (DR-12)
  - **Pros:** 2 parties cannot move a third device's slot to a key of their own.
  - **Cons:** 2 parties already revoke that device and link another; DR-9 names the validators' rules and this is none of them, and a rule added here is one more that no later change can take back.
- A limit on the number of recovery keys
  - **Cons:** ADR-0017 states none, and the size limit bounds the event.

### D7. The previous witnesses' receipts are counted from both forms, each witness once

The proposal sets the rule. To count, the crate takes the indexed signatures that verify into the list the rotation sets, and the receipt couples whose AID the previous list or the list the rotation sets holds and whose signature verifies under that AID as a key. It counts each witness once, and the rotation is accepted once the witnesses counted hold a majority of the previous list, which is the witness threshold of the previous establishment event. A couple under an AID that neither list holds is not verified. A rotation that leaves the witnesses as they are has one list under one majority, and `kerita`'s count answers for both: the crate verifies none of its receipts again.

**Example:** rotation 13 of Alice's KEL, from T1, T2 and T3 to A1, A2 and A3, comes with A1's and A2's indexed signatures, T1's couple twice, T2's couple under a signature that does not verify, and 1,000 couples under AIDs no list holds.

| what is attached | verified | counted toward the previous list |
|---|---|---|
| A1's and A2's indexed signatures | 2 | none: the previous list holds neither |
| T1's couple, twice | once, the first that verifies | T1 |
| T2's couple | 1, and it fails | none |
| 1,000 couples of other AIDs | none | none |

The rotation waits for receipts of the previous witnesses: T1 alone of 3.

**Rejected alternatives:**

- Every attached couple verified, and the count taken afterwards
  - **Cons:** a modified node attaches as many couples as the reader's limit takes, and each costs a signature check.

### D8. An inception and a rotation are drafted from signers and acts

A draft is an event with its role statement, built so that it passes the rules of D6. The inception is drafted from the first device's key and its next-key digest, its record key, the recovery keys' digests and the witnesses: one current key at weight 1, the trait `EO`, and next keys under their roles' weights. A rotation is drafted from the previous identity state, its signers and its acts. A signer names the next-key digest it exposes, the key behind it, and the digest of its next key, or none when its entry leaves with the rotation. An act is one of: link a device, revoke a device, replace a device's record key, add, replace or drop a recovery key, set or drop the external co-signer, and change the witnesses. One rotation takes several acts, as a change of operator does (DR-43).

The draft's current keys are its signers, in the order of the digests they expose, each at the weight the previous event committed for it (DR-11). Its next keys keep the previous order: a signer's digest is replaced in place, an entry that an act drops leaves, every other commitment is carried forward unchanged (DR-12), and what the acts add follows at the end. The weights follow the roles of the result. A draft that the rules would refuse is refused by the drafting, under the same rule. An input that `kerita` would refuse in the event is refused as an input: a change of witnesses that removes a witness the previous event does not list, adds one it lists, or names one twice; an inception that lists a witness twice; and a next key given where its Blake3-256 digest stands, the only digest a signature can expose.

**Example:** Alice's rotation 2, which links a tablet (ADR-0017 DR-11), drafted from the state at rotation 1.

| input | value |
|---|---|
| signers | the phone: digest 0, phone key 2, the digest of phone key 3; the laptop: digest 2, laptop key 1, the digest of laptop key 2 |
| acts | link a device: the digest of tablet key 1, the tablet's record key |

| the draft | value |
|---|---|
| current keys | phone key 2 and laptop key 1, at 1/2 each |
| next keys | phone key 3 at 1/2, the paper at 1, laptop key 2 at 1/2, tablet key 1 at 1/2 |
| role statement | a device with the phone's record key, recovery by paper, a device with the laptop's, a device with the tablet's |
| to sign | the rotation's text, by the phone and by the laptop |

**Rejected alternatives:**

- One drafting function for each act
  - **Cons:** a change of operator changes the witnesses, the external co-signer and the recovery service's key in one rotation (DR-43).
- A signer the crate calls for a signature
  - **Cons:** a hardware key asks for the user's presence and may refuse (DR-23); `kerita` hands out bytes for the same reason.

### D9. A witness's receipt is attached by the crate, in the form its list takes

Given a rotation's message, the previous witness list, a witness's AID and its signature over the rotation, the crate attaches the receipt: as an indexed signature at the witness's index where the list the rotation sets holds it, and as a receipt couple where only the previous list holds it. A witness that both lists hold gets the indexed signature, which counts toward both. An AID in neither list is refused, and so is a signature that does not verify. For an inception the same function takes no previous list.

**Example:** receipts of rotation 13, which moves Alice from T1, T2 and T3 to A1, A2 and A3.

| the signature of | attached as |
|---|---|
| A1 | an indexed signature at index 0 |
| A3 | an indexed signature at index 2 |
| T2 | a receipt couple: T2's AID and the signature |
| W, which neither list holds | refused |

**Rejected alternatives:**

- A couple for every witness, as each hands its receipt over
  - **Cons:** keripy holds back an event its listed witnesses receipt by couples alone.

### D10. What a rotation changes is a value read from 2 establishment events

The crate reads the changes of a rotation from the rotation, its role statement and the previous identity state, and from nothing the asking device says (DR-29). The value lists: the devices linked and those revoked, each by its record key and device id; the devices that stay and whose commitment changed although their key did not sign; the witnesses added and removed, and the 2 thresholds; the external co-signer's commitment before and after, and whether its key signed; for each kind of recovery key, the commitments that left and those that came; and whether the rotation commits again to every recovery key, which holds when no recovery commitment left. A replacement of a record key reads as one device revoked and one linked. The crate reads the changes only of a pair it can vouch for: a rotation that follows the given state, under the same AID with the state's latest event as its prior and the next sequence number, and a role statement the rotation anchors by its one digest seal. A pair the asking device put together otherwise is refused, so that a prompt never names the changes of another statement or against another position.

**Example:** from the state at rotation 2, Alice's phone asks her laptop to sign a rotation that links a watch and also replaces her witnesses.

| the changes | value |
|---|---|
| devices linked | the watch's record key and device id |
| devices revoked | none |
| witnesses | T1, T2 and T3 removed; A1, A2 and A3 added; threshold 2 before and after |
| external co-signer | none before, none after |
| recovery keys | none left, none came: every recovery key is committed to again |

The laptop's prompt names both changes; Alice chose the linking alone, and the laptop signs nothing (DR-29).

**Rejected alternatives:**

- A list of acts, the inverse of D8
  - **Cons:** one difference fits several acts, as a recovery key replaced fits one dropped and one added; the second party names what changed, and its user knows what she chose.

### D11. The crate's KELs are folded by `kerita`'s oracle, and the oracle states what keripy does with a cut witness's couple

The crate's tests draft KELs with keys from fixed seeds, sign them, attach their receipts through D9, and write the messages to `tests/corpus/crate/kels.jsonl` of the crate, in the form `kerita` writes its own. `oracle.py fold` takes a directory, so `scripts/keri-oracle.sh` folds that directory beside `kerita`'s, and keripy's answer and key state are recorded beside each message. A test of the crate holds that keripy accepts every message and that its key state is the one `kerita` reaches. The role statements stay out of the file: keripy reads the seal and nothing behind it. Nothing of the platform enters `crates/kerita`: the script that names both crates is the workspace's.

What keripy does with a removed witness's couple once it accepts the rotation is KERI's, so `kerita`'s oracle states it, over rotation 3 of its corpus's identity KEL: keripy holds 2 indexed signatures of witnesses for that rotation, and the message it replays for the rotation carries the cut witness's couple. An oracle test that fails is listed in the corpus's `FAILED`, which `just keri-check` compares.

**Example:** `just keri-check` over a pin of keripy that stops keeping a cut witness's couple.

| step | outcome |
|---|---|
| the corpora are regenerated | `tests/corpus/keripy/FAILED` of `kerita` gains the oracle test on the replayed rotation 3 |
| the crates' KELs are folded | every message of `pdn-keri`'s `kels.jsonl` is still accepted |
| the comparison with the corpora that stood | fails, naming `FAILED` |

**Rejected alternatives:**

- Generators of the crate's KELs in Python, inside `crates/kerita/oracle`
  - **Cons:** `kerita`'s tree would name the platform's roles; a KEL written by keripy does not show that the crate's drafts pass keripy.
- An image of its own for the crate
  - **Cons:** a second pin of keripy to move with the first.

### D12. Each accepted case stands beside a refused one, and the reader is tested on arbitrary bytes

A test of a rule gives a draft that is accepted and the same draft with one field changed that is refused under that rule, in one place, so that a rule that stops refusing turns a test red. The negative vectors DR-9 asks for are among them: a rotation that lowers the paper's weight, raises the threshold, relabels a role, lists a dropped record key, lists one record key in 2 entries, lists 33 devices, or signs for the recovery slot with a device's signature, which `kerita` refuses. The role statement's reader takes bytes from other nodes, so a property test gives it arbitrary bytes and statements with one character changed: it answers with a statement that writes back to the same bytes, or with a refusal, and never reads past the limit its caller names.

**Example:** the test of the size limit.

| the KEL | the last rotation |
|---|---|
| events and role statements of 1,048,576 bytes in sum | accepted |
| the same, its last rotation committing to one more key | refused: over the size limit |

## ADR-0017 as it stands

This change does not edit ADR-0017 and contradicts none of its decisions. Where the ADR leaves a point open, or a rule of this change goes beyond its wording, it is recorded here for the ADR's own revision.

- **DR-13 leaves the size limit's value to verify.** It is 1,048,576 bytes over the texts of events and role statements, with no limit on the number of events (proposal). The crate's tests measure a KEL with its role statements, as DR-13 asks.
- **DR-16 leaves the form of the old witnesses' receipts to verify.** It is a receipt couple attached to the rotation, and `kerita`'s corpus holds the vector (proposal).
- **DR-9 asks for negative vectors.** They are tests of this change (D12).
- **The ADR names no form for a witness's AID.** It describes a witness as one key that never changes, and this change refuses a witness under a transferable code (proposal). The section on departures from KERI gains this rule among the rules on top of conformant events.
- **The ADR states that every establishment event anchors a role statement, and not that it anchors nothing else.** This change refuses a second seal (D3).
- **DR-2 makes a device's keys P-256 keys.** This change holds validators to the key's type, which is all of DR-2 a validator sees.
- **DR-12 reads as a rule for every rotation.** Validators do not refuse a rotation that changes the commitment of a device that did not sign: the drafts keep DR-12, and a second party sees the change (D6, D10).
- **DR-11 and DR-26 call the AID the digest of the inception.** Validators refuse an inception under another prefix (D6).
- **DR-11 and DR-6 describe the inception's next keys by example.** Validators hold the inception to one current key at weight 1 and to the general rules, and to no number of devices among its next keys.

## Operating conditions

Two conditions change the crate's outcome, and the specs carry both. **An unstable connection** brings an event before its receipts, or before the event it follows: the verdicts of D5 name what the event waits for, and the caller gives it again. **A modified node** sends an event that breaks a rule, a role statement built to exhaust its reader, or receipts by the thousand: the event is refused before any wait (D5), the reader bounds the group before it reads (D2), and a couple under an AID no list holds costs no signature check (D7).

**A restart** reaches the crate as a fold of a stored KEL with its role statements, which reaches the same identity state. The other conditions do not reach a crate that keeps no state and touches no disk, network or clock: several identities on one node, one device or several, a device linking at any moment, a full disk, clocks, and a moving membership. They reach its callers.

## Risks / Trade-offs

- **Every form here is fixed by the first identity.** The role statement's bytes, the device id's derivation and each rule decide which KELs are valid, and a rule made stricter later makes a KEL that broke it invalid. → The rules are those ADR-0017 states, each with a refusal and a test of its own; the 2 that go beyond its wording are listed above.
- **A refusal of a second seal closes the identity's KEL to any later anchor.** → ADR-0017 anchors nothing else there (DR-8, DR-13); a change that needs an anchor changes this rule and the ADR together.
- **keripy's KERI 2.00 is a development line.** → The crate's KELs are folded at the pin every night, with `kerita`'s (D11).
- **The oracle's statement on a cut witness's couple reads keripy's database.** → It is an oracle test, so a keripy that moves the tables fails it by name instead of passing in silence.
- **A validator cannot see where a key is held.** → Holding a device's keys in hardware stays the rule of the device that creates them (DR-2); the crate's rule on key types is named for what it checks.
- **The count of a rotation's signers is `kerita`'s.** A change to what `kerita` reports as a signer changes which rotations pass the rule on current keys. → The rule's tests give a rotation with a current key under no commitment, which `kerita` accepts and the crate refuses.

## Migration Plan

None: the crate is new and nothing consumes it.
