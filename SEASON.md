# 2026-27 season scoreboard (AI4Casting)

Interim. WIS from the 7 quantiles against the latest truth, cells both models forecast. Ratio = pedro-Chronos2 WIS / comparator WIS, geometric mean over (hub, target, location) of mean WIS; below 1 means pedro-Chronos2 is better.

| hub | comparator | ratio | cells | rounds |
|---|---|---|---|---|
| hospital beds | AI4Casting_Hub-Ensemble_v1 | 0.69 | 189 | 3 |
| hospital beds | AI4Casting_Hub-Quantile_Baseline | 0.90 | 210 | 4 |
| lab positivity | AI4Casting_Hub-Ensemble_v1 | 0.72 | 462 | 3 |
| lab positivity | AI4Casting_Hub-Quantile_Baseline | 0.65 | 504 | 4 |
| overall | AI4Casting_Hub-Ensemble_v1 | 0.71 | 651 | 3 |
| overall | AI4Casting_Hub-Quantile_Baseline | 0.72 | 714 | 4 |

By round, vs AI4Casting_Hub-Ensemble_v1:

| round | hub | ratio | cells |
|---|---|---|---|
| 2026-10-31 | hospital beds | 0.60 | 84 |
| 2026-10-31 | lab positivity | 0.68 | 204 |
| 2026-11-07 | hospital beds | 0.73 | 63 |
| 2026-11-07 | lab positivity | 0.66 | 153 |
| 2026-11-14 | hospital beds | 0.77 | 42 |
| 2026-11-14 | lab positivity | 0.96 | 105 |

Vs every outside team, both hubs (ranked: shares at least half the widest overlap):

| team | ratio | cells | ranked |
|---|---|---|---|
| JHU-DMD | 0.99 | 55 | yes |
| JHU-DMD_memory | 0.94 | 55 | yes |
| JHUAPL-DMD | - | 0 | no |
| JHUAPL-DMD_memory | - | 0 | no |
| UBCStat-ARX_Ensemble | - | 0 | no |
| UBCStat-Climate | - | 0 | no |
| UGuelph-CompositeCurve | - | 0 | no |
| UGuelph_AIDM-AdaptEns | - | 0 | no |
| VTSanghani-PRIME | - | 0 | no |
