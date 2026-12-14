# Proposal: pdn-witness

## Why

[ADR-0017](../../specs/architecture/adr/0017-keri-identity-layer.md) makes KERI the identity layer, and every identity has at least 3 witnesses, a majority of which must receipt an event before devices accept it. The project writes the witness software itself, beside its KERI implementation. A witness receipts an identity's events, refusing a second event at a position it has already receipted, and it signs the key state statements that devices build stamps from, which decide which records of a revoked device stay accepted.

The witness is a server, and the KERI crate `kerita` is a library a phone embeds: synchronous, holding no key, keeping no state, touching no network. The witness needs everything that crate leaves out: a key of its own, durable state for each identity, a surface that devices reach, and key state statements, a message of ADR-0017's own outside KERI. Before it receipts an event, it also applies the rules ADR-0017 sets on top of KERI, which belong to `pdn-keri`. It is therefore a crate of its own, `pdn-witness`, over `kerita` and `pdn-keri`, and nothing of it enters `kerita`.

**Example:** what each crate does with rotation 9 of an identity, and with a device's request that carries a Merkle root.

| | `kerita` | `pdn-keri` | `pdn-witness` |
|---|---|---|---|
| rotation 9 against the identity's KEL | decides | | asks `kerita` |
| the roles, weights and thresholds of rotation 9, its witnesses and witness threshold, the limits on device entries and on the KEL's size | | decides | asks `pdn-keri`, and receipts nothing that fails |
| a rival rotation at position 9 | answers likely duplicitous | | refuses to receipt it, having receipted the first |
| the receipt of rotation 9 | verifies it attached to rotation 9, builds none | | signs rotation 9 with the witness's key and sends the receipt |
| the request with a Merkle root | | | signs a key state statement at position 9, the latest it receipted, with that root and the date |
| state | none | none | the identity's latest receipted position and the date of its last statement, durable, never restored backward |

## What Changes

A new crate, `crates/pdn-witness`, holding what ADR-0017 gives the witness:

- **Receipting** — an identity's event is receipted only once it is valid against the identity's KEL and passes every rule of ADR-0017's validator that applies before a receipt exists, and only the first event at each position; the receipt is durable before it leaves. The witness holds no event at a position where the identity's accepted KEL does not list it.
- **Key state statements** — a statement covers a domain tag, the identity's AID, the latest position the witness has receipted, the digest of the event at that position, the date it is signed, and the Merkle root the requesting device supplied, when it supplied one. No statement gives a position below an event the witness has already receipted, and none is dated earlier than the witness's previous statement for that identity.
- **Time** — the witness dates its statements from a clock it keeps accurate against several time sources, independent of each other and of the other witnesses' sources, and it signs no statement while those sources disagree.
- **State** — durable and linearizable for each identity: the witness handles each identity's requests in one single order, and never restores that state backward.
- **Load** — receipts never wait behind statements, and request rates are limited for each connection, never for each identity.
- **A change of witnesses** — the witness receipts a rotation that adds it. It receipts a rotation that removes it when it has receipted nothing at that position, and otherwise refuses it and returns the event it holds there. After its removal it keeps serving the identity's KEL up to that change.
- **One software for every operator** — an operator's witnesses and those a user hosts run the same crate. A deployment runs at least 3 witnesses, with separate keys, on separate machines, never restored from backups together.

## Not settled here

- **Whom the witness answers, and how.** Which requests carry a Merkle root, whether the witness answers a request that carries none, whether it serves an identity's KEL to devices of other identities, and over which transports devices reach it are open, and this change settles them before its design.
- **The rest belongs to this change's design:** what the witness stores its state in, how a restore from a backup is kept from setting it back, the form a statement takes on the wire, the receipt form it sends and its key type.

The receipt form decides what `kerita` gains. `kerita` verifies a receipt attached to the receipted event, as the witness's indexed signature or as a receipt couple, and reads an `rct`, but builds no receipt, since an event draft names no event to receipt. A receipt sent as an event of its own, `rct`, needs a function of `kerita` that builds it from the receipted event, with a vector of the crate's that keripy reads. A receipt sent as the witness's indexed signature attached to the receipted event needs nothing more of `kerita`. A receipt couple attached to the receipted event needs nothing more of `kerita` either, but a validator on keripy does not count it: keripy reads the couples attached to an event only once it accepts the event, so it holds back an event whose receipts are couples alone, and it counts the same couple only when it comes in an `rct`.

**Example:** witness 1 receipts rotation 9 of an identity.

| receipt form | what the witness sends | what `kerita` needs |
|---|---|---|
| an `rct` of its own | an `rct` naming rotation 9's AID, sequence number and SAID, with witness 1's signature | a function building that `rct` from rotation 9 |
| an indexed signature | rotation 9 with witness 1's indexed signature attached (`-L`) | nothing more |
| a receipt couple | rotation 9 with witness 1's prefix and signature attached as a couple (`-M`) | nothing more, though a validator on keripy holds rotation 9 back |

## Out of Scope

- **What devices do with statements** — when a device asks for one, the stamps it builds from them, publishing stamps into pods, the freshness of a copy of a KEL and the acceptance of a revoked device's records belong to the platform's crates over `kerita`, `pdn-keri` among them.
- **The rules ADR-0017 sets on top of KERI** — they are `pdn-keri`'s; the witness applies them through it.
- **The co-signer and the recovery service** — servers of their own.
- **KERI itself** — validation, the receipts attached to an event and the answer to a rival event are `kerita`'s.

## Impact

- **`crates/pdn-witness`** (new), depending on `kerita` and `pdn-keri`.
- **Operations:** the witnesses an operator runs, at least 3, and the documentation a user follows to host one.
