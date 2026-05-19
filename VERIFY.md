# Verification instructions

This file walks an external auditor through verifying that the
bulletin in this directory is internally consistent and authorised by
a quorum of the participants, using only widely-audited open-source
tooling. No special privileges or vendor accounts are needed.

## Prerequisites

- A Rust toolchain at version 1.81 or newer (`rustup` recommended).
- `git` and a network connection to the canonical source.
- (Optional, step 4) The OpenTimestamps client.

## Step 1 — Clone the canonical source

Clone the main ZKAC v0 crate and the standalone verifier crate from
their canonical paths. (Exact remote URLs are published alongside the
release; the relative paths under the parent workspace are:)

```
# zkac-v0 main crate (source of write_snapshot)
#   research/fermis/communications/zkac-v0

# zkac-v0-verify standalone verifier crate (independent read+verify)
#   research/fermis/communications/zkac-v0-verify
```

## Step 2 — Build the standalone verifier

From inside the cloned `zkac-v0-verify` directory:

```
cargo build --release --bin zkac-v0-verify
```

## Step 3 — Run the verifier against this bulletin

From the directory containing this `VERIFY.md`:

```
/path/to/zkac-v0-verify/target/release/zkac-v0-verify .
```

Expected output on success (exit code 0):

```
VERIFIED: f6c78f475ae06bb760f89fcf5b1e411a09444d7745b320e21b695e58566403e5
```

The verifier runs four independent checks:

1. `version.txt` equals `ZKAC-v0` (trimmed of one trailing newline).
2. The SHA-256 hashchain replays from genesis (`e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855`)
   over the parsed `log.bin` entries and yields exactly `tail.hex`.
3. `SHA-256(protocol_text.txt) == protocol_text_hash.hex`.
4. For each log entry, the trailing 64 bytes are an Ed25519 / FROST
   aggregate signature over the preceding bytes, verifying under
   `group_pubkey.hex`.

Any non-zero exit means the bulletin failed at least one check; the
stderr line names the failing check.

## Step 4 — Verify the OpenTimestamps receipt

Install the OpenTimestamps client (e.g. `pip install opentimestamps-client`)
and run:

```
ots verify tail.hex.ots -f tail.hex
```

Expected behaviour: the client confirms the receipt has been
incorporated into a Bitcoin block, and prints the block height and
timestamp.

## Step 5 — Cross-check Bitcoin confirmation

Take the block height printed in step 4 and open any independent
Bitcoin block explorer (for example `https://mempool.space/block/<height>`
or `https://blockstream.info/block-height/<height>`). Confirm that
the block's Merkle root matches the OpenTimestamps proof and that
the block has at least six subsequent confirmations.

## Step 6 — Cross-check the MANIFEST.json digests

`MANIFEST.json` lists the SHA-256 of every file in this directory.
Recompute and compare:

```
shasum -a 256 *
```

Any mismatch invalidates the bulletin.
