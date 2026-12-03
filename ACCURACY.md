# GridCast accuracy

Written by `gridcast.monitoring.accuracy` at 2026-12-03 09:11 UTC from
hourly.csv. Bands resample whole days (origins), not hours: a forecast's 24
hours fail together. Thresholds: `configs/monitoring.toml`. Bands are 95%.

## Trailing window: 28 origins (2026-10-07 to 2026-11-03)

| served forecast | value | band | zone |
|---|---|---|---|
| 80% interval coverage | 77.7% | [72.2%, 83.2%] | green |
| p50 MAE (MW) | 274.6 | [235.3, 315.8] | |
| seasonal-naive MAE (MW) | 623.2 | | |
| skill vs naive (1 - MAE ratio) | 0.559 | [0.484, 0.620] | green |
| mean interval width (MW) | 909 | | |

## Raw quantiles against the baselines

The pool and the backtest gate measure raw (pre-calibration) quantiles, so the
shadow is compared on its raw quantiles too. A baseline inside the shadow band
is consistent with it; outside, the live period differs from the reference.

| raw quantiles | shadow window | band | pool | backtest gate |
|---|---|---|---|---|
| p50 MAE (MW) | 305.9 | [260.2, 354.5] | 246.6 | 256.9 |
| 80% coverage | 59.4% | [51.9%, 66.8%] | 64.2% | 65.5% |

- pool: calibration pool (60 origins 2026-08-02 to 2026-09-30; out-of-sample, one retrain per origin, not a sealed holdout)
- backtest gate: backtest gate (14 pinned dev folds, daily retrain, an earlier period)
- shadow raw values available for 28 of 28 origins

## Per hour, all 34 scored origins

Horizon h is UTC hour h-1 (origins are midnight UTC): hour-of-day and
horizon effects are confounded. Per-hour bands rest on few days; read them
as where to look, not as findings.

| h | UTC | p50 MAE (MW) | band | coverage | band |
|---|---|---|---|---|---|
| 1 | 00 | 265 | [140, 459] | 76% | [62%, 88%] |
| 2 | 01 | 226 | [172, 286] | 82% | [68%, 94%] |
| 3 | 02 | 217 | [158, 282] | 79% | [65%, 91%] |
| 4 | 03 | 157 | [108, 214] | 82% | [68%, 94%] |
| 5 | 04 | 203 | [147, 265] | 85% | [74%, 97%] |
| 6 | 05 | 241 | [175, 316] | 71% | [56%, 85%] |
| 7 | 06 | 260 | [199, 327] | 62% | [44%, 76%] |
| 8 | 07 | 304 | [227, 386] | 71% | [56%, 85%] |
| 9 | 08 | 330 | [251, 416] | 79% | [65%, 91%] |
| 10 | 09 | 278 | [202, 369] | 82% | [68%, 94%] |
| 11 | 10 | 386 | [284, 502] | 85% | [74%, 97%] |
| 12 | 11 | 514 | [383, 661] | 74% | [59%, 88%] |
| 13 | 12 | 406 | [300, 523] | 76% | [62%, 91%] |
| 14 | 13 | 345 | [255, 441] | 76% | [62%, 91%] |
| 15 | 14 | 365 | [280, 455] | 76% | [62%, 91%] |
| 16 | 15 | 352 | [261, 448] | 71% | [56%, 85%] |
| 17 | 16 | 220 | [166, 274] | 74% | [59%, 88%] |
| 18 | 17 | 128 | [99, 159] | 88% | [76%, 97%] |
| 19 | 18 | 155 | [118, 196] | 91% | [79%, 100%] |
| 20 | 19 | 129 | [97, 166] | 97% | [91%, 100%] |
| 21 | 20 | 160 | [120, 205] | 88% | [76%, 97%] |
| 22 | 21 | 161 | [117, 216] | 91% | [79%, 100%] |
| 23 | 22 | 237 | [177, 304] | 79% | [65%, 91%] |
| 24 | 23 | 222 | [163, 287] | 79% | [65%, 91%] |
