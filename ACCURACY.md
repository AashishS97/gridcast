# GridCast accuracy

Written by `gridcast.monitoring.accuracy` at 2026-12-26 14:18 UTC from
hourly.csv. Bands resample whole days (origins), not hours: a forecast's 24
hours fail together. Thresholds: `configs/monitoring.toml`. Bands are 95%.

## Trailing window: 28 origins (2026-10-30 to 2026-11-26)

| served forecast | value | band | zone |
|---|---|---|---|
| 80% interval coverage | 79.8% | [75.1%, 84.2%] | green |
| p50 MAE (MW) | 263.4 | [239.5, 291.9] | |
| seasonal-naive MAE (MW) | 654.7 | | |
| skill vs naive (1 - MAE ratio) | 0.598 | [0.532, 0.647] | green |
| mean interval width (MW) | 891 | | |

## Raw quantiles against the baselines

The pool and the backtest gate measure raw (pre-calibration) quantiles, so the
shadow is compared on its raw quantiles too. A baseline inside the shadow band
is consistent with it; outside, the live period differs from the reference.

| raw quantiles | shadow window | band | pool | backtest gate |
|---|---|---|---|---|
| p50 MAE (MW) | 282.1 | [247.2, 322.0] | 246.6 | 256.9 |
| 80% coverage | 61.2% | [53.4%, 68.9%] | 64.2% | 65.5% |

- pool: calibration pool (60 origins 2026-08-02 to 2026-09-30; out-of-sample, one retrain per origin, not a sealed holdout)
- backtest gate: backtest gate (14 pinned dev folds, daily retrain, an earlier period)
- shadow raw values available for 28 of 28 origins

## Per hour, all 57 scored origins

Horizon h is UTC hour h-1 (origins are midnight UTC): hour-of-day and
horizon effects are confounded. Per-hour bands rest on few days; read them
as where to look, not as findings.

| h | UTC | p50 MAE (MW) | band | coverage | band |
|---|---|---|---|---|---|
| 1 | 00 | 241 | [163, 360] | 81% | [70%, 89%] |
| 2 | 01 | 212 | [170, 257] | 81% | [70%, 89%] |
| 3 | 02 | 231 | [181, 286] | 77% | [67%, 88%] |
| 4 | 03 | 196 | [154, 243] | 81% | [70%, 91%] |
| 5 | 04 | 207 | [168, 249] | 82% | [72%, 91%] |
| 6 | 05 | 238 | [189, 291] | 75% | [63%, 86%] |
| 7 | 06 | 239 | [191, 291] | 72% | [60%, 82%] |
| 8 | 07 | 260 | [203, 321] | 79% | [68%, 89%] |
| 9 | 08 | 318 | [261, 380] | 77% | [65%, 88%] |
| 10 | 09 | 304 | [240, 373] | 79% | [68%, 89%] |
| 11 | 10 | 399 | [324, 483] | 81% | [70%, 89%] |
| 12 | 11 | 534 | [437, 640] | 74% | [61%, 84%] |
| 13 | 12 | 417 | [338, 500] | 75% | [63%, 86%] |
| 14 | 13 | 335 | [274, 400] | 77% | [65%, 88%] |
| 15 | 14 | 358 | [301, 417] | 79% | [68%, 89%] |
| 16 | 15 | 306 | [247, 370] | 72% | [60%, 82%] |
| 17 | 16 | 250 | [196, 305] | 74% | [61%, 84%] |
| 18 | 17 | 171 | [130, 218] | 77% | [65%, 88%] |
| 19 | 18 | 195 | [154, 239] | 86% | [75%, 95%] |
| 20 | 19 | 161 | [125, 201] | 96% | [91%, 100%] |
| 21 | 20 | 173 | [140, 208] | 89% | [81%, 96%] |
| 22 | 21 | 181 | [142, 227] | 88% | [79%, 95%] |
| 23 | 22 | 215 | [169, 263] | 84% | [74%, 93%] |
| 24 | 23 | 211 | [170, 254] | 82% | [72%, 91%] |
