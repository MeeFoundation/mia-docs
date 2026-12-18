# Record key

## Overview

A record key is the key with which a device signs its records and its endpoint binding ([ADR-0017](../adr/0017-keri-identity-layer.md) DR-6). The identity's [role statement](role-statement.md) lists it in the device's entry, beside the device's key in the key set, which changes at every rotation the device signs while the record key stays. A device has a record key of its own for each identity it hosts, and a record key that a rotation dropped is listed by no later role statement.

**Example:** Alice's laptop signs rotation 2 of her KEL with laptop key 1 and is committed to by laptop key 2 from then on; its record key is the same in the role statements of rotations 1 and 2, and it signs the laptop's records in every pod.
