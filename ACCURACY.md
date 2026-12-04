# GridCast accuracy

Written by `gridcast.monitoring.accuracy` at 2026-12-04 16:03 UTC from
hourly.csv. Bands resample whole days (origins), not hours: a forecast's 24
hours fail together. Thresholds: `configs/monitoring.toml`. Bands are 95%.

## Trailing window: 28 origins (2026-10-08 to 2026-11-04)

| served forecast | value | band | zone |
|---|---|---|---|
| 80% interval coverage | 77.7% | [72.0%, 83.0%] | green |
| p50 MAE (MW) | 274.4 | [235.9, 316.2] | |
| seasonal-naive MAE (MW) | 642.2 | | |
| skill vs naive (1 - MAE ratio) | 0.573 | [0.500, 0.632] | green |
| mean interval width (MW) | 905 | | |

## Raw quantiles against the baselines

The pool and the backtest gate measure raw (pre-calibration) quantiles, so the
shadow is compared on its raw quantiles too. A baseline inside the shadow band
is consistent with it; outside, the live period differs from the reference.

| raw quantiles | shadow window | band | pool | backtest gate |
|---|---|---|---|---|
| p50 MAE (MW) | 305.6 | [260.5, 355.0] | 246.6 | 256.9 |
| 80% coverage | 58.8% | [51.5%, 66.2%] | 64.2% | 65.5% |

- pool: calibration pool (60 origins 2026-08-02 to 2026-09-30; out-of-sample, one retrain per origin, not a sealed holdout)
- backtest gate: backtest gate (14 pinned dev folds, daily retrain, an earlier period)
- shadow raw values available for 28 of 28 origins

## Per hour, all 35 scored origins

Horizon h is UTC hour h-1 (origins are midnight UTC): hour-of-day and
horizon effects are confounded. Per-hour bands rest on few days; read them
as where to look, not as findings.

| h | UTC | p50 MAE (MW) | band | coverage | band |
|---|---|---|---|---|---|
| 1 | 00 | 264 | [144, 453] | 77% | [63%, 89%] |
| 2 | 01 | 228 | [175, 286] | 83% | [69%, 94%] |
| 3 | 02 | 219 | [163, 281] | 77% | [63%, 91%] |
| 4 | 03 | 157 | [108, 211] | 83% | [71%, 94%] |
| 5 | 04 | 202 | [149, 262] | 86% | [74%, 97%] |
| 6 | 05 | 238 | [173, 312] | 71% | [57%, 86%] |
| 7 | 06 | 253 | [192, 320] | 63% | [46%, 77%] |
| 8 | 07 | 301 | [224, 379] | 71% | [57%, 86%] |
| 9 | 08 | 333 | [252, 415] | 80% | [66%, 91%] |
| 10 | 09 | 276 | [200, 359] | 83% | [69%, 94%] |
| 11 | 10 | 386 | [286, 493] | 86% | [74%, 97%] |
| 12 | 11 | 516 | [388, 657] | 74% | [60%, 89%] |
| 13 | 12 | 407 | [303, 519] | 77% | [63%, 91%] |
| 14 | 13 | 337 | [251, 430] | 77% | [63%, 91%] |
| 15 | 14 | 356 | [272, 445] | 77% | [63%, 91%] |
| 16 | 15 | 342 | [254, 437] | 71% | [57%, 86%] |
| 17 | 16 | 218 | [167, 272] | 74% | [60%, 89%] |
| 18 | 17 | 126 | [98, 157] | 89% | [77%, 97%] |
| 19 | 18 | 154 | [118, 195] | 91% | [80%, 100%] |
| 20 | 19 | 127 | [95, 163] | 97% | [91%, 100%] |
| 21 | 20 | 163 | [123, 206] | 89% | [77%, 97%] |
| 22 | 21 | 161 | [117, 214] | 91% | [80%, 100%] |
| 23 | 22 | 230 | [171, 297] | 80% | [66%, 91%] |
| 24 | 23 | 222 | [165, 284] | 77% | [63%, 91%] |
