# December 5, 2026 public-index attribution recheck

## Removed: block 30,123

- Address: `1Bh4Vari8LcDcdH2qWJVK5sN4dA4vWfQe3`.
- Original 50 BTC output: [`028fdea4a4cde01fe5397a221c36079dc7876cbac3ac3a8d63cd03a715fc4e49:0`](https://mempool.space/tx/028fdea4a4cde01fe5397a221c36079dc7876cbac3ac3a8d63cd03a715fc4e49).
- Confirmed spent in [block 978,646](https://mempool.space/tx/c2778225e370e441f4ac234e6d6d94714b35d7535a0ed706e879f1de17a3f253). Spending a reward does not by itself count against attribution.
- The nearby published Patoshi track runs from extraNonce 1,656 (block 30,120) to 1,665 (block 30,127). The candidate has extraNonce 66; the immediately following block, 30,124, continues at 67 and is independently classified as another miner in the co-spend census. This is evidence against assigning 30,123 to the nearby Patoshi track, not an identification of either miner.
- The [archived model](../phase10_clock_model/posterior_m10.csv) already placed 30,123 in its unresolved tier with a minimum score of 0.00266, and did not find nonce-clock support. The public row came from the October additions, not the inherited list.

Its 50 BTC is removed from the issuance total and from the prior unspent snapshot, where the row predated the December spend. The retained spent count is unchanged. The old source rows and research files are preserved.

Block 30,124 did not spend in the same transaction as 30,123. It belongs to a separate [2010 transaction consolidating 380 early rewards](https://mempool.space/tx/4681ae540cf953bf69ac890af6eba3647dcd3469b5f20052723a3ec3414ec2a6) that the Phase 5 census labels as another miner. Do not infer common current ownership.

## Older additions that do not clear the later score floor

Reconstructed the published index from the pinned baseline, manifest, and extensions, then joined the October additions by height to Phase 10. Of 115 remaining October additions, **70** do not reach a minimum posterior of 0.90 across the five counter-track settings, the score floor used for the 273 post-cutoff additions. Forty-five reach that floor; this does not mean they all pass the additional filter conditions. The inherited list is a different cohort: all 21,941 inherited rows retained at that stage are `listed_uncontradicted` under Phase 10, which means no exclusion from that test, not verified identity. Block 29 is a separate cross-check with its published caveat.

The following are review flags, not proof of a different miner. All 70 are withheld from the public website, downloads, and totals, but remain here and in the October source and Phase 10 model files. Block 30,123 is separately excluded on contrary attribution evidence:

| Phase 10 tier | Count | Heights |
|---|---:|---|
| Probable | 27 | 170, 172, 176, 188, 189, 190, 2134, 3358, 4304, 18039, 18041, 18043, 22793, 25033, 28804, 29556, 35554, 39720, 44190, 44194, 44928, 45909, 45914, 45935, 48426, 48902, 48907 |
| Possible | 15 | 174, 2138, 8649, 14442, 16012, 22792, 25036, 26660, 27474, 27475, 27476, 29342, 44137, 44184, 45928 |
| Unresolved | 23 | 169, 2923, 17334, 17335, 22527, 25530, 26595, 26658, 26740, 27301, 28751, 28753, 28803, 29558, 30258, 34795, 34815, 35608, 39713, 44261, 45908, 46679, 48061 |
| No Patoshi evidence in this model | 5 | 25056, 27402, 30231, 44802, 47887 |

All five in the bottom tier miss the nonce band. Four were still unspent when checked. Block 44,802 was spent in 2011; its co-spend evidence remains undetermined rather than pointing to a specific alternative miner.

A subsequent [strong-match pass](STRICT_PUBLIC_INDEX.md) withheld 1,035 inherited rows and cross-check block 29. It did not change the October findings reported above.
