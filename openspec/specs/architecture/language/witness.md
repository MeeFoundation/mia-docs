# Witness

## Overview

A witness is a server that [receipts](receipt.md) an [AID](aid.md)'s events, signing for each one that it has seen it, and receipts only the first event it sees at each position. An establishment event lists the AID's witnesses and how many receipts make an event accepted; a rotation changes the list by cutting and adding witnesses, and its own receipts come from the list after those changes. A witness's prefix is its key, so a validator checks its receipt without asking it.

**Example:** Rotation 3 of an identity cuts witness 0 and adds witness 3 under witness threshold 2: the receipts of witnesses 1 and 3 make it accepted, and witness 0's alone does not.
