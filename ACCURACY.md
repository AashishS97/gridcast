# GridCast accuracy

Written by `gridcast.monitoring.accuracy` at 2026-12-11 00:20 UTC from
hourly.csv. Bands resample whole days (origins), not hours: a forecast's 24
hours fail together. Thresholds: `configs/monitoring.toml`. Bands are 95%.

## Trailing window: 28 origins (2026-10-14 to 2026-11-10)

| served forecast | value | band | zone |
|---|---|---|---|
| 80% interval coverage | 81.2% | [75.7%, 86.5%] | green |
| p50 MAE (MW) | 267.3 | [234.6, 303.6] | |
| seasonal-naive MAE (MW) | 618.7 | | |
| skill vs naive (1 - MAE ratio) | 0.568 | [0.503, 0.622] | green |
| mean interval width (MW) | 909 | | |

## Raw quantiles against the baselines

The pool and the backtest gate measure raw (pre-calibration) quantiles, so the
shadow is compared on its raw quantiles too. A baseline inside the shadow band
is consistent with it; outside, the live period differs from the reference.

| raw quantiles | shadow window | band | pool | backtest gate |
|---|---|---|---|---|
| p50 MAE (MW) | 286.9 | [248.0, 330.8] | 246.6 | 256.9 |
| 80% coverage | 64.6% | [57.3%, 71.9%] | 64.2% | 65.5% |

- pool: calibration pool (60 origins 2026-08-02 to 2026-09-30; out-of-sample, one retrain per origin, not a sealed holdout)
- backtest gate: backtest gate (14 pinned dev folds, daily retrain, an earlier period)
- shadow raw values available for 28 of 28 origins

## Per hour, all 41 scored origins

Horizon h is UTC hour h-1 (origins are midnight UTC): hour-of-day and
horizon effects are confounded. Per-hour bands rest on few days; read them
as where to look, not as findings.

| h | UTC | p50 MAE (MW) | band | coverage | band |
|---|---|---|---|---|---|
| 1 | 00 | 255 | [150, 418] | 78% | [66%, 90%] |
| 2 | 01 | 212 | [166, 266] | 83% | [71%, 93%] |
| 3 | 02 | 204 | [155, 260] | 80% | [68%, 93%] |
| 4 | 03 | 176 | [127, 229] | 80% | [68%, 93%] |
| 5 | 04 | 200 | [151, 252] | 85% | [73%, 95%] |
| 6 | 05 | 243 | [181, 314] | 73% | [59%, 85%] |
| 7 | 06 | 241 | [185, 300] | 68% | [54%, 83%] |
| 8 | 07 | 287 | [221, 358] | 76% | [63%, 88%] |
| 9 | 08 | 319 | [248, 393] | 83% | [71%, 93%] |
| 10 | 09 | 285 | [220, 361] | 85% | [73%, 95%] |
| 11 | 10 | 386 | [298, 482] | 88% | [78%, 98%] |
| 12 | 11 | 509 | [391, 637] | 78% | [66%, 90%] |
| 13 | 12 | 428 | [328, 529] | 80% | [68%, 93%] |
| 14 | 13 | 352 | [272, 439] | 78% | [63%, 90%] |
| 15 | 14 | 358 | [285, 438] | 80% | [68%, 93%] |
| 16 | 15 | 326 | [247, 413] | 73% | [59%, 85%] |
| 17 | 16 | 205 | [158, 255] | 78% | [63%, 90%] |
| 18 | 17 | 127 | [100, 155] | 88% | [78%, 98%] |
| 19 | 18 | 170 | [135, 207] | 93% | [83%, 100%] |
| 20 | 19 | 132 | [102, 164] | 98% | [93%, 100%] |
| 21 | 20 | 159 | [123, 197] | 90% | [80%, 98%] |
| 22 | 21 | 154 | [115, 203] | 90% | [80%, 98%] |
| 23 | 22 | 225 | [171, 283] | 83% | [71%, 93%] |
| 24 | 23 | 221 | [169, 277] | 78% | [66%, 90%] |
