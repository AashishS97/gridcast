# GridCast accuracy

Written by `gridcast.monitoring.accuracy` at 2026-12-24 14:55 UTC from
hourly.csv. Bands resample whole days (origins), not hours: a forecast's 24
hours fail together. Thresholds: `configs/monitoring.toml`. Bands are 95%.

## Trailing window: 28 origins (2026-10-28 to 2026-11-24)

| served forecast | value | band | zone |
|---|---|---|---|
| 80% interval coverage | 81.4% | [77.1%, 85.7%] | green |
| p50 MAE (MW) | 248.0 | [230.2, 271.1] | |
| seasonal-naive MAE (MW) | 602.4 | | |
| skill vs naive (1 - MAE ratio) | 0.588 | [0.523, 0.640] | green |
| mean interval width (MW) | 895 | | |

## Raw quantiles against the baselines

The pool and the backtest gate measure raw (pre-calibration) quantiles, so the
shadow is compared on its raw quantiles too. A baseline inside the shadow band
is consistent with it; outside, the live period differs from the reference.

| raw quantiles | shadow window | band | pool | backtest gate |
|---|---|---|---|---|
| p50 MAE (MW) | 262.0 | [235.3, 295.3] | 246.6 | 256.9 |
| 80% coverage | 64.4% | [57.3%, 71.6%] | 64.2% | 65.5% |

- pool: calibration pool (60 origins 2026-08-02 to 2026-09-30; out-of-sample, one retrain per origin, not a sealed holdout)
- backtest gate: backtest gate (14 pinned dev folds, daily retrain, an earlier period)
- shadow raw values available for 28 of 28 origins

## Per hour, all 55 scored origins

Horizon h is UTC hour h-1 (origins are midnight UTC): hour-of-day and
horizon effects are confounded. Per-hour bands rest on few days; read them
as where to look, not as findings.

| h | UTC | p50 MAE (MW) | band | coverage | band |
|---|---|---|---|---|---|
| 1 | 00 | 237 | [158, 358] | 82% | [71%, 91%] |
| 2 | 01 | 209 | [168, 255] | 82% | [71%, 91%] |
| 3 | 02 | 224 | [175, 279] | 78% | [67%, 89%] |
| 4 | 03 | 195 | [153, 242] | 80% | [69%, 91%] |
| 5 | 04 | 208 | [168, 251] | 82% | [71%, 91%] |
| 6 | 05 | 237 | [189, 292] | 75% | [62%, 85%] |
| 7 | 06 | 234 | [186, 286] | 71% | [58%, 82%] |
| 8 | 07 | 260 | [200, 321] | 78% | [67%, 89%] |
| 9 | 08 | 323 | [263, 385] | 76% | [65%, 87%] |
| 10 | 09 | 309 | [244, 379] | 78% | [67%, 89%] |
| 11 | 10 | 392 | [317, 474] | 82% | [71%, 91%] |
| 12 | 11 | 529 | [430, 634] | 75% | [62%, 85%] |
| 13 | 12 | 412 | [335, 492] | 76% | [65%, 87%] |
| 14 | 13 | 331 | [266, 398] | 78% | [67%, 89%] |
| 15 | 14 | 350 | [292, 412] | 80% | [69%, 91%] |
| 16 | 15 | 302 | [241, 371] | 75% | [62%, 85%] |
| 17 | 16 | 230 | [182, 279] | 76% | [65%, 87%] |
| 18 | 17 | 151 | [118, 187] | 80% | [69%, 89%] |
| 19 | 18 | 178 | [142, 217] | 89% | [80%, 96%] |
| 20 | 19 | 146 | [114, 180] | 96% | [91%, 100%] |
| 21 | 20 | 162 | [131, 195] | 89% | [80%, 96%] |
| 22 | 21 | 166 | [131, 206] | 89% | [80%, 96%] |
| 23 | 22 | 212 | [167, 263] | 84% | [73%, 93%] |
| 24 | 23 | 211 | [168, 257] | 82% | [71%, 91%] |
