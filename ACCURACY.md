# GridCast accuracy

Written by `gridcast.monitoring.accuracy` at 2026-12-08 19:39 UTC from
hourly.csv. Bands resample whole days (origins), not hours: a forecast's 24
hours fail together. Thresholds: `configs/monitoring.toml`. Bands are 95%.

## Trailing window: 28 origins (2026-10-12 to 2026-11-08)

| served forecast | value | band | zone |
|---|---|---|---|
| 80% interval coverage | 79.8% | [74.3%, 85.1%] | green |
| p50 MAE (MW) | 276.0 | [241.6, 313.6] | |
| seasonal-naive MAE (MW) | 623.0 | | |
| skill vs naive (1 - MAE ratio) | 0.557 | [0.489, 0.614] | green |
| mean interval width (MW) | 898 | | |

## Raw quantiles against the baselines

The pool and the backtest gate measure raw (pre-calibration) quantiles, so the
shadow is compared on its raw quantiles too. A baseline inside the shadow band
is consistent with it; outside, the live period differs from the reference.

| raw quantiles | shadow window | band | pool | backtest gate |
|---|---|---|---|---|
| p50 MAE (MW) | 298.2 | [256.0, 344.5] | 246.6 | 256.9 |
| 80% coverage | 62.5% | [55.1%, 70.1%] | 64.2% | 65.5% |

- pool: calibration pool (60 origins 2026-08-02 to 2026-09-30; out-of-sample, one retrain per origin, not a sealed holdout)
- backtest gate: backtest gate (14 pinned dev folds, daily retrain, an earlier period)
- shadow raw values available for 28 of 28 origins

## Per hour, all 39 scored origins

Horizon h is UTC hour h-1 (origins are midnight UTC): hour-of-day and
horizon effects are confounded. Per-hour bands rest on few days; read them
as where to look, not as findings.

| h | UTC | p50 MAE (MW) | band | coverage | band |
|---|---|---|---|---|---|
| 1 | 00 | 253 | [145, 421] | 79% | [67%, 92%] |
| 2 | 01 | 214 | [166, 268] | 85% | [72%, 95%] |
| 3 | 02 | 210 | [158, 268] | 79% | [67%, 92%] |
| 4 | 03 | 169 | [120, 225] | 82% | [69%, 92%] |
| 5 | 04 | 199 | [150, 253] | 87% | [77%, 97%] |
| 6 | 05 | 228 | [168, 295] | 74% | [62%, 87%] |
| 7 | 06 | 241 | [184, 302] | 67% | [51%, 82%] |
| 8 | 07 | 293 | [224, 366] | 74% | [59%, 87%] |
| 9 | 08 | 316 | [242, 396] | 82% | [69%, 92%] |
| 10 | 09 | 289 | [218, 370] | 85% | [72%, 95%] |
| 11 | 10 | 390 | [298, 490] | 87% | [77%, 97%] |
| 12 | 11 | 528 | [408, 660] | 77% | [64%, 90%] |
| 13 | 12 | 437 | [336, 543] | 79% | [67%, 92%] |
| 14 | 13 | 349 | [268, 436] | 79% | [67%, 92%] |
| 15 | 14 | 360 | [283, 443] | 79% | [67%, 92%] |
| 16 | 15 | 323 | [242, 414] | 74% | [59%, 87%] |
| 17 | 16 | 214 | [166, 264] | 77% | [64%, 90%] |
| 18 | 17 | 120 | [94, 148] | 90% | [79%, 97%] |
| 19 | 18 | 166 | [131, 204] | 92% | [82%, 100%] |
| 20 | 19 | 133 | [103, 166] | 97% | [92%, 100%] |
| 21 | 20 | 165 | [128, 205] | 90% | [79%, 97%] |
| 22 | 21 | 161 | [120, 210] | 90% | [79%, 97%] |
| 23 | 22 | 220 | [165, 281] | 82% | [69%, 92%] |
| 24 | 23 | 228 | [175, 285] | 77% | [64%, 90%] |
