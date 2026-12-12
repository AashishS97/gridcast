# GridCast accuracy

Written by `gridcast.monitoring.accuracy` at 2026-12-12 23:12 UTC from
hourly.csv. Bands resample whole days (origins), not hours: a forecast's 24
hours fail together. Thresholds: `configs/monitoring.toml`. Bands are 95%.

## Trailing window: 28 origins (2026-10-16 to 2026-11-12)

| served forecast | value | band | zone |
|---|---|---|---|
| 80% interval coverage | 82.4% | [77.7%, 87.1%] | green |
| p50 MAE (MW) | 263.5 | [231.3, 300.1] | |
| seasonal-naive MAE (MW) | 657.2 | | |
| skill vs naive (1 - MAE ratio) | 0.599 | [0.548, 0.644] | green |
| mean interval width (MW) | 914 | | |

## Raw quantiles against the baselines

The pool and the backtest gate measure raw (pre-calibration) quantiles, so the
shadow is compared on its raw quantiles too. A baseline inside the shadow band
is consistent with it; outside, the live period differs from the reference.

| raw quantiles | shadow window | band | pool | backtest gate |
|---|---|---|---|---|
| p50 MAE (MW) | 287.3 | [249.0, 330.8] | 246.6 | 256.9 |
| 80% coverage | 65.0% | [57.9%, 71.9%] | 64.2% | 65.5% |

- pool: calibration pool (60 origins 2026-08-02 to 2026-09-30; out-of-sample, one retrain per origin, not a sealed holdout)
- backtest gate: backtest gate (14 pinned dev folds, daily retrain, an earlier period)
- shadow raw values available for 28 of 28 origins

## Per hour, all 43 scored origins

Horizon h is UTC hour h-1 (origins are midnight UTC): hour-of-day and
horizon effects are confounded. Per-hour bands rest on few days; read them
as where to look, not as findings.

| h | UTC | p50 MAE (MW) | band | coverage | band |
|---|---|---|---|---|---|
| 1 | 00 | 249 | [150, 407] | 79% | [67%, 91%] |
| 2 | 01 | 207 | [161, 259] | 81% | [70%, 93%] |
| 3 | 02 | 196 | [147, 252] | 81% | [70%, 93%] |
| 4 | 03 | 175 | [129, 227] | 81% | [70%, 93%] |
| 5 | 04 | 203 | [155, 255] | 84% | [72%, 93%] |
| 6 | 05 | 245 | [184, 311] | 74% | [60%, 86%] |
| 7 | 06 | 237 | [184, 294] | 70% | [56%, 84%] |
| 8 | 07 | 275 | [210, 344] | 77% | [63%, 88%] |
| 9 | 08 | 315 | [246, 386] | 84% | [72%, 93%] |
| 10 | 09 | 275 | [209, 350] | 86% | [74%, 95%] |
| 11 | 10 | 376 | [292, 471] | 88% | [77%, 98%] |
| 12 | 11 | 509 | [396, 634] | 79% | [65%, 91%] |
| 13 | 12 | 430 | [338, 529] | 79% | [67%, 91%] |
| 14 | 13 | 345 | [268, 428] | 77% | [63%, 88%] |
| 15 | 14 | 357 | [286, 429] | 79% | [65%, 91%] |
| 16 | 15 | 324 | [247, 407] | 72% | [58%, 86%] |
| 17 | 16 | 205 | [160, 252] | 79% | [67%, 91%] |
| 18 | 17 | 127 | [100, 155] | 86% | [74%, 95%] |
| 19 | 18 | 172 | [138, 209] | 91% | [81%, 98%] |
| 20 | 19 | 133 | [106, 164] | 98% | [93%, 100%] |
| 21 | 20 | 160 | [125, 198] | 88% | [79%, 98%] |
| 22 | 21 | 160 | [121, 206] | 91% | [81%, 98%] |
| 23 | 22 | 231 | [177, 291] | 81% | [70%, 93%] |
| 24 | 23 | 223 | [174, 276] | 79% | [65%, 91%] |
