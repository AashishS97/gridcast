# GridCast drift and data checks

Written by `gridcast.monitoring.drift` at 2026-12-30 15:18 UTC. Thresholds:
`configs/monitoring.toml`. Feature and target drift compare the recent window with
the same season in the training years (before 2026-10-01), as
anomalies from the seasonal average; they are amber at most, because unusual
inputs are a reason to look, not evidence of worse forecasts.

## Feature drift (weather inputs)

| check | subject | value | band | zone | note |
|---|---|---|---|---|---|
| shift | temperature_2m | 0.0473 | [-2.13, 1.77] | green | 2026-11-26 to 2026-12-23; percentile 56% of 273 same-season reference windows (~10 independent) |
| support | temperature_2m | 0.0119 |  | green | 2026-11-26 to 2026-12-23; 8 of 672 hours outside the seasonal training range |
| shift | shortwave_radiation | -2.36 | [-6.15, 4.83] | green | 2026-11-26 to 2026-12-23; percentile 33% of 273 same-season reference windows (~10 independent) |
| support | shortwave_radiation | 0 |  | green | 2026-11-26 to 2026-12-23; 0 of 672 hours outside the seasonal training range |
| shift | wind_speed_10m | -3.23 | [-5.88, 6.41] | green | 2026-11-26 to 2026-12-23; percentile 32% of 273 same-season reference windows (~10 independent) |
| support | wind_speed_10m | 0.0506 |  | amber | 2026-11-26 to 2026-12-23; 34 of 672 hours outside the seasonal training range |

## Target drift (load)

| check | subject | value | band | zone | note |
|---|---|---|---|---|---|
| shift | load_mw | 1,324.4 | [-697.1, 720.9] | amber_unprecedented | 2026-11-03 to 2026-11-30; percentile 100% of 273 same-season reference windows (~10 independent) |
| support | load_mw | 0.265 |  | amber | 2026-11-03 to 2026-11-30; 178 of 672 hours outside the seasonal training range |

## Concept drift (residuals of the served model)

| check | subject | value | band | zone | note |
|---|---|---|---|---|---|
| tail_rate | below p10 | 0.0774 | [0.0417, 0.116] | green | nominal 10%; 28 origins |
| tail_rate | above p90 | 0.164 | [0.107, 0.223] | amber_high | nominal 10%; 28 origins |
| median_error | raw p50 | 146.2 | [74.4, 244.9] | green | y - raw p50; the calibration pool's median (the p50 shift) is +109.9 MW |

## Data checks (vintage ledger)

| check | subject | value | band | zone | note |
|---|---|---|---|---|---|
| revisions_seen | load | 68.0 | [26.0, 28.0] | info | 68 day(s) revised by > 5% in the ledger; ages at revision 26-28 days, median change +14.5% |
| late_revision | load | 0 |  | green | no day older than 29 days changed in the latest run |
| final_level | load | 1.08 |  | green | mean of final days aged 30-43 / aged > 43; red below 0.85 |
| provisional | load | 0.744 |  | info | days aged 1-29 / final days aged 30-43: well below 1 means under-publication is active |
| final_gaps | load | 0 |  | green | every final day has 24 hours |
| weather_lag | temperature | 6 |  | green | newest day with temperature is 6 days old |

