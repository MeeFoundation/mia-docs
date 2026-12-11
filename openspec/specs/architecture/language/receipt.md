# Receipt

## Overview

A receipt is a [witness](witness.md)'s signature over an event, attached to the event as an indexed signature into the witness list the event falls under, or carried as a receipt couple of the witness's prefix and its signature. An event of a witnessed [KEL](kel.md) is accepted once enough of its witnesses' receipts are attached.

**Example:** An identity's inception lists witnesses 0, 1 and 2 under witness threshold 2, and is accepted with the indexed signatures of witnesses 0 and 1 at indices 0 and 1 attached; with one of them alone, it waits for receipts.
