# GridCast accuracy

Written by `gridcast.monitoring.accuracy` at 2026-12-28 17:56 UTC from
hourly.csv. Bands resample whole days (origins), not hours: a forecast's 24
hours fail together. Thresholds: `configs/monitoring.toml`. Bands are 95%.

## Trailing window: 28 origins (2026-11-01 to 2026-11-28)

| served forecast | value | band | zone |
|---|---|---|---|
| 80% interval coverage | 78.0% | [72.5%, 83.2%] | green |
| p50 MAE (MW) | 281.2 | [249.4, 318.6] | |
| seasonal-naive MAE (MW) | 717.5 | | |
| skill vs naive (1 - MAE ratio) | 0.608 | [0.546, 0.655] | green |
| mean interval width (MW) | 888 | | |

## Raw quantiles against the baselines

The pool and the backtest gate measure raw (pre-calibration) quantiles, so the
shadow is compared on its raw quantiles too. A baseline inside the shadow band
is consistent with it; outside, the live period differs from the reference.

| raw quantiles | shadow window | band | pool | backtest gate |
|---|---|---|---|---|
| p50 MAE (MW) | 304.9 | [259.4, 357.2] | 246.6 | 256.9 |
| 80% coverage | 60.0% | [51.6%, 67.9%] | 64.2% | 65.5% |

- pool: calibration pool (60 origins 2026-08-02 to 2026-09-30; out-of-sample, one retrain per origin, not a sealed holdout)
- backtest gate: backtest gate (14 pinned dev folds, daily retrain, an earlier period)
- shadow raw values available for 28 of 28 origins

## Per hour, all 59 scored origins

Horizon h is UTC hour h-1 (origins are midnight UTC): hour-of-day and
horizon effects are confounded. Per-hour bands rest on few days; read them
as where to look, not as findings.

| h | UTC | p50 MAE (MW) | band | coverage | band |
|---|---|---|---|---|---|
| 1 | 00 | 244 | [166, 360] | 81% | [71%, 92%] |
| 2 | 01 | 223 | [180, 269] | 80% | [69%, 90%] |
| 3 | 02 | 242 | [191, 296] | 76% | [64%, 86%] |
| 4 | 03 | 207 | [159, 259] | 80% | [69%, 90%] |
| 5 | 04 | 217 | [173, 265] | 81% | [71%, 92%] |
| 6 | 05 | 247 | [198, 300] | 75% | [63%, 85%] |
| 7 | 06 | 247 | [200, 298] | 71% | [59%, 83%] |
| 8 | 07 | 261 | [205, 322] | 78% | [68%, 88%] |
| 9 | 08 | 323 | [265, 381] | 76% | [64%, 86%] |
| 10 | 09 | 306 | [243, 372] | 78% | [68%, 88%] |
| 11 | 10 | 413 | [336, 494] | 78% | [68%, 88%] |
| 12 | 11 | 548 | [451, 651] | 71% | [59%, 83%] |
| 13 | 12 | 434 | [353, 517] | 75% | [63%, 85%] |
| 14 | 13 | 349 | [285, 416] | 76% | [64%, 86%] |
| 15 | 14 | 359 | [304, 416] | 78% | [66%, 88%] |
| 16 | 15 | 313 | [255, 373] | 69% | [58%, 81%] |
| 17 | 16 | 269 | [211, 332] | 73% | [61%, 83%] |
| 18 | 17 | 181 | [137, 230] | 76% | [64%, 86%] |
| 19 | 18 | 200 | [159, 243] | 85% | [75%, 93%] |
| 20 | 19 | 164 | [128, 204] | 97% | [92%, 100%] |
| 21 | 20 | 176 | [143, 211] | 88% | [80%, 95%] |
| 22 | 21 | 180 | [141, 224] | 88% | [80%, 95%] |
| 23 | 22 | 214 | [170, 261] | 85% | [75%, 93%] |
| 24 | 23 | 222 | [178, 269] | 81% | [71%, 92%] |
