# GridCast accuracy

Written by `gridcast.monitoring.accuracy` at 2026-12-25 14:54 UTC from
hourly.csv. Bands resample whole days (origins), not hours: a forecast's 24
hours fail together. Thresholds: `configs/monitoring.toml`. Bands are 95%.

## Trailing window: 28 origins (2026-10-29 to 2026-11-25)

| served forecast | value | band | zone |
|---|---|---|---|
| 80% interval coverage | 80.2% | [75.9%, 84.5%] | green |
| p50 MAE (MW) | 257.3 | [235.8, 283.3] | |
| seasonal-naive MAE (MW) | 633.7 | | |
| skill vs naive (1 - MAE ratio) | 0.594 | [0.529, 0.644] | green |
| mean interval width (MW) | 893 | | |

## Raw quantiles against the baselines

The pool and the backtest gate measure raw (pre-calibration) quantiles, so the
shadow is compared on its raw quantiles too. A baseline inside the shadow band
is consistent with it; outside, the live period differs from the reference.

| raw quantiles | shadow window | band | pool | backtest gate |
|---|---|---|---|---|
| p50 MAE (MW) | 273.5 | [241.9, 309.8] | 246.6 | 256.9 |
| 80% coverage | 62.4% | [54.9%, 69.6%] | 64.2% | 65.5% |

- pool: calibration pool (60 origins 2026-08-02 to 2026-09-30; out-of-sample, one retrain per origin, not a sealed holdout)
- backtest gate: backtest gate (14 pinned dev folds, daily retrain, an earlier period)
- shadow raw values available for 28 of 28 origins

## Per hour, all 56 scored origins

Horizon h is UTC hour h-1 (origins are midnight UTC): hour-of-day and
horizon effects are confounded. Per-hour bands rest on few days; read them
as where to look, not as findings.

| h | UTC | p50 MAE (MW) | band | coverage | band |
|---|---|---|---|---|---|
| 1 | 00 | 234 | [157, 356] | 82% | [71%, 91%] |
| 2 | 01 | 206 | [166, 251] | 82% | [71%, 91%] |
| 3 | 02 | 223 | [175, 276] | 79% | [68%, 89%] |
| 4 | 03 | 192 | [150, 238] | 80% | [70%, 91%] |
| 5 | 04 | 209 | [170, 252] | 82% | [71%, 91%] |
| 6 | 05 | 238 | [189, 291] | 75% | [62%, 86%] |
| 7 | 06 | 236 | [189, 288] | 71% | [59%, 82%] |
| 8 | 07 | 259 | [202, 321] | 79% | [68%, 89%] |
| 9 | 08 | 323 | [264, 383] | 77% | [66%, 88%] |
| 10 | 09 | 306 | [241, 374] | 79% | [68%, 89%] |
| 11 | 10 | 402 | [326, 485] | 80% | [70%, 89%] |
| 12 | 11 | 538 | [438, 644] | 73% | [61%, 84%] |
| 13 | 12 | 424 | [346, 507] | 75% | [64%, 86%] |
| 14 | 13 | 335 | [272, 401] | 77% | [66%, 88%] |
| 15 | 14 | 355 | [298, 416] | 80% | [70%, 89%] |
| 16 | 15 | 304 | [244, 370] | 73% | [61%, 84%] |
| 17 | 16 | 237 | [189, 288] | 75% | [64%, 86%] |
| 18 | 17 | 159 | [123, 198] | 79% | [68%, 89%] |
| 19 | 18 | 187 | [149, 229] | 88% | [79%, 95%] |
| 20 | 19 | 154 | [120, 191] | 96% | [91%, 100%] |
| 21 | 20 | 168 | [135, 203] | 89% | [80%, 96%] |
| 22 | 21 | 178 | [138, 222] | 88% | [79%, 95%] |
| 23 | 22 | 213 | [167, 261] | 84% | [73%, 93%] |
| 24 | 23 | 211 | [168, 255] | 82% | [71%, 91%] |
