# Key state

## Overview

Key state is what an [AID](aid.md)'s [KEL](kel.md) says after its latest accepted event: the current keys and their threshold, the digests of the next keys and their threshold, the [witness](witness.md) list and its threshold, the configuration traits, and the delegator of a delegated AID. A validator reaches it by folding the KEL event by event, and the same events always fold to the same key state.

**Example:** After rotation 3 of an identity, its key state lists the laptop's and the phone's keys under the threshold `["1/2","1/2"]`, three next-key digests under `["1/2","1/2","1"]`, and witnesses 1, 2 and 3 under threshold 2.
