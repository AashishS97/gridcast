# GridCast accuracy

Written by `gridcast.monitoring.accuracy` at 2026-12-09 22:34 UTC from
hourly.csv. Bands resample whole days (origins), not hours: a forecast's 24
hours fail together. Thresholds: `configs/monitoring.toml`. Bands are 95%.

## Trailing window: 28 origins (2026-10-13 to 2026-11-09)

| served forecast | value | band | zone |
|---|---|---|---|
| 80% interval coverage | 80.7% | [74.9%, 86.2%] | green |
| p50 MAE (MW) | 275.9 | [241.1, 314.0] | |
| seasonal-naive MAE (MW) | 626.1 | | |
| skill vs naive (1 - MAE ratio) | 0.559 | [0.495, 0.615] | green |
| mean interval width (MW) | 905 | | |

## Raw quantiles against the baselines

The pool and the backtest gate measure raw (pre-calibration) quantiles, so the
shadow is compared on its raw quantiles too. A baseline inside the shadow band
is consistent with it; outside, the live period differs from the reference.

| raw quantiles | shadow window | band | pool | backtest gate |
|---|---|---|---|---|
| p50 MAE (MW) | 297.1 | [254.9, 343.9] | 246.6 | 256.9 |
| 80% coverage | 63.7% | [55.8%, 71.6%] | 64.2% | 65.5% |

- pool: calibration pool (60 origins 2026-08-02 to 2026-09-30; out-of-sample, one retrain per origin, not a sealed holdout)
- backtest gate: backtest gate (14 pinned dev folds, daily retrain, an earlier period)
- shadow raw values available for 28 of 28 origins

## Per hour, all 40 scored origins

Horizon h is UTC hour h-1 (origins are midnight UTC): hour-of-day and
horizon effects are confounded. Per-hour bands rest on few days; read them
as where to look, not as findings.

| h | UTC | p50 MAE (MW) | band | coverage | band |
|---|---|---|---|---|---|
| 1 | 00 | 255 | [149, 419] | 80% | [68%, 92%] |
| 2 | 01 | 211 | [164, 265] | 85% | [72%, 95%] |
| 3 | 02 | 207 | [157, 264] | 80% | [68%, 92%] |
| 4 | 03 | 169 | [122, 222] | 82% | [70%, 92%] |
| 5 | 04 | 196 | [147, 250] | 88% | [78%, 98%] |
| 6 | 05 | 228 | [172, 293] | 75% | [62%, 88%] |
| 7 | 06 | 244 | [188, 305] | 68% | [52%, 82%] |
| 8 | 07 | 294 | [225, 364] | 75% | [60%, 88%] |
| 9 | 08 | 320 | [246, 396] | 82% | [70%, 92%] |
| 10 | 09 | 289 | [220, 365] | 85% | [72%, 95%] |
| 11 | 10 | 392 | [302, 489] | 88% | [78%, 98%] |
| 12 | 11 | 521 | [402, 650] | 78% | [65%, 90%] |
| 13 | 12 | 435 | [337, 540] | 80% | [68%, 92%] |
| 14 | 13 | 360 | [278, 447] | 78% | [65%, 90%] |
| 15 | 14 | 364 | [289, 442] | 80% | [68%, 92%] |
| 16 | 15 | 325 | [245, 413] | 75% | [60%, 88%] |
| 17 | 16 | 210 | [162, 261] | 78% | [65%, 90%] |
| 18 | 17 | 124 | [97, 151] | 90% | [80%, 98%] |
| 19 | 18 | 168 | [134, 205] | 92% | [82%, 100%] |
| 20 | 19 | 130 | [101, 163] | 98% | [92%, 100%] |
| 21 | 20 | 162 | [124, 202] | 90% | [80%, 98%] |
| 22 | 21 | 157 | [117, 205] | 90% | [80%, 98%] |
| 23 | 22 | 223 | [170, 282] | 82% | [70%, 92%] |
| 24 | 23 | 226 | [172, 282] | 78% | [65%, 90%] |
