# GridCast accuracy

Written by `gridcast.monitoring.accuracy` at 2026-11-29 16:22 UTC from
hourly.csv. Bands resample whole days (origins), not hours: a forecast's 24
hours fail together. Thresholds: `configs/monitoring.toml`. Bands are 95%.

## Trailing window: 28 origins (2026-10-03 to 2026-10-30)

| served forecast | value | band | zone |
|---|---|---|---|
| 80% interval coverage | 79.6% | [73.8%, 85.1%] | green |
| p50 MAE (MW) | 269.0 | [228.7, 312.9] | |
| seasonal-naive MAE (MW) | 593.4 | | |
| skill vs naive (1 - MAE ratio) | 0.547 | [0.461, 0.612] | green |
| mean interval width (MW) | 889 | | |

## Raw quantiles against the baselines

The pool and the backtest gate measure raw (pre-calibration) quantiles, so the
shadow is compared on its raw quantiles too. A baseline inside the shadow band
is consistent with it; outside, the live period differs from the reference.

| raw quantiles | shadow window | band | pool | backtest gate |
|---|---|---|---|---|
| p50 MAE (MW) | 311.9 | [266.8, 360.3] | 246.6 | 256.9 |
| 80% coverage | 60.4% | [52.8%, 67.9%] | 64.2% | 65.5% |

- pool: calibration pool (60 origins 2026-08-02 to 2026-09-30; out-of-sample, one retrain per origin, not a sealed holdout)
- backtest gate: backtest gate (14 pinned dev folds, daily retrain, an earlier period)
- shadow raw values available for 28 of 28 origins

## Per hour, all 30 scored origins

Horizon h is UTC hour h-1 (origins are midnight UTC): hour-of-day and
horizon effects are confounded. Per-hour bands rest on few days; read them
as where to look, not as findings.

| h | UTC | p50 MAE (MW) | band | coverage | band |
|---|---|---|---|---|---|
| 1 | 00 | 272 | [132, 498] | 77% | [60%, 90%] |
| 2 | 01 | 208 | [154, 272] | 83% | [70%, 97%] |
| 3 | 02 | 209 | [148, 278] | 83% | [70%, 97%] |
| 4 | 03 | 148 | [96, 206] | 87% | [73%, 97%] |
| 5 | 04 | 197 | [140, 262] | 90% | [77%, 100%] |
| 6 | 05 | 219 | [154, 294] | 77% | [60%, 90%] |
| 7 | 06 | 229 | [173, 290] | 67% | [50%, 83%] |
| 8 | 07 | 308 | [222, 397] | 70% | [53%, 87%] |
| 9 | 08 | 352 | [268, 440] | 77% | [60%, 90%] |
| 10 | 09 | 297 | [212, 395] | 80% | [63%, 93%] |
| 11 | 10 | 392 | [282, 516] | 83% | [70%, 97%] |
| 12 | 11 | 540 | [398, 703] | 70% | [53%, 87%] |
| 13 | 12 | 434 | [317, 560] | 73% | [57%, 87%] |
| 14 | 13 | 356 | [261, 460] | 77% | [60%, 90%] |
| 15 | 14 | 393 | [302, 489] | 73% | [57%, 87%] |
| 16 | 15 | 379 | [280, 486] | 67% | [50%, 83%] |
| 17 | 16 | 226 | [169, 287] | 73% | [57%, 87%] |
| 18 | 17 | 126 | [93, 160] | 90% | [80%, 100%] |
| 19 | 18 | 158 | [117, 205] | 93% | [83%, 100%] |
| 20 | 19 | 133 | [97, 174] | 97% | [90%, 100%] |
| 21 | 20 | 148 | [107, 194] | 90% | [80%, 100%] |
| 22 | 21 | 163 | [115, 223] | 90% | [77%, 100%] |
| 23 | 22 | 254 | [190, 326] | 77% | [60%, 90%] |
| 24 | 23 | 226 | [164, 297] | 77% | [60%, 90%] |
