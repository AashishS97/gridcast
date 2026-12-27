# GridCast accuracy

Written by `gridcast.monitoring.accuracy` at 2026-12-27 14:41 UTC from
hourly.csv. Bands resample whole days (origins), not hours: a forecast's 24
hours fail together. Thresholds: `configs/monitoring.toml`. Bands are 95%.

## Trailing window: 28 origins (2026-10-31 to 2026-11-27)

| served forecast | value | band | zone |
|---|---|---|---|
| 80% interval coverage | 78.6% | [73.2%, 83.8%] | green |
| p50 MAE (MW) | 275.7 | [244.4, 312.5] | |
| seasonal-naive MAE (MW) | 684.2 | | |
| skill vs naive (1 - MAE ratio) | 0.597 | [0.536, 0.645] | green |
| mean interval width (MW) | 894 | | |

## Raw quantiles against the baselines

The pool and the backtest gate measure raw (pre-calibration) quantiles, so the
shadow is compared on its raw quantiles too. A baseline inside the shadow band
is consistent with it; outside, the live period differs from the reference.

| raw quantiles | shadow window | band | pool | backtest gate |
|---|---|---|---|---|
| p50 MAE (MW) | 296.8 | [252.9, 347.7] | 246.6 | 256.9 |
| 80% coverage | 60.6% | [52.4%, 68.6%] | 64.2% | 65.5% |

- pool: calibration pool (60 origins 2026-08-02 to 2026-09-30; out-of-sample, one retrain per origin, not a sealed holdout)
- backtest gate: backtest gate (14 pinned dev folds, daily retrain, an earlier period)
- shadow raw values available for 28 of 28 origins

## Per hour, all 58 scored origins

Horizon h is UTC hour h-1 (origins are midnight UTC): hour-of-day and
horizon effects are confounded. Per-hour bands rest on few days; read them
as where to look, not as findings.

| h | UTC | p50 MAE (MW) | band | coverage | band |
|---|---|---|---|---|---|
| 1 | 00 | 238 | [161, 357] | 81% | [71%, 91%] |
| 2 | 01 | 219 | [176, 267] | 79% | [69%, 90%] |
| 3 | 02 | 240 | [188, 295] | 76% | [64%, 86%] |
| 4 | 03 | 210 | [161, 262] | 79% | [69%, 90%] |
| 5 | 04 | 218 | [175, 267] | 81% | [71%, 90%] |
| 6 | 05 | 243 | [193, 298] | 74% | [62%, 84%] |
| 7 | 06 | 244 | [196, 295] | 71% | [59%, 81%] |
| 8 | 07 | 266 | [208, 325] | 78% | [67%, 88%] |
| 9 | 08 | 320 | [263, 379] | 78% | [66%, 88%] |
| 10 | 09 | 304 | [242, 371] | 79% | [69%, 90%] |
| 11 | 10 | 407 | [333, 488] | 79% | [69%, 90%] |
| 12 | 11 | 541 | [446, 643] | 72% | [60%, 83%] |
| 13 | 12 | 424 | [345, 506] | 76% | [64%, 86%] |
| 14 | 13 | 336 | [276, 402] | 78% | [66%, 88%] |
| 15 | 14 | 358 | [300, 417] | 79% | [69%, 90%] |
| 16 | 15 | 308 | [250, 372] | 71% | [59%, 83%] |
| 17 | 16 | 265 | [206, 328] | 72% | [60%, 83%] |
| 18 | 17 | 181 | [137, 233] | 76% | [64%, 86%] |
| 19 | 18 | 201 | [160, 248] | 84% | [74%, 93%] |
| 20 | 19 | 166 | [129, 207] | 97% | [91%, 100%] |
| 21 | 20 | 177 | [143, 213] | 90% | [81%, 97%] |
| 22 | 21 | 182 | [143, 227] | 88% | [79%, 95%] |
| 23 | 22 | 217 | [172, 265] | 84% | [74%, 93%] |
| 24 | 23 | 221 | [177, 269] | 81% | [71%, 90%] |
