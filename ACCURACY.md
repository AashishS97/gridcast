# GridCast accuracy

Written by `gridcast.monitoring.accuracy` at 2026-11-30 20:22 UTC from
hourly.csv. Bands resample whole days (origins), not hours: a forecast's 24
hours fail together. Thresholds: `configs/monitoring.toml`. Bands are 95%.

## Trailing window: 28 origins (2026-10-04 to 2026-10-31)

| served forecast | value | band | zone |
|---|---|---|---|
| 80% interval coverage | 79.5% | [73.7%, 84.8%] | green |
| p50 MAE (MW) | 270.3 | [230.7, 313.2] | |
| seasonal-naive MAE (MW) | 605.0 | | |
| skill vs naive (1 - MAE ratio) | 0.553 | [0.472, 0.616] | green |
| mean interval width (MW) | 894 | | |

## Raw quantiles against the baselines

The pool and the backtest gate measure raw (pre-calibration) quantiles, so the
shadow is compared on its raw quantiles too. A baseline inside the shadow band
is consistent with it; outside, the live period differs from the reference.

| raw quantiles | shadow window | band | pool | backtest gate |
|---|---|---|---|---|
| p50 MAE (MW) | 312.8 | [268.9, 360.0] | 246.6 | 256.9 |
| 80% coverage | 60.0% | [52.5%, 67.1%] | 64.2% | 65.5% |

- pool: calibration pool (60 origins 2026-08-02 to 2026-09-30; out-of-sample, one retrain per origin, not a sealed holdout)
- backtest gate: backtest gate (14 pinned dev folds, daily retrain, an earlier period)
- shadow raw values available for 28 of 28 origins

## Per hour, all 31 scored origins

Horizon h is UTC hour h-1 (origins are midnight UTC): hour-of-day and
horizon effects are confounded. Per-hour bands rest on few days; read them
as where to look, not as findings.

| h | UTC | p50 MAE (MW) | band | coverage | band |
|---|---|---|---|---|---|
| 1 | 00 | 274 | [139, 493] | 77% | [61%, 90%] |
| 2 | 01 | 217 | [162, 283] | 81% | [65%, 94%] |
| 3 | 02 | 206 | [148, 274] | 84% | [71%, 97%] |
| 4 | 03 | 149 | [100, 207] | 84% | [71%, 97%] |
| 5 | 04 | 193 | [137, 257] | 90% | [77%, 100%] |
| 6 | 05 | 234 | [166, 311] | 74% | [58%, 87%] |
| 7 | 06 | 249 | [185, 318] | 65% | [48%, 81%] |
| 8 | 07 | 313 | [228, 399] | 68% | [52%, 84%] |
| 9 | 08 | 342 | [256, 431] | 77% | [61%, 90%] |
| 10 | 09 | 292 | [210, 385] | 81% | [65%, 94%] |
| 11 | 10 | 392 | [285, 508] | 84% | [71%, 97%] |
| 12 | 11 | 539 | [398, 695] | 71% | [55%, 87%] |
| 13 | 12 | 436 | [324, 556] | 74% | [58%, 87%] |
| 14 | 13 | 347 | [255, 450] | 77% | [61%, 90%] |
| 15 | 14 | 380 | [292, 477] | 74% | [58%, 87%] |
| 16 | 15 | 371 | [277, 475] | 68% | [52%, 84%] |
| 17 | 16 | 220 | [164, 280] | 74% | [58%, 87%] |
| 18 | 17 | 128 | [97, 162] | 90% | [81%, 100%] |
| 19 | 18 | 157 | [118, 202] | 94% | [84%, 100%] |
| 20 | 19 | 131 | [96, 171] | 97% | [90%, 100%] |
| 21 | 20 | 153 | [112, 197] | 90% | [77%, 100%] |
| 22 | 21 | 158 | [111, 216] | 90% | [77%, 100%] |
| 23 | 22 | 246 | [181, 317] | 77% | [61%, 90%] |
| 24 | 23 | 220 | [157, 287] | 77% | [61%, 90%] |
