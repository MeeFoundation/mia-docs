# KERI rules crate

## Purpose

The rules [ADR-0017](../../../../architecture/adr/0017-keri-identity-layer.md) sets on top of KERI, as a crate of the workspace, `pdn-keri`: what it depends on and what it never does. KERI itself is [kerita](../../kerita/crate/spec.md)'s.

## Requirements

### Requirement: The crate depends on kerita alone among the workspace's crates
The product build of `pdn-keri` SHALL depend on no crate of the workspace but `kerita`, with `kerita-cesr` under it. It SHALL depend on no async runtime, no network or storage crate, and no crate that draws randomness or reads the clock. A check that `just check` runs SHALL fail on a dependency that breaks either rule.

#### Scenario: A workspace crate under it fails the check
- **WHEN** `pdn-types` is added to the crate's dependencies
- **THEN** the check fails and names it

#### Scenario: An async runtime under it fails the check
- **WHEN** `tokio` is added to the crate's dependencies
- **THEN** the check fails and names it

#### Scenario: The crate as it stands passes
- **WHEN** the check runs over the crate with `kerita` and `blake3` as its dependencies
- **THEN** it passes

### Requirement: The crate keeps no state and holds no secret key
Every function of the crate SHALL answer from its inputs alone: it SHALL read no file, open no connection, read no clock and draw no randomness. The crate SHALL hold no secret key and SHALL sign nothing: a draft SHALL come back with the bytes its signers sign, and its caller SHALL bring the signatures.

**Example:** Alice's phone drafts the rotation that links her laptop.

| step | the phone | the crate |
|---|---|---|
| 1 | gives the signers and the act | answers with the rotation, its role statement and the rotation's text |
| 2 | has its hardware sign the text, with Alice present | |
| 3 | attaches the signature to the rotation's message | |

#### Scenario: A draft carries no signature
- **WHEN** a rotation is drafted
- **THEN** the draft's message carries no signature, and the text it names is the text the signers' signatures verify over

#### Scenario: The same inputs give the same answer
- **WHEN** one KEL with its role statements is folded twice
- **THEN** both folds reach the same identity state

### Requirement: The crate builds for the mobile targets
The crate SHALL build for the mobile targets `rust-toolchain.toml` names, as `kerita` does.

#### Scenario: The mobile build includes the crate
- **WHEN** `just build-mobile` runs
- **THEN** it builds `pdn-keri` for each mobile target
