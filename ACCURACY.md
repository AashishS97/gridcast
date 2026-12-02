# GridCast accuracy

Written by `gridcast.monitoring.accuracy` at 2026-12-02 04:46 UTC from
hourly.csv. Bands resample whole days (origins), not hours: a forecast's 24
hours fail together. Thresholds: `configs/monitoring.toml`. Bands are 95%.

## Trailing window: 28 origins (2026-10-06 to 2026-11-02)

| served forecast | value | band | zone |
|---|---|---|---|
| 80% interval coverage | 78.7% | [73.2%, 83.9%] | green |
| p50 MAE (MW) | 273.4 | [235.0, 314.7] | |
| seasonal-naive MAE (MW) | 615.4 | | |
| skill vs naive (1 - MAE ratio) | 0.556 | [0.481, 0.618] | green |
| mean interval width (MW) | 909 | | |

## Raw quantiles against the baselines

The pool and the backtest gate measure raw (pre-calibration) quantiles, so the
shadow is compared on its raw quantiles too. A baseline inside the shadow band
is consistent with it; outside, the live period differs from the reference.

| raw quantiles | shadow window | band | pool | backtest gate |
|---|---|---|---|---|
| p50 MAE (MW) | 308.4 | [263.5, 357.2] | 246.6 | 256.9 |
| 80% coverage | 60.0% | [52.7%, 67.1%] | 64.2% | 65.5% |

- pool: calibration pool (60 origins 2026-08-02 to 2026-09-30; out-of-sample, one retrain per origin, not a sealed holdout)
- backtest gate: backtest gate (14 pinned dev folds, daily retrain, an earlier period)
- shadow raw values available for 28 of 28 origins

## Per hour, all 33 scored origins

Horizon h is UTC hour h-1 (origins are midnight UTC): hour-of-day and
horizon effects are confounded. Per-hour bands rest on few days; read them
as where to look, not as findings.

| h | UTC | p50 MAE (MW) | band | coverage | band |
|---|---|---|---|---|---|
| 1 | 00 | 269 | [141, 473] | 76% | [61%, 88%] |
| 2 | 01 | 228 | [172, 292] | 82% | [67%, 94%] |
| 3 | 02 | 207 | [151, 272] | 82% | [67%, 94%] |
| 4 | 03 | 147 | [100, 201] | 85% | [73%, 97%] |
| 5 | 04 | 193 | [140, 254] | 88% | [76%, 97%] |
| 6 | 05 | 233 | [167, 306] | 73% | [58%, 88%] |
| 7 | 06 | 256 | [194, 325] | 64% | [45%, 79%] |
| 8 | 07 | 308 | [227, 391] | 70% | [55%, 85%] |
| 9 | 08 | 338 | [255, 424] | 79% | [64%, 91%] |
| 10 | 09 | 285 | [206, 376] | 82% | [67%, 94%] |
| 11 | 10 | 392 | [289, 507] | 85% | [73%, 97%] |
| 12 | 11 | 526 | [394, 672] | 73% | [58%, 88%] |
| 13 | 12 | 413 | [306, 529] | 76% | [61%, 91%] |
| 14 | 13 | 338 | [248, 436] | 79% | [64%, 91%] |
| 15 | 14 | 371 | [282, 464] | 76% | [61%, 91%] |
| 16 | 15 | 356 | [262, 455] | 70% | [55%, 85%] |
| 17 | 16 | 215 | [162, 272] | 76% | [61%, 91%] |
| 18 | 17 | 125 | [96, 158] | 91% | [79%, 100%] |
| 19 | 18 | 153 | [115, 196] | 94% | [85%, 100%] |
| 20 | 19 | 130 | [97, 169] | 97% | [91%, 100%] |
| 21 | 20 | 158 | [116, 203] | 91% | [79%, 100%] |
| 22 | 21 | 162 | [116, 218] | 91% | [79%, 100%] |
| 23 | 22 | 242 | [180, 309] | 79% | [64%, 91%] |
| 24 | 23 | 227 | [167, 292] | 79% | [64%, 91%] |
