# GridCast drift and data checks

Written by `gridcast.monitoring.drift` at 2026-12-21 16:59 UTC. Thresholds:
`configs/monitoring.toml`. Feature and target drift compare the recent window with
the same season in the training years (before 2026-10-01), as
anomalies from the seasonal average; they are amber at most, because unusual
inputs are a reason to look, not evidence of worse forecasts.

## Feature drift (weather inputs)

| check | subject | value | band | zone | note |
|---|---|---|---|---|---|
| shift | temperature_2m | -1.57 | [-2.09, 1.77] | green | 2026-11-17 to 2026-12-14; percentile 12% of 273 same-season reference windows (~10 independent) |
| support | temperature_2m | 0.0119 |  | green | 2026-11-17 to 2026-12-14; 8 of 672 hours outside the seasonal training range |
| shift | shortwave_radiation | -0.217 | [-8.18, 4.83] | green | 2026-11-17 to 2026-12-14; percentile 63% of 273 same-season reference windows (~10 independent) |
| support | shortwave_radiation | 0 |  | green | 2026-11-17 to 2026-12-14; 0 of 672 hours outside the seasonal training range |
| shift | wind_speed_10m | -2.81 | [-5.69, 6.31] | green | 2026-11-17 to 2026-12-14; percentile 30% of 273 same-season reference windows (~10 independent) |
| support | wind_speed_10m | 0.0565 |  | amber | 2026-11-17 to 2026-12-14; 38 of 672 hours outside the seasonal training range |

## Target drift (load)

| check | subject | value | band | zone | note |
|---|---|---|---|---|---|
| shift | load_mw | 1,000.9 | [-609.4, 670.2] | amber_unprecedented | 2026-10-25 to 2026-11-21; percentile 100% of 273 same-season reference windows (~10 independent) |
| support | load_mw | 0.122 |  | amber | 2026-10-25 to 2026-11-21; 82 of 672 hours outside the seasonal training range |

## Concept drift (residuals of the served model)

| check | subject | value | band | zone | note |
|---|---|---|---|---|---|
| tail_rate | below p10 | 0.0908 | [0.0595, 0.126] | green | nominal 10%; 28 origins |
| tail_rate | above p90 | 0.0937 | [0.0536, 0.138] | green | nominal 10%; 28 origins |
| median_error | raw p50 | 89.8 | [37.2, 140.8] | green | y - raw p50; the calibration pool's median (the p50 shift) is +109.9 MW |

## Data checks (vintage ledger)

| check | subject | value | band | zone | note |
|---|---|---|---|---|---|
| revisions_seen | load | 50.0 | [26.0, 28.0] | info | 50 day(s) revised by > 5% in the ledger; ages at revision 26-28 days, median change +14.3% |
| late_revision | load | 0 |  | green | no day older than 29 days changed in the latest run |
| final_level | load | 1.06 |  | green | mean of final days aged 30-43 / aged > 43; red below 0.85 |
| provisional | load | 0.8 |  | info | days aged 1-29 / final days aged 30-43: well below 1 means under-publication is active |
| final_gaps | load | 0 |  | green | every final day has 24 hours |
| weather_lag | temperature | 6 |  | green | newest day with temperature is 6 days old |

