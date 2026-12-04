# GridCast drift and data checks

Written by `gridcast.monitoring.drift` at 2026-12-04 16:03 UTC. Thresholds:
`configs/monitoring.toml`. Feature and target drift compare the recent window with
the same season in the training years (before 2026-10-01), as
anomalies from the seasonal average; they are amber at most, because unusual
inputs are a reason to look, not evidence of worse forecasts.

## Feature drift (weather inputs)

| check | subject | value | band | zone | note |
|---|---|---|---|---|---|
| shift | temperature_2m | -3.09 | [-2.11, 1.78] | amber_unprecedented | 2026-10-31 to 2026-11-27; percentile 0% of 273 same-season reference windows (~10 independent) |
| support | temperature_2m | 0.0208 |  | green | 2026-10-31 to 2026-11-27; 14 of 672 hours outside the seasonal training range |
| shift | shortwave_radiation | 7.83 | [-13.7, 4.15] | amber_unprecedented | 2026-10-31 to 2026-11-27; percentile 100% of 273 same-season reference windows (~10 independent) |
| support | shortwave_radiation | 0 |  | green | 2026-10-31 to 2026-11-27; 0 of 672 hours outside the seasonal training range |
| shift | wind_speed_10m | -4.14 | [-4.77, 6.31] | green | 2026-10-31 to 2026-11-27; percentile 8% of 273 same-season reference windows (~10 independent) |
| support | wind_speed_10m | 0.064 |  | amber | 2026-10-31 to 2026-11-27; 43 of 672 hours outside the seasonal training range |

## Target drift (load)

| check | subject | value | band | zone | note |
|---|---|---|---|---|---|
| shift | load_mw | 807.5 | [-550.2, 715.4] | amber_unprecedented | 2026-10-08 to 2026-11-04; percentile 100% of 283 same-season reference windows (~10 independent) |
| support | load_mw | 0.124 |  | amber | 2026-10-08 to 2026-11-04; 83 of 672 hours outside the seasonal training range |

## Concept drift (residuals of the served model)

| check | subject | value | band | zone | note |
|---|---|---|---|---|---|
| tail_rate | below p10 | 0.0923 | [0.0521, 0.143] | green | nominal 10%; 28 origins |
| tail_rate | above p90 | 0.131 | [0.0789, 0.187] | green | nominal 10%; 28 origins |
| median_error | raw p50 | 163.9 | [114.2, 215.2] | amber | y - raw p50; the calibration pool's median (the p50 shift) is +109.9 MW |

## Data checks (vintage ledger)

| check | subject | value | band | zone | note |
|---|---|---|---|---|---|
| revisions_seen | load | 25.0 | [27.0, 28.0] | info | 25 day(s) revised by > 5% in the ledger; ages at revision 27-28 days, median change +14.2% |
| late_revision | load | 0 |  | green | no day older than 29 days changed in the latest run |
| final_level | load | 1.05 |  | green | mean of final days aged 30-43 / aged > 43; red below 0.85 |
| provisional | load | 0.848 |  | info | days aged 1-29 / final days aged 30-43: well below 1 means under-publication is active |
| final_gaps | load | 0 |  | green | every final day has 24 hours |
| weather_lag | temperature | 6 |  | green | newest day with temperature is 6 days old |

