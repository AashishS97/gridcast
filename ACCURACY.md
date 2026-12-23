# GridCast accuracy

Written by `gridcast.monitoring.accuracy` at 2026-12-23 15:00 UTC from
hourly.csv. Bands resample whole days (origins), not hours: a forecast's 24
hours fail together. Thresholds: `configs/monitoring.toml`. Bands are 95%.

## Trailing window: 28 origins (2026-10-27 to 2026-11-23)

| served forecast | value | band | zone |
|---|---|---|---|
| 80% interval coverage | 81.7% | [77.4%, 86.0%] | green |
| p50 MAE (MW) | 248.4 | [230.8, 271.5] | |
| seasonal-naive MAE (MW) | 594.3 | | |
| skill vs naive (1 - MAE ratio) | 0.582 | [0.521, 0.634] | green |
| mean interval width (MW) | 895 | | |

## Raw quantiles against the baselines

The pool and the backtest gate measure raw (pre-calibration) quantiles, so the
shadow is compared on its raw quantiles too. A baseline inside the shadow band
is consistent with it; outside, the live period differs from the reference.

| raw quantiles | shadow window | band | pool | backtest gate |
|---|---|---|---|---|
| p50 MAE (MW) | 258.7 | [231.7, 292.2] | 246.6 | 256.9 |
| 80% coverage | 65.3% | [58.2%, 72.3%] | 64.2% | 65.5% |

- pool: calibration pool (60 origins 2026-08-02 to 2026-09-30; out-of-sample, one retrain per origin, not a sealed holdout)
- backtest gate: backtest gate (14 pinned dev folds, daily retrain, an earlier period)
- shadow raw values available for 28 of 28 origins

## Per hour, all 54 scored origins

Horizon h is UTC hour h-1 (origins are midnight UTC): hour-of-day and
horizon effects are confounded. Per-hour bands rest on few days; read them
as where to look, not as findings.

| h | UTC | p50 MAE (MW) | band | coverage | band |
|---|---|---|---|---|---|
| 1 | 00 | 237 | [157, 365] | 81% | [70%, 91%] |
| 2 | 01 | 212 | [170, 257] | 81% | [70%, 91%] |
| 3 | 02 | 224 | [175, 279] | 78% | [67%, 89%] |
| 4 | 03 | 197 | [153, 244] | 80% | [69%, 91%] |
| 5 | 04 | 208 | [167, 252] | 81% | [70%, 91%] |
| 6 | 05 | 238 | [186, 295] | 74% | [61%, 85%] |
| 7 | 06 | 237 | [187, 290] | 70% | [57%, 81%] |
| 8 | 07 | 264 | [204, 327] | 78% | [67%, 89%] |
| 9 | 08 | 326 | [265, 389] | 76% | [65%, 87%] |
| 10 | 09 | 315 | [248, 385] | 78% | [67%, 89%] |
| 11 | 10 | 398 | [322, 481] | 81% | [70%, 91%] |
| 12 | 11 | 535 | [436, 645] | 74% | [61%, 85%] |
| 13 | 12 | 414 | [335, 496] | 76% | [63%, 87%] |
| 14 | 13 | 334 | [271, 401] | 78% | [67%, 89%] |
| 15 | 14 | 351 | [292, 414] | 80% | [69%, 89%] |
| 16 | 15 | 308 | [247, 377] | 74% | [61%, 85%] |
| 17 | 16 | 224 | [177, 274] | 78% | [67%, 89%] |
| 18 | 17 | 144 | [113, 179] | 81% | [70%, 91%] |
| 19 | 18 | 172 | [138, 210] | 91% | [81%, 98%] |
| 20 | 19 | 139 | [110, 170] | 98% | [94%, 100%] |
| 21 | 20 | 158 | [126, 190] | 91% | [83%, 98%] |
| 22 | 21 | 165 | [129, 204] | 91% | [83%, 98%] |
| 23 | 22 | 216 | [170, 266] | 83% | [72%, 93%] |
| 24 | 23 | 210 | [165, 257] | 83% | [72%, 93%] |
