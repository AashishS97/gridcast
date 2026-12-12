# GridCast accuracy

Written by `gridcast.monitoring.accuracy` at 2026-12-12 00:38 UTC from
hourly.csv. Bands resample whole days (origins), not hours: a forecast's 24
hours fail together. Thresholds: `configs/monitoring.toml`. Bands are 95%.

## Trailing window: 28 origins (2026-10-15 to 2026-11-11)

| served forecast | value | band | zone |
|---|---|---|---|
| 80% interval coverage | 82.3% | [77.7%, 86.9%] | green |
| p50 MAE (MW) | 264.7 | [232.1, 301.4] | |
| seasonal-naive MAE (MW) | 638.4 | | |
| skill vs naive (1 - MAE ratio) | 0.585 | [0.531, 0.633] | green |
| mean interval width (MW) | 907 | | |

## Raw quantiles against the baselines

The pool and the backtest gate measure raw (pre-calibration) quantiles, so the
shadow is compared on its raw quantiles too. A baseline inside the shadow band
is consistent with it; outside, the live period differs from the reference.

| raw quantiles | shadow window | band | pool | backtest gate |
|---|---|---|---|---|
| p50 MAE (MW) | 287.3 | [249.4, 330.8] | 246.6 | 256.9 |
| 80% coverage | 65.2% | [58.0%, 72.2%] | 64.2% | 65.5% |

- pool: calibration pool (60 origins 2026-08-02 to 2026-09-30; out-of-sample, one retrain per origin, not a sealed holdout)
- backtest gate: backtest gate (14 pinned dev folds, daily retrain, an earlier period)
- shadow raw values available for 28 of 28 origins

## Per hour, all 42 scored origins

Horizon h is UTC hour h-1 (origins are midnight UTC): hour-of-day and
horizon effects are confounded. Per-hour bands rest on few days; read them
as where to look, not as findings.

| h | UTC | p50 MAE (MW) | band | coverage | band |
|---|---|---|---|---|---|
| 1 | 00 | 252 | [150, 411] | 79% | [67%, 90%] |
| 2 | 01 | 208 | [162, 261] | 83% | [71%, 93%] |
| 3 | 02 | 200 | [151, 254] | 81% | [69%, 93%] |
| 4 | 03 | 176 | [129, 229] | 81% | [69%, 93%] |
| 5 | 04 | 205 | [157, 257] | 83% | [71%, 93%] |
| 6 | 05 | 246 | [183, 313] | 74% | [60%, 86%] |
| 7 | 06 | 241 | [188, 298] | 69% | [55%, 83%] |
| 8 | 07 | 280 | [215, 351] | 76% | [62%, 88%] |
| 9 | 08 | 315 | [247, 390] | 83% | [71%, 93%] |
| 10 | 09 | 279 | [213, 356] | 86% | [74%, 95%] |
| 11 | 10 | 380 | [293, 476] | 88% | [79%, 98%] |
| 12 | 11 | 505 | [389, 632] | 79% | [64%, 90%] |
| 13 | 12 | 428 | [334, 529] | 79% | [67%, 90%] |
| 14 | 13 | 352 | [274, 435] | 76% | [62%, 88%] |
| 15 | 14 | 358 | [287, 437] | 79% | [67%, 90%] |
| 16 | 15 | 329 | [251, 414] | 71% | [57%, 83%] |
| 17 | 16 | 206 | [158, 256] | 79% | [64%, 90%] |
| 18 | 17 | 125 | [98, 153] | 88% | [79%, 98%] |
| 19 | 18 | 169 | [136, 204] | 93% | [83%, 100%] |
| 20 | 19 | 133 | [104, 164] | 98% | [93%, 100%] |
| 21 | 20 | 160 | [125, 199] | 88% | [79%, 98%] |
| 22 | 21 | 157 | [117, 202] | 90% | [81%, 98%] |
| 23 | 22 | 236 | [180, 297] | 81% | [69%, 93%] |
| 24 | 23 | 223 | [172, 277] | 79% | [64%, 90%] |
