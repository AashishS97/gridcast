# GridCast accuracy

Written by `gridcast.monitoring.accuracy` at 2026-12-21 16:59 UTC from
hourly.csv. Bands resample whole days (origins), not hours: a forecast's 24
hours fail together. Thresholds: `configs/monitoring.toml`. Bands are 95%.

## Trailing window: 28 origins (2026-10-25 to 2026-11-21)

| served forecast | value | band | zone |
|---|---|---|---|
| 80% interval coverage | 81.5% | [77.2%, 85.9%] | green |
| p50 MAE (MW) | 253.6 | [232.4, 278.9] | |
| seasonal-naive MAE (MW) | 608.8 | | |
| skill vs naive (1 - MAE ratio) | 0.583 | [0.527, 0.632] | green |
| mean interval width (MW) | 892 | | |

## Raw quantiles against the baselines

The pool and the backtest gate measure raw (pre-calibration) quantiles, so the
shadow is compared on its raw quantiles too. A baseline inside the shadow band
is consistent with it; outside, the live period differs from the reference.

| raw quantiles | shadow window | band | pool | backtest gate |
|---|---|---|---|---|
| p50 MAE (MW) | 264.5 | [235.5, 298.5] | 246.6 | 256.9 |
| 80% coverage | 65.2% | [58.0%, 72.2%] | 64.2% | 65.5% |

- pool: calibration pool (60 origins 2026-08-02 to 2026-09-30; out-of-sample, one retrain per origin, not a sealed holdout)
- backtest gate: backtest gate (14 pinned dev folds, daily retrain, an earlier period)
- shadow raw values available for 28 of 28 origins

## Per hour, all 52 scored origins

Horizon h is UTC hour h-1 (origins are midnight UTC): hour-of-day and
horizon effects are confounded. Per-hour bands rest on few days; read them
as where to look, not as findings.

| h | UTC | p50 MAE (MW) | band | coverage | band |
|---|---|---|---|---|---|
| 1 | 00 | 241 | [157, 371] | 81% | [69%, 90%] |
| 2 | 01 | 210 | [167, 258] | 81% | [69%, 90%] |
| 3 | 02 | 226 | [174, 283] | 77% | [65%, 88%] |
| 4 | 03 | 197 | [151, 246] | 79% | [67%, 90%] |
| 5 | 04 | 209 | [167, 254] | 83% | [71%, 92%] |
| 6 | 05 | 238 | [185, 297] | 75% | [63%, 87%] |
| 7 | 06 | 225 | [180, 275] | 71% | [58%, 83%] |
| 8 | 07 | 255 | [199, 314] | 79% | [67%, 88%] |
| 9 | 08 | 320 | [258, 385] | 77% | [65%, 88%] |
| 10 | 09 | 303 | [238, 374] | 79% | [67%, 88%] |
| 11 | 10 | 385 | [310, 470] | 83% | [71%, 92%] |
| 12 | 11 | 529 | [426, 639] | 75% | [63%, 87%] |
| 13 | 12 | 410 | [330, 495] | 77% | [65%, 88%] |
| 14 | 13 | 332 | [264, 402] | 79% | [67%, 88%] |
| 15 | 14 | 347 | [286, 412] | 79% | [67%, 90%] |
| 16 | 15 | 308 | [246, 378] | 73% | [60%, 85%] |
| 17 | 16 | 215 | [169, 264] | 79% | [67%, 90%] |
| 18 | 17 | 133 | [106, 161] | 83% | [71%, 92%] |
| 19 | 18 | 163 | [133, 196] | 92% | [85%, 98%] |
| 20 | 19 | 132 | [104, 160] | 98% | [94%, 100%] |
| 21 | 20 | 156 | [125, 189] | 90% | [81%, 98%] |
| 22 | 21 | 166 | [129, 207] | 90% | [81%, 98%] |
| 23 | 22 | 219 | [171, 272] | 83% | [71%, 92%] |
| 24 | 23 | 205 | [161, 252] | 83% | [71%, 92%] |
