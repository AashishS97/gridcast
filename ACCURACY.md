# GridCast accuracy

Written by `gridcast.monitoring.accuracy` at 2026-12-16 03:00 UTC from
hourly.csv. Bands resample whole days (origins), not hours: a forecast's 24
hours fail together. Thresholds: `configs/monitoring.toml`. Bands are 95%.

## Trailing window: 28 origins (2026-10-20 to 2026-11-16)

| served forecast | value | band | zone |
|---|---|---|---|
| 80% interval coverage | 80.8% | [76.0%, 85.4%] | green |
| p50 MAE (MW) | 275.9 | [244.9, 311.5] | |
| seasonal-naive MAE (MW) | 686.9 | | |
| skill vs naive (1 - MAE ratio) | 0.598 | [0.552, 0.641] | green |
| mean interval width (MW) | 911 | | |

## Raw quantiles against the baselines

The pool and the backtest gate measure raw (pre-calibration) quantiles, so the
shadow is compared on its raw quantiles too. A baseline inside the shadow band
is consistent with it; outside, the live period differs from the reference.

| raw quantiles | shadow window | band | pool | backtest gate |
|---|---|---|---|---|
| p50 MAE (MW) | 298.1 | [257.4, 343.4] | 246.6 | 256.9 |
| 80% coverage | 62.1% | [54.8%, 69.5%] | 64.2% | 65.5% |

- pool: calibration pool (60 origins 2026-08-02 to 2026-09-30; out-of-sample, one retrain per origin, not a sealed holdout)
- backtest gate: backtest gate (14 pinned dev folds, daily retrain, an earlier period)
- shadow raw values available for 28 of 28 origins

## Per hour, all 47 scored origins

Horizon h is UTC hour h-1 (origins are midnight UTC): hour-of-day and
horizon effects are confounded. Per-hour bands rest on few days; read them
as where to look, not as findings.

| h | UTC | p50 MAE (MW) | band | coverage | band |
|---|---|---|---|---|---|
| 1 | 00 | 244 | [153, 386] | 79% | [66%, 89%] |
| 2 | 01 | 215 | [170, 267] | 81% | [68%, 91%] |
| 3 | 02 | 222 | [171, 281] | 79% | [66%, 89%] |
| 4 | 03 | 188 | [144, 237] | 83% | [72%, 94%] |
| 5 | 04 | 197 | [152, 244] | 85% | [74%, 94%] |
| 6 | 05 | 248 | [191, 310] | 74% | [62%, 87%] |
| 7 | 06 | 228 | [179, 281] | 70% | [57%, 83%] |
| 8 | 07 | 267 | [207, 331] | 79% | [66%, 89%] |
| 9 | 08 | 312 | [248, 382] | 81% | [68%, 91%] |
| 10 | 09 | 279 | [212, 353] | 85% | [74%, 94%] |
| 11 | 10 | 388 | [303, 481] | 85% | [74%, 94%] |
| 12 | 11 | 535 | [423, 659] | 77% | [64%, 87%] |
| 13 | 12 | 423 | [335, 515] | 77% | [64%, 87%] |
| 14 | 13 | 338 | [264, 416] | 77% | [64%, 87%] |
| 15 | 14 | 349 | [284, 421] | 77% | [64%, 87%] |
| 16 | 15 | 321 | [252, 398] | 70% | [57%, 83%] |
| 17 | 16 | 222 | [174, 274] | 79% | [66%, 89%] |
| 18 | 17 | 138 | [109, 169] | 83% | [72%, 94%] |
| 19 | 18 | 173 | [141, 206] | 91% | [83%, 98%] |
| 20 | 19 | 137 | [110, 167] | 98% | [94%, 100%] |
| 21 | 20 | 161 | [128, 196] | 89% | [81%, 98%] |
| 22 | 21 | 157 | [121, 199] | 91% | [83%, 98%] |
| 23 | 22 | 224 | [173, 280] | 83% | [72%, 94%] |
| 24 | 23 | 216 | [169, 268] | 81% | [68%, 91%] |
