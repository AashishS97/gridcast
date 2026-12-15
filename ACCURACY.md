# GridCast accuracy

Written by `gridcast.monitoring.accuracy` at 2026-12-15 03:48 UTC from
hourly.csv. Bands resample whole days (origins), not hours: a forecast's 24
hours fail together. Thresholds: `configs/monitoring.toml`. Bands are 95%.

## Trailing window: 28 origins (2026-10-19 to 2026-11-15)

| served forecast | value | band | zone |
|---|---|---|---|
| 80% interval coverage | 81.8% | [77.2%, 86.3%] | green |
| p50 MAE (MW) | 270.3 | [238.3, 305.7] | |
| seasonal-naive MAE (MW) | 674.8 | | |
| skill vs naive (1 - MAE ratio) | 0.600 | [0.552, 0.644] | green |
| mean interval width (MW) | 911 | | |

## Raw quantiles against the baselines

The pool and the backtest gate measure raw (pre-calibration) quantiles, so the
shadow is compared on its raw quantiles too. A baseline inside the shadow band
is consistent with it; outside, the live period differs from the reference.

| raw quantiles | shadow window | band | pool | backtest gate |
|---|---|---|---|---|
| p50 MAE (MW) | 290.5 | [250.3, 334.9] | 246.6 | 256.9 |
| 80% coverage | 63.4% | [56.1%, 70.5%] | 64.2% | 65.5% |

- pool: calibration pool (60 origins 2026-08-02 to 2026-09-30; out-of-sample, one retrain per origin, not a sealed holdout)
- backtest gate: backtest gate (14 pinned dev folds, daily retrain, an earlier period)
- shadow raw values available for 28 of 28 origins

## Per hour, all 46 scored origins

Horizon h is UTC hour h-1 (origins are midnight UTC): hour-of-day and
horizon effects are confounded. Per-hour bands rest on few days; read them
as where to look, not as findings.

| h | UTC | p50 MAE (MW) | band | coverage | band |
|---|---|---|---|---|---|
| 1 | 00 | 249 | [156, 393] | 78% | [65%, 89%] |
| 2 | 01 | 211 | [166, 262] | 80% | [70%, 91%] |
| 3 | 02 | 214 | [163, 272] | 80% | [67%, 91%] |
| 4 | 03 | 184 | [140, 234] | 83% | [72%, 93%] |
| 5 | 04 | 201 | [157, 249] | 85% | [74%, 93%] |
| 6 | 05 | 250 | [193, 312] | 74% | [61%, 87%] |
| 7 | 06 | 229 | [178, 284] | 70% | [57%, 83%] |
| 8 | 07 | 265 | [203, 332] | 78% | [65%, 89%] |
| 9 | 08 | 315 | [248, 385] | 83% | [72%, 93%] |
| 10 | 09 | 281 | [214, 356] | 85% | [74%, 93%] |
| 11 | 10 | 388 | [301, 481] | 87% | [76%, 96%] |
| 12 | 11 | 526 | [414, 650] | 78% | [65%, 89%] |
| 13 | 12 | 418 | [331, 511] | 78% | [65%, 89%] |
| 14 | 13 | 335 | [263, 415] | 76% | [63%, 87%] |
| 15 | 14 | 350 | [285, 424] | 78% | [65%, 89%] |
| 16 | 15 | 322 | [254, 400] | 72% | [59%, 85%] |
| 17 | 16 | 211 | [165, 259] | 80% | [70%, 91%] |
| 18 | 17 | 133 | [106, 163] | 85% | [74%, 93%] |
| 19 | 18 | 173 | [140, 207] | 91% | [83%, 98%] |
| 20 | 19 | 133 | [106, 163] | 98% | [93%, 100%] |
| 21 | 20 | 159 | [125, 194] | 89% | [80%, 98%] |
| 22 | 21 | 160 | [123, 203] | 91% | [83%, 98%] |
| 23 | 22 | 226 | [175, 283] | 83% | [72%, 93%] |
| 24 | 23 | 220 | [173, 271] | 80% | [67%, 91%] |
