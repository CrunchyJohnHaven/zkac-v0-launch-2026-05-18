# ZKAC v0 launch bulletin — 2026-05-18

This repository contains the public launch bulletin for the ZKAC v0
cooperative-with-safety protocol. It is a snapshot of the genesis state
of a three-participant threshold-signed append-only log: the protocol
text, the participant group public key, the hashchain log, and the
log's tail digest. Any third party can clone this directory, build the
standalone verifier crate, and confirm the bulletin is internally
consistent and authorised by a quorum of the three participants.

## Participants

- `alice`
- `bob`
- `carol`

Participant labels are arbitrary identifiers chosen at ceremony time;
they do not denote roles or authority outside this log.

## Recorded digests

- **Tail digest** (`tail.hex`): `f6c78f475ae06bb760f89fcf5b1e411a09444d7745b320e21b695e58566403e5`
- **Group public key** (`group_pubkey.hex`): `d13c7f7bea6d276c61390b66e304ce7017130601356be37847d3e9278ac951c2`
- **Protocol text hash** (`protocol_text_hash.hex`): `aa1c448ff9822d5c70cc7ada568590dd8161d62eba4d5b31d5108cffb79d4730`

The genesis digest (start of the SHA-256 hashchain) is `e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855`,
i.e. `SHA-256(<empty>)`. Any third party can recompute it.

## OpenTimestamps verification

An OpenTimestamps receipt (`tail.hex.ots`) attests the tail digest
to the Bitcoin blockchain. Verify with:

```
ots verify tail.hex.ots -f tail.hex
```

On success the receipt resolves to a confirmed Bitcoin block; the
block height and timestamp can be cross-checked against any public
Bitcoin explorer.

## Third-party verification

Build the standalone verifier from its canonical source and run it
against this directory:

```
zkac-v0-verify .
```

On success: exit 0 and stdout prints `VERIFIED: <tail_hex>` matching the
tail digest above. Full build and verify instructions are in
[`VERIFY.md`](VERIFY.md).

## Canonical source links

- ZKAC v0 reference crate: `research/fermis/communications/zkac-v0`
- Standalone verifier crate: `research/fermis/communications/zkac-v0-verify`
- Protocol specification: `research/fermis/communications/PROTOCOL_V0.md`

## License

The bulletin content in this repository is published under CC0 1.0
Universal (public domain dedication). See [`LICENSE.md`](LICENSE.md).
The verifier and main crate are independently licensed under MIT or
Apache-2.0 at the user's option; their license terms are not affected
by this bulletin's CC0 dedication.
