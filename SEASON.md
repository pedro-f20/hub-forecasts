# 2026-27 season scoreboard (AI4Casting)

Interim. WIS from the 7 quantiles against the latest truth, cells both models forecast. Ratio = pedro-Chronos2 WIS / comparator WIS, geometric mean over (hub, target, location) of mean WIS; below 1 means pedro-Chronos2 is better.

| hub | comparator | ratio | cells | rounds |
|---|---|---|---|---|
| hospital beds | AI4Casting_Hub-Ensemble_v1 | 0.78 | 252 | 3 |
| hospital beds | AI4Casting_Hub-Quantile_Baseline | 0.95 | 378 | 6 |
| lab positivity | AI4Casting_Hub-Ensemble_v1 | 0.81 | 615 | 3 |
| lab positivity | AI4Casting_Hub-Quantile_Baseline | 0.73 | 906 | 6 |
| overall | AI4Casting_Hub-Ensemble_v1 | 0.80 | 867 | 3 |
| overall | AI4Casting_Hub-Quantile_Baseline | 0.79 | 1284 | 6 |

By round, vs AI4Casting_Hub-Ensemble_v1:

| round | hub | ratio | cells |
|---|---|---|---|
| 2026-10-31 | hospital beds | 0.59 | 84 |
| 2026-10-31 | lab positivity | 0.69 | 204 |
| 2026-11-07 | hospital beds | 0.82 | 84 |
| 2026-11-07 | lab positivity | 0.76 | 204 |
| 2026-11-14 | hospital beds | 0.90 | 84 |
| 2026-11-14 | lab positivity | 1.02 | 207 |

Vs every outside team, both hubs (ranked: shares at least half the widest overlap):

| team | ratio | cells | ranked |
|---|---|---|---|
| DLSPH-fluforecaster | 0.72 | 3 | no |
| JHU-DMD | 0.97 | 328 | yes |
| JHU-DMD_memory | 0.67 | 328 | yes |
| JHUAPL-DMD | - | 0 | no |
| JHUAPL-DMD_memory | - | 0 | no |
| JPAT-QuantEns | 1.26 | 144 | no |
| UBCStat-ARX_Ensemble | - | 0 | no |
| UBCStat-Climate | - | 0 | no |
| UGuelph-CompositeCurve | - | 0 | no |
| UGuelph_AIDM-AdaptEns | - | 0 | no |
| VTSanghani-PRIME | 0.84 | 72 | no |
