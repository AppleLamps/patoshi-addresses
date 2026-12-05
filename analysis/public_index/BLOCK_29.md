# Block 29: cross-checked early addition

**Current status:** withheld from the public index after the [strong-match review](STRICT_PUBLIC_INDEX.md); the historical evidence and original decision below are preserved.

Block 29 was mined January 10, 2009 at 15:31:43 UTC. It is the only entry added in this update. It is not in the inherited public block list and is not part of the later 273-block extension.

| Evidence | Result |
|---|---|
| Phase 10 model | 0.99822 in the primary setting; 0.99757 minimum across five settings; 0.98135 before the clock feature |
| Mining evidence | Matching nonce band, extraNonce 13, nonce inconsistent with the modeled stock clock, no conflicting co-spend label |
| Bitquery | High grade; line 3, residual 0.11 extraNonce counts; not among its threshold-selection anchors |
| Stricter local test | The fit did not pass when only existing published records were used as local anchors |

Bitquery is a separately implemented test of related mining signals, not proof of identity. The model scores are not calibrated ownership probabilities. The addition is labeled separately in the directory and exports.

The coinbase transaction is the only transaction in the block. Its double-SHA-256 hash matches the verified proof-of-work header's Merkle root. Output zero pays exactly 50 BTC to the original P2PK script. The Mempool.space outpoint was unspent at the 2026-11-28T18:11:47Z check, with tip 977965 before and after. This update does not refresh spend status on previously published records.

- [Coinbase and outpoint](https://mempool.space/tx/c361e2f4581f035dd58b99788347884e046e47b4c17ec347344ff8b24cd377ec)
- [Header, coinbase bytes and spend receipt](block_29_receipt.json)
- [Bitquery methodology](https://www.bitquery.io/investigations/satoshi-nakamoto-net-worth)
- [Bitquery per-height data](https://www.bitquery.io/investigations/satoshi-nakamoto-net-worth/patoshi-audit-dataset.csv)
