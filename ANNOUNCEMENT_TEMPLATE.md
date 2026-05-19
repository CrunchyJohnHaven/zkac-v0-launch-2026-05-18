# Announcement template

Operator fills in the bracketed placeholders below before posting.
Character counts are computed at publish time and shown in the section
headers. The tweet must stay at 280 characters or fewer.

## Tweet draft (222 chars)

```
ZKAC v0 launch bulletin published (2026-05-18). Three-participant cooperative-with-safety protocol; FROST-signed append-only log; tail f6c78f475ae06bb7…. Verify with the standalone Rust verifier. Repo: <FILL IN PUBLIC URL>
```

## Hacker News post (105 char title; 964 char body)

### Title

```
Show HN: ZKAC v0 launch bulletin (2026-05-18) — cooperative-with-safety protocol with public verification
```

### Body

```
ZKAC v0 is a small protocol for three-participant cooperative
agreement with built-in safety constraints: no coercion of
non-participants, no surveillance of non-participants, verifiable
behavior via zero-knowledge proofs (post-v0), reversibility on
threshold consensus, public auditability, and no financial primitives
in v0.

This bulletin is the genesis state of a single launch run:

- launch date: 2026-05-18
- tail digest: f6c78f475ae06bb760f89fcf5b1e411a09444d7745b320e21b695e58566403e5
- threshold: 2-of-3 FROST over Ed25519 (RFC 9591)
- log: SHA-256 hashchain from SHA-256(<empty>)

Anyone can clone the standalone Rust verifier crate (zero dependencies
on the main implementation) and run it against this directory to
confirm the bulletin is internally consistent and authorised by a
quorum. The verifier is roughly 300 lines, readable top-to-bottom.

Repo: <FILL IN PUBLIC URL>
Protocol text: see protocol_text.txt in the repo.
Verifier: see VERIFY.md.

```

## Blog post draft (1700 chars)

# ZKAC v0 launch bulletin — 2026-05-18

## What we shipped

A first public launch bulletin for the ZKAC v0 cooperative-with-safety
protocol. Three named participants. A 2-of-3 FROST threshold signature
over an Ed25519 group public key. A SHA-256 hashchain log starting at
`SHA-256(<empty>)` and terminating in a 32-byte tail digest. A protocol
text whose hash is committed in the bulletin. All published under
CC0 1.0.

## Why this is a thing

Most cooperative-style protocols ship one of two ways: an unsigned
social proclamation, or a chain-native smart-contract deployment.
ZKAC v0 is neither. It is an append-only log of state transitions
authorised by threshold consensus, with an independent read-and-verify
implementation that any external auditor can build and run in under
five minutes.

## How to verify

1. Clone the standalone verifier crate (`zkac-v0-verify`).
2. `cargo build --release --bin zkac-v0-verify`.
3. `./target/release/zkac-v0-verify /path/to/this/bulletin`.
4. Expect exit 0 and stdout `VERIFIED: <tail_hex>`.

Full instructions are in `VERIFY.md` in the bulletin repo.

## What is next

The next milestone is to land the zero-knowledge proof layer
(Component 3 of the spec) so that each log entry carries a Halo2 SNARK
that the threshold signature came from a quorum of committed
participants. The bulletin format is forward-compatible: a v1 release
will add a `proofs/` directory next to `log.bin`.

## Links

- Bulletin repo: <FILL IN PUBLIC URL>
- Reference crate (`zkac-v0`): <FILL IN PUBLIC URL>
- Standalone verifier (`zkac-v0-verify`): <FILL IN PUBLIC URL>
- Protocol specification (`PROTOCOL_V0.md`): <FILL IN PUBLIC URL>

Contact: <FILL IN CONTACT HANDLE / EMAIL>

