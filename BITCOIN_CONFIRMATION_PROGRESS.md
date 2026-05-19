# Bitcoin confirmation progress

The launch bulletin's OpenTimestamps merkle proof has reached the Bitcoin blockchain. Two of four calendar pools have published Bitcoin transactions referencing the tail digest; awaiting 6 confirmations on each.

## Bitcoin transactions referencing this bulletin's tail

| Calendar | Bitcoin transaction id | Status (as of update time) |
|---|---|---|
| `bob.btc.calendar.opentimestamps.org` | `acd1f6858aa9ba9f029d8f16b2f070db96ae75774a0a709b61fce80ff9e364d9` | waiting for 6 confirmations |
| `alice.btc.calendar.opentimestamps.org` | `9889c068b2c999c5563b00d4f05bc14e0ea733e5e7e578d7afa532788d6fc6bf` | waiting for 6 confirmations |
| `btc.calendar.catallaxy.com` | (pending) | Pending confirmation in Bitcoin blockchain |
| `finney.calendar.eternitywall.com` | (pending) | Pending confirmation in Bitcoin blockchain |

Last updated: 2026-05-19T03:59:30Z (approximately 27 minutes after the launch ceremony's t=0).

## What this means for an external auditor

- The bulletin's tail digest (`f6c78f475ae06bb760f89fcf5b1e411a09444d7745b320e21b695e58566403e5`) is now referenced by at least two on-chain Bitcoin transactions.
- Look up either transaction on any Bitcoin block explorer (e.g., `mempool.space/tx/acd1f6...`, `blockstream.info/tx/9889c0...`) to see the transaction live on the network.
- Within the next ~60 minutes (six confirmations at 10 min average per block), the transactions will be deeply confirmed and the timestamp becomes practically irreversible.
- The four-pool redundancy means the bulletin survives any individual calendar's failure to confirm.

## How to verify after full confirmation

```bash
git clone https://github.com/CrunchyJohnHaven/zkac-v0-launch-2026-05-18
cd zkac-v0-launch-2026-05-18
ots verify tail.hex.ots -f tail.hex
# expect: "Bitcoin block <N> confirmed" on at least 2 calendars
```

Or run the standalone external verifier from source:

```bash
git clone https://github.com/CrunchyJohnHaven/zkac-v0
cd zkac-v0/zkac-v0-verify && cargo build --release --bin zkac-v0-verify
./target/release/zkac-v0-verify ../../zkac-v0-launch-2026-05-18
# expect: VERIFIED: f6c78f475ae06bb760f89fcf5b1e411a09444d7745b320e21b695e58566403e5
```

The standalone external verifier has zero dependency on the main `zkac-v0` crate. It uses only `sha2`, `ed25519-dalek`, `curve25519-dalek`, and `hex`. Any third-party auditor can verify the launch bulletin from source without trusting our code.
