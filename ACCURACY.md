# GridCast accuracy

Written by `gridcast.monitoring.accuracy` at 2026-12-30 15:18 UTC from
hourly.csv. Bands resample whole days (origins), not hours: a forecast's 24
hours fail together. Thresholds: `configs/monitoring.toml`. Bands are 95%.

## Trailing window: 28 origins (2026-11-03 to 2026-11-30)

| served forecast | value | band | zone |
|---|---|---|---|
| 80% interval coverage | 75.9% | [70.4%, 81.4%] | green |
| p50 MAE (MW) | 293.1 | [259.9, 331.0] | |
| seasonal-naive MAE (MW) | 743.6 | | |
| skill vs naive (1 - MAE ratio) | 0.606 | [0.541, 0.655] | green |
| mean interval width (MW) | 886 | | |

## Raw quantiles against the baselines

The pool and the backtest gate measure raw (pre-calibration) quantiles, so the
shadow is compared on its raw quantiles too. A baseline inside the shadow band
is consistent with it; outside, the live period differs from the reference.

| raw quantiles | shadow window | band | pool | backtest gate |
|---|---|---|---|---|
| p50 MAE (MW) | 318.1 | [273.2, 369.1] | 246.6 | 256.9 |
| 80% coverage | 57.9% | [50.0%, 65.8%] | 64.2% | 65.5% |

- pool: calibration pool (60 origins 2026-08-02 to 2026-09-30; out-of-sample, one retrain per origin, not a sealed holdout)
- backtest gate: backtest gate (14 pinned dev folds, daily retrain, an earlier period)
- shadow raw values available for 28 of 28 origins

## Per hour, all 61 scored origins

Horizon h is UTC hour h-1 (origins are midnight UTC): hour-of-day and
horizon effects are confounded. Per-hour bands rest on few days; read them
as where to look, not as findings.

| h | UTC | p50 MAE (MW) | band | coverage | band |
|---|---|---|---|---|---|
| 1 | 00 | 255 | [174, 370] | 80% | [70%, 90%] |
| 2 | 01 | 231 | [185, 281] | 79% | [69%, 89%] |
| 3 | 02 | 248 | [197, 302] | 74% | [62%, 85%] |
| 4 | 03 | 209 | [163, 260] | 79% | [69%, 89%] |
| 5 | 04 | 227 | [183, 275] | 80% | [70%, 90%] |
| 6 | 05 | 253 | [206, 305] | 74% | [62%, 84%] |
| 7 | 06 | 243 | [198, 292] | 70% | [59%, 82%] |
| 8 | 07 | 268 | [212, 328] | 77% | [66%, 87%] |
| 9 | 08 | 316 | [261, 375] | 77% | [66%, 87%] |
| 10 | 09 | 306 | [247, 369] | 79% | [67%, 89%] |
| 11 | 10 | 415 | [343, 494] | 77% | [66%, 87%] |
| 12 | 11 | 546 | [452, 650] | 70% | [59%, 82%] |
| 13 | 12 | 446 | [367, 531] | 74% | [62%, 84%] |
| 14 | 13 | 358 | [294, 431] | 75% | [64%, 85%] |
| 15 | 14 | 361 | [306, 421] | 77% | [66%, 87%] |
| 16 | 15 | 311 | [256, 374] | 69% | [57%, 80%] |
| 17 | 16 | 271 | [213, 335] | 72% | [61%, 84%] |
| 18 | 17 | 183 | [140, 233] | 75% | [64%, 85%] |
| 19 | 18 | 201 | [161, 245] | 85% | [75%, 93%] |
| 20 | 19 | 166 | [130, 205] | 97% | [92%, 100%] |
| 21 | 20 | 174 | [141, 208] | 89% | [80%, 97%] |
| 22 | 21 | 176 | [138, 220] | 89% | [80%, 95%] |
| 23 | 22 | 222 | [177, 271] | 84% | [74%, 92%] |
| 24 | 23 | 235 | [188, 285] | 80% | [70%, 90%] |
