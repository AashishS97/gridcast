# GridCast accuracy

Written by `gridcast.monitoring.accuracy` at 2026-12-19 13:23 UTC from
hourly.csv. Bands resample whole days (origins), not hours: a forecast's 24
hours fail together. Thresholds: `configs/monitoring.toml`. Bands are 95%.

## Trailing window: 28 origins (2026-10-22 to 2026-11-18)

| served forecast | value | band | zone |
|---|---|---|---|
| 80% interval coverage | 80.4% | [75.7%, 84.8%] | green |
| p50 MAE (MW) | 275.5 | [245.5, 310.2] | |
| seasonal-naive MAE (MW) | 679.5 | | |
| skill vs naive (1 - MAE ratio) | 0.595 | [0.546, 0.639] | green |
| mean interval width (MW) | 902 | | |

## Raw quantiles against the baselines

The pool and the backtest gate measure raw (pre-calibration) quantiles, so the
shadow is compared on its raw quantiles too. A baseline inside the shadow band
is consistent with it; outside, the live period differs from the reference.

| raw quantiles | shadow window | band | pool | backtest gate |
|---|---|---|---|---|
| p50 MAE (MW) | 297.0 | [257.7, 341.1] | 246.6 | 256.9 |
| 80% coverage | 62.5% | [55.4%, 69.3%] | 64.2% | 65.5% |

- pool: calibration pool (60 origins 2026-08-02 to 2026-09-30; out-of-sample, one retrain per origin, not a sealed holdout)
- backtest gate: backtest gate (14 pinned dev folds, daily retrain, an earlier period)
- shadow raw values available for 28 of 28 origins

## Per hour, all 49 scored origins

Horizon h is UTC hour h-1 (origins are midnight UTC): hour-of-day and
horizon effects are confounded. Per-hour bands rest on few days; read them
as where to look, not as findings.

| h | UTC | p50 MAE (MW) | band | coverage | band |
|---|---|---|---|---|---|
| 1 | 00 | 240 | [151, 378] | 80% | [67%, 90%] |
| 2 | 01 | 215 | [171, 265] | 82% | [69%, 92%] |
| 3 | 02 | 218 | [168, 274] | 80% | [67%, 90%] |
| 4 | 03 | 182 | [140, 230] | 84% | [73%, 94%] |
| 5 | 04 | 202 | [158, 248] | 86% | [76%, 94%] |
| 6 | 05 | 248 | [194, 307] | 73% | [61%, 86%] |
| 7 | 06 | 226 | [178, 278] | 71% | [59%, 84%] |
| 8 | 07 | 261 | [201, 324] | 80% | [67%, 90%] |
| 9 | 08 | 319 | [255, 386] | 78% | [65%, 88%] |
| 10 | 09 | 291 | [226, 363] | 82% | [69%, 92%] |
| 11 | 10 | 387 | [305, 478] | 84% | [73%, 94%] |
| 12 | 11 | 540 | [432, 659] | 73% | [61%, 86%] |
| 13 | 12 | 423 | [338, 512] | 76% | [63%, 88%] |
| 14 | 13 | 331 | [259, 407] | 78% | [65%, 90%] |
| 15 | 14 | 347 | [282, 415] | 78% | [65%, 88%] |
| 16 | 15 | 315 | [247, 390] | 71% | [57%, 84%] |
| 17 | 16 | 215 | [167, 266] | 80% | [67%, 90%] |
| 18 | 17 | 135 | [107, 166] | 84% | [73%, 94%] |
| 19 | 18 | 168 | [136, 202] | 92% | [84%, 98%] |
| 20 | 19 | 132 | [104, 162] | 98% | [94%, 100%] |
| 21 | 20 | 157 | [125, 192] | 90% | [82%, 98%] |
| 22 | 21 | 160 | [124, 201] | 92% | [84%, 98%] |
| 23 | 22 | 222 | [173, 277] | 84% | [73%, 94%] |
| 24 | 23 | 212 | [167, 262] | 82% | [71%, 92%] |
