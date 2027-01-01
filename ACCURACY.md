# GridCast accuracy

Written by `gridcast.monitoring.accuracy` at 2027-01-01 16:19 UTC from
hourly.csv. Bands resample whole days (origins), not hours: a forecast's 24
hours fail together. Thresholds: `configs/monitoring.toml`. Bands are 95%.

## Trailing window: 28 origins (2026-11-05 to 2026-12-02)

| served forecast | value | band | zone |
|---|---|---|---|
| 80% interval coverage | 74.7% | [69.2%, 80.2%] | green |
| p50 MAE (MW) | 299.8 | [267.3, 336.5] | |
| seasonal-naive MAE (MW) | 746.4 | | |
| skill vs naive (1 - MAE ratio) | 0.598 | [0.532, 0.648] | green |
| mean interval width (MW) | 897 | | |

## Raw quantiles against the baselines

The pool and the backtest gate measure raw (pre-calibration) quantiles, so the
shadow is compared on its raw quantiles too. A baseline inside the shadow band
is consistent with it; outside, the live period differs from the reference.

| raw quantiles | shadow window | band | pool | backtest gate |
|---|---|---|---|---|
| p50 MAE (MW) | 320.3 | [275.9, 371.2] | 246.6 | 256.9 |
| 80% coverage | 58.8% | [51.2%, 66.4%] | 64.2% | 65.5% |

- pool: calibration pool (60 origins 2026-08-02 to 2026-09-30; out-of-sample, one retrain per origin, not a sealed holdout)
- backtest gate: backtest gate (14 pinned dev folds, daily retrain, an earlier period)
- shadow raw values available for 28 of 28 origins

## Per hour, all 63 scored origins

Horizon h is UTC hour h-1 (origins are midnight UTC): hour-of-day and
horizon effects are confounded. Per-hour bands rest on few days; read them
as where to look, not as findings.

| h | UTC | p50 MAE (MW) | band | coverage | band |
|---|---|---|---|---|---|
| 1 | 00 | 254 | [176, 367] | 81% | [71%, 90%] |
| 2 | 01 | 232 | [188, 282] | 79% | [68%, 89%] |
| 3 | 02 | 245 | [197, 300] | 75% | [63%, 84%] |
| 4 | 03 | 213 | [168, 264] | 76% | [65%, 86%] |
| 5 | 04 | 234 | [190, 283] | 78% | [67%, 87%] |
| 6 | 05 | 254 | [206, 306] | 73% | [62%, 83%] |
| 7 | 06 | 239 | [193, 288] | 70% | [59%, 81%] |
| 8 | 07 | 262 | [207, 321] | 78% | [67%, 87%] |
| 9 | 08 | 317 | [264, 372] | 78% | [67%, 87%] |
| 10 | 09 | 305 | [247, 367] | 79% | [68%, 89%] |
| 11 | 10 | 412 | [340, 487] | 78% | [67%, 87%] |
| 12 | 11 | 541 | [448, 639] | 71% | [60%, 83%] |
| 13 | 12 | 446 | [366, 528] | 73% | [62%, 84%] |
| 14 | 13 | 357 | [294, 425] | 76% | [65%, 86%] |
| 15 | 14 | 363 | [309, 422] | 76% | [65%, 86%] |
| 16 | 15 | 305 | [250, 365] | 70% | [59%, 81%] |
| 17 | 16 | 276 | [219, 337] | 70% | [59%, 81%] |
| 18 | 17 | 185 | [142, 234] | 75% | [63%, 86%] |
| 19 | 18 | 200 | [161, 244] | 84% | [75%, 92%] |
| 20 | 19 | 167 | [132, 206] | 95% | [89%, 100%] |
| 21 | 20 | 177 | [145, 210] | 86% | [76%, 94%] |
| 22 | 21 | 188 | [148, 234] | 86% | [76%, 94%] |
| 23 | 22 | 236 | [190, 287] | 81% | [71%, 90%] |
| 24 | 23 | 241 | [195, 291] | 79% | [68%, 89%] |
