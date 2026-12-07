# GridCast accuracy

Written by `gridcast.monitoring.accuracy` at 2026-12-07 20:52 UTC from
hourly.csv. Bands resample whole days (origins), not hours: a forecast's 24
hours fail together. Thresholds: `configs/monitoring.toml`. Bands are 95%.

## Trailing window: 28 origins (2026-10-11 to 2026-11-07)

| served forecast | value | band | zone |
|---|---|---|---|
| 80% interval coverage | 79.2% | [73.7%, 84.4%] | green |
| p50 MAE (MW) | 273.0 | [237.1, 312.5] | |
| seasonal-naive MAE (MW) | 626.9 | | |
| skill vs naive (1 - MAE ratio) | 0.565 | [0.497, 0.621] | green |
| mean interval width (MW) | 897 | | |

## Raw quantiles against the baselines

The pool and the backtest gate measure raw (pre-calibration) quantiles, so the
shadow is compared on its raw quantiles too. A baseline inside the shadow band
is consistent with it; outside, the live period differs from the reference.

| raw quantiles | shadow window | band | pool | backtest gate |
|---|---|---|---|---|
| p50 MAE (MW) | 296.2 | [253.6, 344.7] | 246.6 | 256.9 |
| 80% coverage | 61.5% | [53.9%, 68.6%] | 64.2% | 65.5% |

- pool: calibration pool (60 origins 2026-08-02 to 2026-09-30; out-of-sample, one retrain per origin, not a sealed holdout)
- backtest gate: backtest gate (14 pinned dev folds, daily retrain, an earlier period)
- shadow raw values available for 28 of 28 origins

## Per hour, all 38 scored origins

Horizon h is UTC hour h-1 (origins are midnight UTC): hour-of-day and
horizon effects are confounded. Per-hour bands rest on few days; read them
as where to look, not as findings.

| h | UTC | p50 MAE (MW) | band | coverage | band |
|---|---|---|---|---|---|
| 1 | 00 | 258 | [144, 434] | 79% | [66%, 92%] |
| 2 | 01 | 218 | [167, 273] | 84% | [71%, 95%] |
| 3 | 02 | 214 | [161, 273] | 79% | [66%, 92%] |
| 4 | 03 | 171 | [122, 227] | 82% | [68%, 92%] |
| 5 | 04 | 198 | [147, 253] | 87% | [76%, 97%] |
| 6 | 05 | 228 | [168, 296] | 74% | [58%, 87%] |
| 7 | 06 | 241 | [183, 304] | 66% | [50%, 79%] |
| 8 | 07 | 296 | [226, 372] | 74% | [61%, 87%] |
| 9 | 08 | 324 | [248, 404] | 82% | [68%, 92%] |
| 10 | 09 | 283 | [212, 365] | 84% | [71%, 95%] |
| 11 | 10 | 380 | [291, 482] | 87% | [76%, 97%] |
| 12 | 11 | 519 | [397, 652] | 76% | [63%, 89%] |
| 13 | 12 | 427 | [323, 535] | 79% | [66%, 92%] |
| 14 | 13 | 347 | [264, 436] | 79% | [66%, 92%] |
| 15 | 14 | 358 | [280, 441] | 79% | [66%, 92%] |
| 16 | 15 | 331 | [247, 420] | 74% | [61%, 87%] |
| 17 | 16 | 217 | [168, 268] | 76% | [63%, 89%] |
| 18 | 17 | 121 | [94, 149] | 89% | [79%, 97%] |
| 19 | 18 | 164 | [128, 204] | 92% | [82%, 100%] |
| 20 | 19 | 135 | [104, 169] | 97% | [92%, 100%] |
| 21 | 20 | 169 | [132, 209] | 89% | [79%, 97%] |
| 22 | 21 | 165 | [123, 215] | 89% | [79%, 97%] |
| 23 | 22 | 223 | [168, 286] | 82% | [68%, 92%] |
| 24 | 23 | 229 | [174, 287] | 76% | [63%, 89%] |
