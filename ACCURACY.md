# GridCast accuracy

Written by `gridcast.monitoring.accuracy` at 2026-12-13 22:55 UTC from
hourly.csv. Bands resample whole days (origins), not hours: a forecast's 24
hours fail together. Thresholds: `configs/monitoring.toml`. Bands are 95%.

## Trailing window: 28 origins (2026-10-17 to 2026-11-13)

| served forecast | value | band | zone |
|---|---|---|---|
| 80% interval coverage | 82.6% | [77.8%, 87.1%] | green |
| p50 MAE (MW) | 262.2 | [228.9, 299.7] | |
| seasonal-naive MAE (MW) | 654.6 | | |
| skill vs naive (1 - MAE ratio) | 0.599 | [0.550, 0.645] | green |
| mean interval width (MW) | 911 | | |

## Raw quantiles against the baselines

The pool and the backtest gate measure raw (pre-calibration) quantiles, so the
shadow is compared on its raw quantiles too. A baseline inside the shadow band
is consistent with it; outside, the live period differs from the reference.

| raw quantiles | shadow window | band | pool | backtest gate |
|---|---|---|---|---|
| p50 MAE (MW) | 286.4 | [247.5, 331.8] | 246.6 | 256.9 |
| 80% coverage | 64.9% | [57.7%, 71.7%] | 64.2% | 65.5% |

- pool: calibration pool (60 origins 2026-08-02 to 2026-09-30; out-of-sample, one retrain per origin, not a sealed holdout)
- backtest gate: backtest gate (14 pinned dev folds, daily retrain, an earlier period)
- shadow raw values available for 28 of 28 origins

## Per hour, all 44 scored origins

Horizon h is UTC hour h-1 (origins are midnight UTC): hour-of-day and
horizon effects are confounded. Per-hour bands rest on few days; read them
as where to look, not as findings.

| h | UTC | p50 MAE (MW) | band | coverage | band |
|---|---|---|---|---|---|
| 1 | 00 | 251 | [152, 403] | 77% | [64%, 89%] |
| 2 | 01 | 216 | [170, 270] | 80% | [68%, 91%] |
| 3 | 02 | 208 | [156, 268] | 80% | [66%, 91%] |
| 4 | 03 | 180 | [134, 233] | 82% | [70%, 93%] |
| 5 | 04 | 202 | [156, 252] | 84% | [73%, 93%] |
| 6 | 05 | 246 | [186, 311] | 75% | [61%, 86%] |
| 7 | 06 | 232 | [179, 289] | 70% | [57%, 84%] |
| 8 | 07 | 271 | [206, 341] | 77% | [64%, 89%] |
| 9 | 08 | 308 | [242, 382] | 84% | [73%, 93%] |
| 10 | 09 | 275 | [212, 350] | 86% | [75%, 95%] |
| 11 | 10 | 376 | [293, 467] | 89% | [77%, 98%] |
| 12 | 11 | 508 | [397, 630] | 80% | [66%, 91%] |
| 13 | 12 | 423 | [332, 521] | 80% | [66%, 91%] |
| 14 | 13 | 339 | [262, 422] | 77% | [64%, 89%] |
| 15 | 14 | 349 | [280, 425] | 80% | [68%, 91%] |
| 16 | 15 | 322 | [247, 404] | 73% | [59%, 86%] |
| 17 | 16 | 205 | [159, 251] | 80% | [68%, 91%] |
| 18 | 17 | 128 | [102, 156] | 86% | [75%, 95%] |
| 19 | 18 | 172 | [139, 207] | 91% | [82%, 98%] |
| 20 | 19 | 133 | [106, 164] | 98% | [93%, 100%] |
| 21 | 20 | 161 | [126, 197] | 89% | [80%, 98%] |
| 22 | 21 | 159 | [121, 203] | 91% | [82%, 98%] |
| 23 | 22 | 230 | [177, 291] | 82% | [70%, 93%] |
| 24 | 23 | 220 | [172, 273] | 80% | [68%, 91%] |
