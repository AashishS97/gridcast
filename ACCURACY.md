# GridCast accuracy

Written by `gridcast.monitoring.accuracy` at 2026-12-20 13:33 UTC from
hourly.csv. Bands resample whole days (origins), not hours: a forecast's 24
hours fail together. Thresholds: `configs/monitoring.toml`. Bands are 95%.

## Trailing window: 28 origins (2026-10-24 to 2026-11-20)

| served forecast | value | band | zone |
|---|---|---|---|
| 80% interval coverage | 81.2% | [76.8%, 85.7%] | green |
| p50 MAE (MW) | 259.0 | [235.5, 286.6] | |
| seasonal-naive MAE (MW) | 640.3 | | |
| skill vs naive (1 - MAE ratio) | 0.596 | [0.541, 0.640] | green |
| mean interval width (MW) | 899 | | |

## Raw quantiles against the baselines

The pool and the backtest gate measure raw (pre-calibration) quantiles, so the
shadow is compared on its raw quantiles too. A baseline inside the shadow band
is consistent with it; outside, the live period differs from the reference.

| raw quantiles | shadow window | band | pool | backtest gate |
|---|---|---|---|---|
| p50 MAE (MW) | 275.5 | [242.7, 313.0] | 246.6 | 256.9 |
| 80% coverage | 64.3% | [57.1%, 71.4%] | 64.2% | 65.5% |

- pool: calibration pool (60 origins 2026-08-02 to 2026-09-30; out-of-sample, one retrain per origin, not a sealed holdout)
- backtest gate: backtest gate (14 pinned dev folds, daily retrain, an earlier period)
- shadow raw values available for 28 of 28 origins

## Per hour, all 51 scored origins

Horizon h is UTC hour h-1 (origins are midnight UTC): hour-of-day and
horizon effects are confounded. Per-hour bands rest on few days; read them
as where to look, not as findings.

| h | UTC | p50 MAE (MW) | band | coverage | band |
|---|---|---|---|---|---|
| 1 | 00 | 244 | [158, 378] | 80% | [69%, 90%] |
| 2 | 01 | 213 | [169, 261] | 80% | [69%, 90%] |
| 3 | 02 | 224 | [170, 282] | 78% | [67%, 88%] |
| 4 | 03 | 195 | [149, 246] | 80% | [69%, 90%] |
| 5 | 04 | 210 | [167, 256] | 82% | [71%, 92%] |
| 6 | 05 | 242 | [189, 300] | 75% | [63%, 86%] |
| 7 | 06 | 228 | [182, 277] | 71% | [59%, 82%] |
| 8 | 07 | 255 | [197, 315] | 78% | [67%, 88%] |
| 9 | 08 | 317 | [255, 381] | 78% | [67%, 88%] |
| 10 | 09 | 297 | [231, 368] | 80% | [69%, 90%] |
| 11 | 10 | 384 | [306, 469] | 82% | [71%, 92%] |
| 12 | 11 | 530 | [424, 644] | 75% | [63%, 86%] |
| 13 | 12 | 414 | [333, 500] | 76% | [65%, 88%] |
| 14 | 13 | 331 | [262, 404] | 78% | [67%, 88%] |
| 15 | 14 | 346 | [284, 412] | 78% | [67%, 88%] |
| 16 | 15 | 310 | [244, 382] | 73% | [59%, 84%] |
| 17 | 16 | 211 | [165, 262] | 80% | [69%, 90%] |
| 18 | 17 | 133 | [105, 162] | 84% | [75%, 94%] |
| 19 | 18 | 164 | [134, 197] | 92% | [84%, 98%] |
| 20 | 19 | 129 | [102, 157] | 98% | [94%, 100%] |
| 21 | 20 | 154 | [124, 187] | 90% | [82%, 98%] |
| 22 | 21 | 166 | [130, 208] | 90% | [80%, 98%] |
| 23 | 22 | 222 | [174, 275] | 82% | [71%, 92%] |
| 24 | 23 | 206 | [161, 254] | 82% | [71%, 92%] |
