# Device id

## Overview

A device id names one device within one identity: a digest over a domain tag, the identity's [AID](aid.md) and the device's [record key](record-key.md) ([ADR-0017](../adr/0017-keri-identity-layer.md) DR-6). Every rule about one device refers to it by its device id, and a device id's record key never changes: a new record key is a new device id. The digest covers the AID, so a record key copied into another identity's [role statement](role-statement.md) gives another device id there.

**Example:** The phone whose record key is `1AAJA9UKyCtNNVVySNlQ0ngkOn1tn89MeiLaAGxBP2K241eZ` has the device id `ENeot25mW2U71mAyEYOyw45Vb_-9ezJQA9pK6dCHxOcB` in the identity `ECwnGzGtUqz4qJOr4BI88AyFksDnp504hZ_IcVNcpoP5`, and `EOcZipEFwrvAnjbZIa2rJYnKqaTedq5OPQO7r3q8N8lS` in Mallory's identity, which lists the same key.
