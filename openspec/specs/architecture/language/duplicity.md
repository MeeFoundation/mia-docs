# Duplicity

## Overview

Duplicity is KERI's name for two different events at one position of one [KEL](kel.md), both validly signed, and KERI treats it as the mark of a compromised key. A validator keeps the event it accepted first; without superseding recovery, no event replaces an accepted one. Until the second event's signatures are checked against the key state at its position, the validator can call it only likely duplicitous, as keripy does: anyone can send an unsigned event to a taken position.

**Example:** Rotation 3 of an identity is accepted, and a rival rotation 3 that adds W-rival instead of witness 3 arrives later. The validator answers that the rival is likely duplicitous, and the key state stays the one rotation 3 set; once the rival's signatures verify under the keys rotation 2 committed to, the two rotations are duplicity.
