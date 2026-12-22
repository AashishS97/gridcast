# GridCast accuracy

Written by `gridcast.monitoring.accuracy` at 2026-12-22 15:07 UTC from
hourly.csv. Bands resample whole days (origins), not hours: a forecast's 24
hours fail together. Thresholds: `configs/monitoring.toml`. Bands are 95%.

## Trailing window: 28 origins (2026-10-26 to 2026-11-22)

| served forecast | value | band | zone |
|---|---|---|---|
| 80% interval coverage | 82.0% | [77.7%, 86.3%] | green |
| p50 MAE (MW) | 245.4 | [230.0, 262.6] | |
| seasonal-naive MAE (MW) | 605.0 | | |
| skill vs naive (1 - MAE ratio) | 0.594 | [0.538, 0.639] | green |
| mean interval width (MW) | 894 | | |

## Raw quantiles against the baselines

The pool and the backtest gate measure raw (pre-calibration) quantiles, so the
shadow is compared on its raw quantiles too. A baseline inside the shadow band
is consistent with it; outside, the live period differs from the reference.

| raw quantiles | shadow window | band | pool | backtest gate |
|---|---|---|---|---|
| p50 MAE (MW) | 253.8 | [231.2, 279.3] | 246.6 | 256.9 |
| 80% coverage | 65.5% | [58.3%, 72.3%] | 64.2% | 65.5% |

- pool: calibration pool (60 origins 2026-08-02 to 2026-09-30; out-of-sample, one retrain per origin, not a sealed holdout)
- backtest gate: backtest gate (14 pinned dev folds, daily retrain, an earlier period)
- shadow raw values available for 28 of 28 origins

## Per hour, all 53 scored origins

Horizon h is UTC hour h-1 (origins are midnight UTC): hour-of-day and
horizon effects are confounded. Per-hour bands rest on few days; read them
as where to look, not as findings.

| h | UTC | p50 MAE (MW) | band | coverage | band |
|---|---|---|---|---|---|
| 1 | 00 | 239 | [157, 366] | 81% | [70%, 91%] |
| 2 | 01 | 211 | [168, 257] | 81% | [70%, 91%] |
| 3 | 02 | 226 | [176, 282] | 77% | [66%, 87%] |
| 4 | 03 | 197 | [153, 246] | 79% | [68%, 89%] |
| 5 | 04 | 206 | [164, 251] | 83% | [72%, 92%] |
| 6 | 05 | 234 | [181, 291] | 75% | [64%, 87%] |
| 7 | 06 | 226 | [180, 275] | 72% | [58%, 83%] |
| 8 | 07 | 251 | [196, 310] | 79% | [68%, 89%] |
| 9 | 08 | 321 | [260, 383] | 77% | [66%, 89%] |
| 10 | 09 | 307 | [244, 377] | 77% | [66%, 89%] |
| 11 | 10 | 392 | [317, 476] | 81% | [70%, 91%] |
| 12 | 11 | 532 | [429, 642] | 74% | [60%, 85%] |
| 13 | 12 | 412 | [333, 497] | 75% | [64%, 87%] |
| 14 | 13 | 335 | [269, 405] | 77% | [66%, 89%] |
| 15 | 14 | 348 | [288, 411] | 79% | [68%, 89%] |
| 16 | 15 | 308 | [245, 376] | 74% | [62%, 85%] |
| 17 | 16 | 216 | [170, 264] | 79% | [68%, 89%] |
| 18 | 17 | 134 | [108, 161] | 83% | [72%, 92%] |
| 19 | 18 | 162 | [133, 195] | 92% | [85%, 98%] |
| 20 | 19 | 132 | [105, 159] | 98% | [94%, 100%] |
| 21 | 20 | 154 | [123, 187] | 91% | [81%, 98%] |
| 22 | 21 | 163 | [128, 204] | 91% | [81%, 98%] |
| 23 | 22 | 216 | [168, 268] | 83% | [72%, 92%] |
| 24 | 23 | 206 | [161, 252] | 83% | [72%, 92%] |
