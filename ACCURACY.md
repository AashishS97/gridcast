# GridCast accuracy

Written by `gridcast.monitoring.accuracy` at 2026-12-17 14:28 UTC from
hourly.csv. Bands resample whole days (origins), not hours: a forecast's 24
hours fail together. Thresholds: `configs/monitoring.toml`. Bands are 95%.

## Trailing window: 28 origins (2026-10-21 to 2026-11-17)

| served forecast | value | band | zone |
|---|---|---|---|
| 80% interval coverage | 80.8% | [76.0%, 85.6%] | green |
| p50 MAE (MW) | 273.1 | [242.6, 308.7] | |
| seasonal-naive MAE (MW) | 696.2 | | |
| skill vs naive (1 - MAE ratio) | 0.608 | [0.560, 0.649] | green |
| mean interval width (MW) | 912 | | |

## Raw quantiles against the baselines

The pool and the backtest gate measure raw (pre-calibration) quantiles, so the
shadow is compared on its raw quantiles too. A baseline inside the shadow band
is consistent with it; outside, the live period differs from the reference.

| raw quantiles | shadow window | band | pool | backtest gate |
|---|---|---|---|---|
| p50 MAE (MW) | 295.7 | [255.8, 340.6] | 246.6 | 256.9 |
| 80% coverage | 62.6% | [55.4%, 69.9%] | 64.2% | 65.5% |

- pool: calibration pool (60 origins 2026-08-02 to 2026-09-30; out-of-sample, one retrain per origin, not a sealed holdout)
- backtest gate: backtest gate (14 pinned dev folds, daily retrain, an earlier period)
- shadow raw values available for 28 of 28 origins

## Per hour, all 48 scored origins

Horizon h is UTC hour h-1 (origins are midnight UTC): hour-of-day and
horizon effects are confounded. Per-hour bands rest on few days; read them
as where to look, not as findings.

| h | UTC | p50 MAE (MW) | band | coverage | band |
|---|---|---|---|---|---|
| 1 | 00 | 240 | [151, 385] | 79% | [67%, 90%] |
| 2 | 01 | 213 | [168, 263] | 81% | [69%, 92%] |
| 3 | 02 | 219 | [167, 276] | 79% | [67%, 90%] |
| 4 | 03 | 186 | [143, 233] | 83% | [73%, 94%] |
| 5 | 04 | 201 | [158, 249] | 85% | [75%, 94%] |
| 6 | 05 | 245 | [189, 306] | 75% | [62%, 88%] |
| 7 | 06 | 224 | [175, 278] | 71% | [58%, 83%] |
| 8 | 07 | 264 | [204, 328] | 79% | [67%, 90%] |
| 9 | 08 | 315 | [252, 384] | 79% | [67%, 90%] |
| 10 | 09 | 287 | [219, 361] | 83% | [73%, 94%] |
| 11 | 10 | 392 | [308, 483] | 83% | [73%, 94%] |
| 12 | 11 | 542 | [429, 661] | 75% | [62%, 88%] |
| 13 | 12 | 426 | [341, 517] | 75% | [62%, 88%] |
| 14 | 13 | 332 | [260, 409] | 77% | [65%, 88%] |
| 15 | 14 | 345 | [280, 415] | 77% | [65%, 88%] |
| 16 | 15 | 316 | [247, 393] | 71% | [58%, 83%] |
| 17 | 16 | 219 | [171, 271] | 79% | [67%, 90%] |
| 18 | 17 | 136 | [108, 168] | 83% | [73%, 94%] |
| 19 | 18 | 170 | [138, 204] | 92% | [83%, 98%] |
| 20 | 19 | 135 | [107, 165] | 98% | [94%, 100%] |
| 21 | 20 | 158 | [125, 193] | 90% | [81%, 98%] |
| 22 | 21 | 156 | [120, 197] | 92% | [83%, 98%] |
| 23 | 22 | 227 | [177, 282] | 83% | [73%, 94%] |
| 24 | 23 | 212 | [165, 263] | 81% | [69%, 92%] |
