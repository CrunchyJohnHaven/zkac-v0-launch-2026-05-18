# ZKAC v0 launch bulletin — 2026-05-19T03:32:59 UTC

This repository is a hash-anchored snapshot of the first public launch of **ZKAC v0**, a threshold-cryptographic cooperative-with-safety protocol. A three-participant FROST 2-of-3 ceremony produced this bulletin and stamped its tail to the Bitcoin blockchain via OpenTimestamps. Anyone can clone this directory and verify the launch from scratch with a 320-line Rust program. No trust in the original code required.

> **TL;DR.** Three people jointly signed a public statement. The signature, the statement, and the log of how the signature was produced are in this directory. The whole thing is anchored to Bitcoin. The verifier you need to check it is open-source, 320 lines of Rust, depends on four well-audited libraries, and has zero connection to the original implementation.

## What this is

| Field | Value |
|---|---|
| Launch t = 0 (UTC) | `2026-05-19T03:32:59Z` |
| Participants | `koushik`, `koroush`, `john` |
| Threshold | 2 of 3 (FROST Schnorr over Ed25519; RFC 9591, 2024) |
| Group public key | `d13c7f7bea6d276c61390b66e304ce7017130601356be37847d3e9278ac951c2` |
| Bulletin tail digest | `f6c78f475ae06bb760f89fcf5b1e411a09444d7745b320e21b695e58566403e5` |
| Protocol text hash | `aa1c448ff9822d5c70cc7ada568590dd8161d62eba4d5b31d5108cffb79d4730` |
| Bitcoin tx (bob.btc) | `acd1f6858aa9ba9f029d8f16b2f070db96ae75774a0a709b61fce80ff9e364d9` |
| Bitcoin tx (alice.btc) | `9889c068b2c999c5563b00d4f05bc14e0ea733e5e7e578d7afa532788d6fc6bf` |

See [`BITCOIN_CONFIRMATION_PROGRESS.md`](./BITCOIN_CONFIRMATION_PROGRESS.md) for the live confirmation state.

## Verify it yourself in 60 seconds

```bash
# 1. Clone this bulletin.
git clone https://github.com/CrunchyJohnHaven/zkac-v0-launch-2026-05-18
cd zkac-v0-launch-2026-05-18

# 2. Clone the source.
git clone https://github.com/CrunchyJohnHaven/zkac-v0 ../zkac-v0

# 3. Build the standalone verifier (zero dependency on the main crate).
cd ../zkac-v0/zkac-v0-verify
cargo build --release --bin zkac-v0-verify

# 4. Run it against the bulletin.
./target/release/zkac-v0-verify ../../zkac-v0-launch-2026-05-18
# Expected output:
# VERIFIED: f6c78f475ae06bb760f89fcf5b1e411a09444d7745b320e21b695e58566403e5
```

The verifier checks:

1. The version string is `ZKAC-v0`.
2. The SHA-256 hashchain replays from `GENESIS_DIGEST = SHA-256(<empty>) = e3b0c44298fc...52b855` to the recorded `tail.hex`.
3. The recorded `protocol_text_hash.hex` matches `SHA-256(protocol_text.txt)` byte-for-byte.
4. The 64-byte FROST aggregate signature inside `log.bin` verifies as a standard RFC 8032 Ed25519 signature against the recorded group public key, signing the 128-byte launch entry that precedes it.

All four checks pass: the bulletin is internally consistent and authorised by a 2-of-3 threshold quorum of the named participants.

## Verify the Bitcoin anchor

```bash
ots verify tail.hex.ots -f tail.hex
```

On success: at least two of the four OpenTimestamps calendar pools resolve their attestations to confirmed Bitcoin blocks. Each block can be cross-checked on any public block explorer (e.g., `mempool.space`, `blockstream.info`).

## File layout

```
zkac-v0-launch-2026-05-18/
├── README.md                         # this file
├── MANIFEST.json                     # SHA-256 of every file in this dir
├── VERIFY.md                         # external-auditor walkthrough
├── LICENSE.md                        # CC0 1.0 for the bulletin content
├── ANNOUNCEMENT_TEMPLATE.md          # operator-facing announcement drafts
├── BITCOIN_CONFIRMATION_PROGRESS.md  # live Bitcoin confirmation state
├── version.txt                       # "ZKAC-v0\n"
├── log.bin                           # SHA-256 hashchain log
├── tail.hex                          # hex of trailing hashchain digest
├── tail.hex.ots                      # OpenTimestamps receipt
├── anchor_receipt.bin                # serialised AnchorReceipt struct
├── group_pubkey.hex                  # hex of FROST group public key
├── protocol_text.txt                 # verbatim agreed protocol text
├── protocol_text_hash.hex            # hex of SHA-256(protocol_text.txt)
└── ceremony.stdout                   # genesis binary stdout, archived
```

## What was signed

The agreed protocol text is in `protocol_text.txt`. The full string:

> ZKAC v0 cooperative-with-safety protocol; no coercion of non-participants; no surveillance of non-participants; verifiable behavior via accompanying zero-knowledge proofs; reversibility on threshold consensus; public auditability of all state transitions; no financial primitives in v0.

Six commitments. A protocol text. A bulletin. A ledger. That is the launch.

## Why this exists

ZKAC v0 is the working reference implementation of cooperative threshold-cryptographic governance derived from a Minimum-Threshold theorem: under a catastrophe-avoidance constraint, 2-of-3 is the unique minimum architecture for distributed verification. Three independent witnesses arrived at the same threshold value across two millennia: cultural intuition since year 30 CE (Matthew 18:20, "where two or three are gathered"), mathematical derivation in 2026, cryptographic engineering in 2024 (FROST RFC 9591).

The longer narrative — including a Foundations-of-Physics hypothesis the apparatus was built to test, three sealed pre-registrations that returned NULL or FALSIFYING on real data the night of the launch, and the 90-day post-launch measurement window that opens with this ceremony — is in the source repository: <https://github.com/CrunchyJohnHaven/zkac-v0>. Read `WHAT_WE_ARE_DOING_2026-05-18.md` for the 10-page brief.

## License

Bulletin content (this directory) is released under [Creative Commons CC0 1.0 Universal](LICENSE.md). The source code (linked above) is MIT or Apache-2.0 dual-licensed.

## Provenance

Genesis binary build: see `MANIFEST.json` for the SHA-256 of the `genesis` and `zkac-v0-verify` release binaries used to produce this bulletin. Independent reproduction requires building from the source repo at the same release tag.

No identity claims. No theology. No AI tool attribution. The cryptographic apparatus is the apparatus.

End.
