# GridCast accuracy

Written by `gridcast.monitoring.accuracy` at 2026-12-06 16:27 UTC from
hourly.csv. Bands resample whole days (origins), not hours: a forecast's 24
hours fail together. Thresholds: `configs/monitoring.toml`. Bands are 95%.

## Trailing window: 28 origins (2026-10-10 to 2026-11-06)

| served forecast | value | band | zone |
|---|---|---|---|
| 80% interval coverage | 79.2% | [73.7%, 84.2%] | green |
| p50 MAE (MW) | 269.3 | [233.1, 309.6] | |
| seasonal-naive MAE (MW) | 634.4 | | |
| skill vs naive (1 - MAE ratio) | 0.575 | [0.506, 0.633] | green |
| mean interval width (MW) | 900 | | |

## Raw quantiles against the baselines

The pool and the backtest gate measure raw (pre-calibration) quantiles, so the
shadow is compared on its raw quantiles too. A baseline inside the shadow band
is consistent with it; outside, the live period differs from the reference.

| raw quantiles | shadow window | band | pool | backtest gate |
|---|---|---|---|---|
| p50 MAE (MW) | 294.4 | [251.5, 342.4] | 246.6 | 256.9 |
| 80% coverage | 61.5% | [54.0%, 68.9%] | 64.2% | 65.5% |

- pool: calibration pool (60 origins 2026-08-02 to 2026-09-30; out-of-sample, one retrain per origin, not a sealed holdout)
- backtest gate: backtest gate (14 pinned dev folds, daily retrain, an earlier period)
- shadow raw values available for 28 of 28 origins

## Per hour, all 37 scored origins

Horizon h is UTC hour h-1 (origins are midnight UTC): hour-of-day and
horizon effects are confounded. Per-hour bands rest on few days; read them
as where to look, not as findings.

| h | UTC | p50 MAE (MW) | band | coverage | band |
|---|---|---|---|---|---|
| 1 | 00 | 260 | [146, 439] | 78% | [65%, 92%] |
| 2 | 01 | 222 | [172, 279] | 84% | [70%, 95%] |
| 3 | 02 | 217 | [162, 277] | 78% | [65%, 92%] |
| 4 | 03 | 170 | [119, 228] | 81% | [68%, 92%] |
| 5 | 04 | 197 | [145, 257] | 86% | [73%, 97%] |
| 6 | 05 | 229 | [168, 299] | 73% | [59%, 86%] |
| 7 | 06 | 247 | [188, 312] | 65% | [49%, 81%] |
| 8 | 07 | 295 | [223, 372] | 73% | [57%, 86%] |
| 9 | 08 | 329 | [256, 408] | 81% | [68%, 92%] |
| 10 | 09 | 282 | [208, 366] | 84% | [70%, 95%] |
| 11 | 10 | 381 | [289, 484] | 86% | [76%, 97%] |
| 12 | 11 | 509 | [386, 645] | 76% | [62%, 89%] |
| 13 | 12 | 415 | [314, 520] | 78% | [65%, 92%] |
| 14 | 13 | 339 | [255, 429] | 78% | [65%, 92%] |
| 15 | 14 | 358 | [275, 444] | 78% | [65%, 92%] |
| 16 | 15 | 338 | [251, 429] | 73% | [59%, 86%] |
| 17 | 16 | 220 | [170, 272] | 76% | [62%, 89%] |
| 18 | 17 | 123 | [95, 153] | 89% | [78%, 97%] |
| 19 | 18 | 161 | [125, 202] | 92% | [81%, 100%] |
| 20 | 19 | 132 | [100, 167] | 97% | [92%, 100%] |
| 21 | 20 | 168 | [129, 209] | 89% | [78%, 97%] |
| 22 | 21 | 159 | [118, 208] | 92% | [84%, 100%] |
| 23 | 22 | 225 | [167, 289] | 81% | [68%, 92%] |
| 24 | 23 | 230 | [172, 290] | 76% | [62%, 89%] |
