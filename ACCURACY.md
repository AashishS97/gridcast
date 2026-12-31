# GridCast accuracy

Written by `gridcast.monitoring.accuracy` at 2026-12-31 15:26 UTC from
hourly.csv. Bands resample whole days (origins), not hours: a forecast's 24
hours fail together. Thresholds: `configs/monitoring.toml`. Bands are 95%.

## Trailing window: 28 origins (2026-11-04 to 2026-12-01)

| served forecast | value | band | zone |
|---|---|---|---|
| 80% interval coverage | 76.0% | [70.7%, 81.4%] | green |
| p50 MAE (MW) | 295.3 | [262.1, 332.9] | |
| seasonal-naive MAE (MW) | 741.6 | | |
| skill vs naive (1 - MAE ratio) | 0.602 | [0.535, 0.652] | green |
| mean interval width (MW) | 890 | | |

## Raw quantiles against the baselines

The pool and the backtest gate measure raw (pre-calibration) quantiles, so the
shadow is compared on its raw quantiles too. A baseline inside the shadow band
is consistent with it; outside, the live period differs from the reference.

| raw quantiles | shadow window | band | pool | backtest gate |
|---|---|---|---|---|
| p50 MAE (MW) | 318.9 | [273.9, 370.1] | 246.6 | 256.9 |
| 80% coverage | 58.8% | [51.3%, 66.4%] | 64.2% | 65.5% |

- pool: calibration pool (60 origins 2026-08-02 to 2026-09-30; out-of-sample, one retrain per origin, not a sealed holdout)
- backtest gate: backtest gate (14 pinned dev folds, daily retrain, an earlier period)
- shadow raw values available for 28 of 28 origins

## Per hour, all 62 scored origins

Horizon h is UTC hour h-1 (origins are midnight UTC): hour-of-day and
horizon effects are confounded. Per-hour bands rest on few days; read them
as where to look, not as findings.

| h | UTC | p50 MAE (MW) | band | coverage | band |
|---|---|---|---|---|---|
| 1 | 00 | 253 | [174, 365] | 81% | [71%, 90%] |
| 2 | 01 | 229 | [185, 279] | 79% | [68%, 89%] |
| 3 | 02 | 246 | [196, 299] | 74% | [63%, 84%] |
| 4 | 03 | 213 | [167, 262] | 77% | [66%, 87%] |
| 5 | 04 | 230 | [186, 278] | 79% | [68%, 89%] |
| 6 | 05 | 250 | [202, 302] | 74% | [63%, 84%] |
| 7 | 06 | 239 | [193, 289] | 71% | [60%, 82%] |
| 8 | 07 | 265 | [211, 322] | 77% | [66%, 87%] |
| 9 | 08 | 318 | [264, 374] | 77% | [66%, 87%] |
| 10 | 09 | 308 | [250, 371] | 79% | [69%, 89%] |
| 11 | 10 | 416 | [345, 494] | 77% | [66%, 87%] |
| 12 | 11 | 543 | [450, 644] | 71% | [60%, 82%] |
| 13 | 12 | 447 | [367, 530] | 73% | [61%, 84%] |
| 14 | 13 | 359 | [294, 431] | 76% | [65%, 85%] |
| 15 | 14 | 366 | [311, 424] | 76% | [65%, 85%] |
| 16 | 15 | 308 | [253, 369] | 69% | [58%, 81%] |
| 17 | 16 | 276 | [219, 338] | 71% | [60%, 82%] |
| 18 | 17 | 187 | [144, 235] | 74% | [63%, 84%] |
| 19 | 18 | 199 | [158, 241] | 85% | [76%, 94%] |
| 20 | 19 | 164 | [128, 202] | 97% | [92%, 100%] |
| 21 | 20 | 174 | [142, 208] | 87% | [79%, 95%] |
| 22 | 21 | 181 | [143, 224] | 87% | [79%, 95%] |
| 23 | 22 | 227 | [182, 274] | 82% | [73%, 92%] |
| 24 | 23 | 236 | [189, 286] | 81% | [71%, 90%] |
