# GridCast accuracy

Written by `gridcast.monitoring.accuracy` at 2026-12-29 15:52 UTC from
hourly.csv. Bands resample whole days (origins), not hours: a forecast's 24
hours fail together. Thresholds: `configs/monitoring.toml`. Bands are 95%.

## Trailing window: 28 origins (2026-11-02 to 2026-11-29)

| served forecast | value | band | zone |
|---|---|---|---|
| 80% interval coverage | 76.8% | [71.3%, 82.1%] | green |
| p50 MAE (MW) | 286.6 | [253.5, 323.6] | |
| seasonal-naive MAE (MW) | 740.7 | | |
| skill vs naive (1 - MAE ratio) | 0.613 | [0.554, 0.658] | green |
| mean interval width (MW) | 884 | | |

## Raw quantiles against the baselines

The pool and the backtest gate measure raw (pre-calibration) quantiles, so the
shadow is compared on its raw quantiles too. A baseline inside the shadow band
is consistent with it; outside, the live period differs from the reference.

| raw quantiles | shadow window | band | pool | backtest gate |
|---|---|---|---|---|
| p50 MAE (MW) | 312.1 | [267.1, 362.7] | 246.6 | 256.9 |
| 80% coverage | 58.8% | [51.0%, 66.5%] | 64.2% | 65.5% |

- pool: calibration pool (60 origins 2026-08-02 to 2026-09-30; out-of-sample, one retrain per origin, not a sealed holdout)
- backtest gate: backtest gate (14 pinned dev folds, daily retrain, an earlier period)
- shadow raw values available for 28 of 28 origins

## Per hour, all 60 scored origins

Horizon h is UTC hour h-1 (origins are midnight UTC): hour-of-day and
horizon effects are confounded. Per-hour bands rest on few days; read them
as where to look, not as findings.

| h | UTC | p50 MAE (MW) | band | coverage | band |
|---|---|---|---|---|---|
| 1 | 00 | 243 | [165, 359] | 82% | [72%, 92%] |
| 2 | 01 | 221 | [179, 268] | 80% | [70%, 90%] |
| 3 | 02 | 244 | [194, 299] | 75% | [63%, 85%] |
| 4 | 03 | 205 | [159, 258] | 80% | [70%, 90%] |
| 5 | 04 | 219 | [177, 267] | 82% | [72%, 90%] |
| 6 | 05 | 251 | [202, 303] | 73% | [62%, 83%] |
| 7 | 06 | 246 | [198, 296] | 70% | [58%, 82%] |
| 8 | 07 | 269 | [212, 329] | 77% | [65%, 87%] |
| 9 | 08 | 320 | [263, 379] | 77% | [65%, 87%] |
| 10 | 09 | 305 | [243, 370] | 78% | [68%, 88%] |
| 11 | 10 | 414 | [339, 495] | 77% | [65%, 87%] |
| 12 | 11 | 554 | [460, 654] | 70% | [58%, 82%] |
| 13 | 12 | 446 | [365, 533] | 73% | [62%, 83%] |
| 14 | 13 | 362 | [295, 434] | 75% | [63%, 85%] |
| 15 | 14 | 365 | [309, 423] | 77% | [65%, 87%] |
| 16 | 15 | 309 | [251, 373] | 70% | [58%, 82%] |
| 17 | 16 | 265 | [207, 329] | 73% | [62%, 85%] |
| 18 | 17 | 178 | [135, 226] | 77% | [65%, 87%] |
| 19 | 18 | 198 | [157, 241] | 85% | [75%, 93%] |
| 20 | 19 | 163 | [128, 202] | 97% | [92%, 100%] |
| 21 | 20 | 173 | [141, 209] | 88% | [80%, 95%] |
| 22 | 21 | 179 | [141, 223] | 88% | [80%, 97%] |
| 23 | 22 | 221 | [175, 270] | 83% | [73%, 92%] |
| 24 | 23 | 233 | [186, 283] | 80% | [70%, 90%] |
