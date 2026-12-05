# GridCast accuracy

Written by `gridcast.monitoring.accuracy` at 2026-12-05 16:26 UTC from
hourly.csv. Bands resample whole days (origins), not hours: a forecast's 24
hours fail together. Thresholds: `configs/monitoring.toml`. Bands are 95%.

## Trailing window: 28 origins (2026-10-09 to 2026-11-05)

| served forecast | value | band | zone |
|---|---|---|---|
| 80% interval coverage | 77.8% | [72.0%, 83.3%] | green |
| p50 MAE (MW) | 276.0 | [237.8, 317.4] | |
| seasonal-naive MAE (MW) | 664.2 | | |
| skill vs naive (1 - MAE ratio) | 0.585 | [0.515, 0.642] | green |
| mean interval width (MW) | 906 | | |

## Raw quantiles against the baselines

The pool and the backtest gate measure raw (pre-calibration) quantiles, so the
shadow is compared on its raw quantiles too. A baseline inside the shadow band
is consistent with it; outside, the live period differs from the reference.

| raw quantiles | shadow window | band | pool | backtest gate |
|---|---|---|---|---|
| p50 MAE (MW) | 302.7 | [257.4, 352.5] | 246.6 | 256.9 |
| 80% coverage | 59.8% | [52.1%, 67.4%] | 64.2% | 65.5% |

- pool: calibration pool (60 origins 2026-08-02 to 2026-09-30; out-of-sample, one retrain per origin, not a sealed holdout)
- backtest gate: backtest gate (14 pinned dev folds, daily retrain, an earlier period)
- shadow raw values available for 28 of 28 origins

## Per hour, all 36 scored origins

Horizon h is UTC hour h-1 (origins are midnight UTC): hour-of-day and
horizon effects are confounded. Per-hour bands rest on few days; read them
as where to look, not as findings.

| h | UTC | p50 MAE (MW) | band | coverage | band |
|---|---|---|---|---|---|
| 1 | 00 | 264 | [146, 445] | 78% | [64%, 92%] |
| 2 | 01 | 223 | [171, 283] | 83% | [69%, 94%] |
| 3 | 02 | 219 | [165, 280] | 78% | [64%, 92%] |
| 4 | 03 | 157 | [110, 210] | 83% | [69%, 94%] |
| 5 | 04 | 202 | [151, 260] | 86% | [75%, 97%] |
| 6 | 05 | 234 | [172, 306] | 72% | [58%, 86%] |
| 7 | 06 | 247 | [187, 313] | 64% | [47%, 81%] |
| 8 | 07 | 295 | [221, 373] | 72% | [58%, 86%] |
| 9 | 08 | 336 | [258, 415] | 81% | [67%, 92%] |
| 10 | 09 | 285 | [209, 369] | 83% | [69%, 94%] |
| 11 | 10 | 381 | [284, 488] | 86% | [75%, 97%] |
| 12 | 11 | 502 | [375, 640] | 75% | [61%, 89%] |
| 13 | 12 | 402 | [300, 510] | 78% | [64%, 92%] |
| 14 | 13 | 336 | [250, 428] | 78% | [64%, 92%] |
| 15 | 14 | 357 | [273, 442] | 78% | [64%, 92%] |
| 16 | 15 | 338 | [248, 431] | 72% | [58%, 86%] |
| 17 | 16 | 224 | [172, 278] | 75% | [61%, 89%] |
| 18 | 17 | 124 | [95, 154] | 89% | [78%, 97%] |
| 19 | 18 | 161 | [124, 202] | 92% | [81%, 100%] |
| 20 | 19 | 131 | [99, 167] | 97% | [92%, 100%] |
| 21 | 20 | 168 | [128, 210] | 89% | [78%, 97%] |
| 22 | 21 | 161 | [118, 212] | 92% | [83%, 100%] |
| 23 | 22 | 231 | [173, 294] | 81% | [67%, 92%] |
| 24 | 23 | 224 | [168, 285] | 78% | [64%, 89%] |
