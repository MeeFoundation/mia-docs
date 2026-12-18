# Role statement

## Overview

A role statement is the data every establishment event of an identity's [KEL](kel.md) anchors by a [digest seal](digest-seal.md), which gives each next key of that event its role: a device, with the device's [record key](record-key.md), the external co-signer, recovery by paper or recovery by the service ([ADR-0017](../adr/0017-keri-identity-layer.md) DR-14). It is self-addressing: it carries its own digest, which the seal holds. The rules on a rotation's signers read their roles from the role statement of the previous establishment event, so a key cannot take a role in the rotation that uses it.

**Example:** Rotation 1 of Alice's KEL commits to phone key 2, the paper's key and laptop key 1, and anchors the role statement "a device with the phone's record key, recovery by paper, a device with the laptop's record key". When Bob's phone checks rotation 2, it gives the signatures of the phone's key and the laptop's key the weight of a device, 1/2 each.
