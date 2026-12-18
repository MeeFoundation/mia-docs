# Rotations

## Purpose

The events of an identity's [KEL](../../../../architecture/language/kel.md) that the crate drafts from an act of [ADR-0017](../../../../architecture/adr/0017-keri-identity-layer.md), so that every draft passes the crate's [validation](../validation/spec.md): the inception, a rotation, the [receipt](../../../../architecture/language/receipt.md) of a [witness](../../../../architecture/language/witness.md) attached to it, and what a second party reads of a rotation before it signs.

## Requirements

### Requirement: An inception is drafted for a first device
The crate SHALL draft an identity's inception from the first device's key, the digest of that device's next key, its [record key](../../../../architecture/language/record-key.md), the digests of the recovery keys, each with its kind, and the witnesses. The draft SHALL be an `icp` with the trait `EO`, the device's key as its one current key at weight 1, next keys under the weights of their roles, the witnesses with a majority as their threshold, and the digest seal of its [role statement](../../../../architecture/language/role-statement.md). The crate SHALL give the draft with its role statement and the text the first device signs.

**Example:** Alice creates her identity on her phone, with a paper sheet and Tellipod's 3 witnesses.

| the draft | value |
|---|---|
| current keys | phone key 0 at weight 1 |
| next keys | phone key 1 at 1, the paper at 1 |
| role statement | a device with the phone's record key, recovery by paper |
| witnesses | T1, T2 and T3, witness threshold 2 |
| to sign | the inception's text, by the phone |

#### Scenario: A drafted inception passes the rules before receipts
- **WHEN** the crate drafts an inception for a device with a paper sheet and 3 witnesses, and the device's signature is attached
- **THEN** the rules before receipts answer with the identity state at 0

#### Scenario: An inception with 2 witnesses is not drafted
- **WHEN** an inception is asked for with 2 witnesses
- **THEN** the crate refuses to draft it, under the rule on witnesses

### Requirement: A rotation is drafted from its signers and its acts
The crate SHALL draft a rotation from the previous identity state, its signers and its acts. A signer SHALL name the next-key digest it exposes, the key behind that digest, and the digest of its next key, or none when its entry leaves with the rotation. An act SHALL be one of: link a device, by the digest of its key and its record key; revoke a device, by its record key; replace a device's record key; add a recovery key of a kind, replace one, or drop one; set the external co-signer or drop it; change the witnesses, by those removed and those added. One rotation SHALL take several acts.

The draft's current keys SHALL be its signers' keys, in the order of the digests they expose, each at the weight the previous event committed for it. Its next keys SHALL keep the order of the previous event's: a signer's digest replaced in place, an entry that an act drops left out, every other commitment carried forward unchanged, and what the acts add at the end. The next keys SHALL carry the weights of their roles in the result, and the witness threshold SHALL be a majority of the list the rotation sets. The crate SHALL give the draft with its role statement and the text its signers sign.

The crate SHALL refuse as an input what `kerita` would refuse in the event: a change of witnesses that removes a witness the previous event does not list, adds one it lists, or names one twice; an inception that lists a witness twice; and a next key given where its Blake3-256 digest stands, as the digest of a signer's next key, of an inception, or of an act.

**Example:** Alice's rotation 2, which links a tablet, drafted from the state at rotation 1.

| input | value |
|---|---|
| signers | the phone: digest 0, phone key 2, the digest of phone key 3; the laptop: digest 2, laptop key 1, the digest of laptop key 2 |
| acts | link a device: the digest of tablet key 1, the tablet's record key |

| the draft | value |
|---|---|
| current keys | phone key 2 and laptop key 1, at 1/2 each |
| next keys | phone key 3 at 1/2, the paper at 1, laptop key 2 at 1/2, tablet key 1 at 1/2 |
| role statement | a device with the phone's record key, recovery by paper, a device with the laptop's, a device with the tablet's |

#### Scenario: A sole device links a second device alone
- **WHEN** a rotation is drafted from the state at an inception that commits to one device at weight 1, signed by that device, with the act of linking a second device
- **THEN** the draft lists the device's key as its one current key at weight 1 and commits to both devices at 1/2 each, and once signed and receipted it is accepted

#### Scenario: A revocation that leaves one device gives it weight 1
- **WHEN** a rotation is drafted from a state of 2 devices and no external co-signer, signed by both, with the act of revoking one of them
- **THEN** the draft commits to the remaining device at weight 1, and its role statement lists that device alone

#### Scenario: A device that does not sign keeps its commitment
- **WHEN** a rotation is drafted from a state of 3 devices, signed by 2 of them
- **THEN** the third device's next-key digest and its entry in the role statement are the previous event's

#### Scenario: A recovery rotation replaces the paper's key
- **WHEN** a rotation is drafted with the paper's key as its one signer, naming the digest of a new paper key, with the acts of revoking a lost device and linking a new one
- **THEN** the draft lists the paper's key as its one current key at weight 1, commits to the new paper key at 1 in the place of the old, and once signed and receipted it is accepted

#### Scenario: A change of operator is one rotation
- **WHEN** a rotation is drafted with the acts of changing all 3 witnesses, setting another external co-signer and replacing the recovery service's key
- **THEN** one draft holds all 3 changes, and once signed and receipted by a majority of each witness list it is accepted

#### Scenario: Signers short of the threshold are not drafted
- **WHEN** a rotation is asked for with one signer whose commitment carries 1/2
- **THEN** the crate refuses to draft it

#### Scenario: A draft that a rule refuses is not drafted
- **WHEN** a rotation is asked for with the act of linking a 33rd device
- **THEN** the crate refuses to draft it, under the rule on 32 devices

#### Scenario: A draft that kerita would refuse is not drafted
- **WHEN** a rotation is asked for with a change of witnesses that adds a witness the previous event lists, or an inception with a device's next key in place of its digest
- **THEN** the crate refuses to draft it as an input, where a change of witnesses that replaces 1 of 3 is drafted

### Requirement: A witness's receipt is attached in the form its list takes
Given an event's message, the witness list of the previous establishment event, a witness's AID and its signature over the event, the crate SHALL attach the receipt: as an indexed signature at the witness's index where the list the event sets holds the witness, and as a receipt couple, the witness's AID and its signature, where only the previous list holds it. The crate SHALL refuse an AID that neither list holds and a signature that does not verify under the AID.

**Example:** receipts of rotation 13 of Alice's KEL, which moves her from T1, T2 and T3 to A1, A2 and A3.

| the signature of | attached as |
|---|---|
| A1 | an indexed signature at index 0 |
| A3 | an indexed signature at index 2 |
| T2 | a receipt couple |
| W, which neither list holds | refused |

#### Scenario: A witness of the list the rotation sets gets an indexed signature
- **WHEN** the signature of a witness the rotation adds is attached
- **THEN** the message carries it as an indexed signature at that witness's index in the list the rotation sets, and no couple

#### Scenario: A removed witness gets a couple
- **WHEN** the signature of a witness the rotation removes is attached
- **THEN** the message carries it as a receipt couple under that witness's AID

#### Scenario: A witness of neither list is refused
- **WHEN** the signature of an AID that neither list holds is attached
- **THEN** the crate refuses it, and the message stays as it is

#### Scenario: A signature that does not verify is refused
- **WHEN** a listed witness's AID is given with another key's signature
- **THEN** the crate refuses it

### Requirement: The changes of a rotation are read from the rotation and the previous event
From a rotation, its role statement and the previous identity state, the crate SHALL give what the rotation changes: the devices linked and those revoked, each by its record key and its [device id](../../../../architecture/language/device-id.md); the devices that stay and whose next-key digest changed although their key did not sign; the witnesses added and those removed, and the witness threshold before and after; the external co-signer's next-key digest before and after, and whether its key signed; for each kind of recovery key, the next-key digests that left and those that came; and whether the rotation commits again to every recovery key, which SHALL hold when no recovery key's digest left. The crate SHALL read the changes of a rotation whether or not the rotation passes the rules. It SHALL refuse to read them for a rotation that does not follow the previous identity state — another AID, a prior other than the state's latest event, or a sequence number other than the next — and for a role statement the rotation does not anchor by its one digest seal.

**Example:** from the state at rotation 2 of Alice's KEL, 3 rotations her phone asks her laptop to sign.

| the rotation | devices | witnesses | recovery keys |
|---|---|---|---|
| links a watch | the watch linked | as before | none left, none came: committed to again |
| links a watch and replaces all 3 witnesses | the watch linked | T1, T2 and T3 removed, A1, A2 and A3 added | committed to again |
| links a watch and leaves the paper out | the watch linked | as before | recovery by paper: one left, none came: not committed to again |

The rotation that links a watch, given with a role statement it does not anchor, is refused; read against the state at rotation 3, where the paper revoked the tablet meanwhile, it is refused too, since it follows rotation 2.

#### Scenario: A linking reads as one device linked
- **WHEN** the changes of a rotation that links a device are read
- **THEN** they list that device's record key and device id as linked, and nothing else changed

#### Scenario: A second change beside the one named is read
- **WHEN** the changes of a rotation that links a device and replaces the witnesses are read
- **THEN** they list the device as linked and each witness removed and added

#### Scenario: A dropped recovery key is read
- **WHEN** the changes of a rotation that leaves the paper's digest out are read
- **THEN** they list the paper's digest as left, and say that the rotation does not commit again to every recovery key

#### Scenario: A role statement the rotation does not anchor is not read
- **WHEN** the changes of a rotation that links a device and adds the recovery service's key are read with a role statement that names a device in the service's place
- **THEN** the crate refuses to read them, and with the statement the rotation anchors it lists the service's key as come

#### Scenario: A rotation that does not follow the state is not read
- **WHEN** the changes of a rotation drafted from the state at rotation 2 are read against the state at rotation 3
- **THEN** the crate refuses to read them, and against the state at rotation 2 it lists the device the rotation links

#### Scenario: A commitment changed without its key's signature is read
- **WHEN** a rotation signed by 2 of 3 devices holds another next-key digest for the third, under the third's record key
- **THEN** the changes list the third device as one whose commitment changed although its key did not sign

### Requirement: The KELs the crate drafts are accepted by keripy
The crate's tests SHALL write the KELs they draft, signed and with their receipts attached, to a corpus the oracle of `kerita` folds in keripy at the commit it pins. keripy SHALL accept every message of those KELs, and the key state keripy reaches after each SHALL be the one `kerita` reaches. The committed corpus SHALL be the one the tests write, and a KEL of the corpus SHALL hold a rotation that removes a majority of the previous witnesses and carries their receipt couples.

**Example:** the corpus's KEL of Alice's identity, folded by `just keri-check`.

| message | keripy | `kerita` |
|---|---|---|
| the inception, with 2 receipts | accepted, key state at 0 | the same key state |
| rotation 1, which links the laptop | accepted, key state at 1 | the same key state |
| rotation 2, which replaces all 3 witnesses, with 2 indexed signatures and 2 couples | accepted on the indexed signatures, key state at 2 | the same key state |

#### Scenario: keripy accepts every drafted message
- **WHEN** the committed corpus of the crate's KELs is read
- **THEN** every message carries keripy's answer that it is accepted, and keripy's key state after it equals `kerita`'s

#### Scenario: The committed corpus is the one the tests write
- **WHEN** the tests draft their KELs again
- **THEN** the messages are byte for byte those of the committed corpus
