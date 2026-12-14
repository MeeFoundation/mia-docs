# Key event seal

## Overview

A key event seal is a seal that names an event of another [KEL](kel.md) by its [AID](aid.md), its sequence number and its SAID, written `{i, s, d}`. An event that carries it approves or endorses that event; KERI approves a delegated event this way, by a key event seal in an accepted event of the delegator's KEL. It differs from a [digest seal](digest-seal.md), which names data by its digest alone and approves nothing.

**Example:** Rotation 1 of Erin's KEL carries `{"i": "E-delegate", "s": "0", "d": "E-delegate"}`, and so approves the inception of the AID Erin delegates.
