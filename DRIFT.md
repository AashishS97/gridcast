# GridCast drift and data checks

Written by `gridcast.monitoring.drift` at 2026-12-03 09:11 UTC. Thresholds:
`configs/monitoring.toml`. Feature and target drift compare the recent window with
the same season in the training years (before 2026-10-01), as
anomalies from the seasonal average; they are amber at most, because unusual
inputs are a reason to look, not evidence of worse forecasts.

## Feature drift (weather inputs)

| check | subject | value | band | zone | note |
|---|---|---|---|---|---|
| shift | temperature_2m | -2.85 | [-2.11, 1.82] | amber_unprecedented | 2026-10-30 to 2026-11-26; percentile 0% of 273 same-season reference windows (~10 independent) |
| support | temperature_2m | 0.0149 |  | green | 2026-10-30 to 2026-11-26; 10 of 672 hours outside the seasonal training range |
| shift | shortwave_radiation | 6.73 | [-14.2, 4.03] | amber_unprecedented | 2026-10-30 to 2026-11-26; percentile 100% of 273 same-season reference windows (~10 independent) |
| support | shortwave_radiation | 0 |  | green | 2026-10-30 to 2026-11-26; 0 of 672 hours outside the seasonal training range |
| shift | wind_speed_10m | -4.23 | [-4.77, 6.31] | green | 2026-10-30 to 2026-11-26; percentile 7% of 273 same-season reference windows (~10 independent) |
| support | wind_speed_10m | 0.0655 |  | amber | 2026-10-30 to 2026-11-26; 44 of 672 hours outside the seasonal training range |

## Target drift (load)

| check | subject | value | band | zone | note |
|---|---|---|---|---|---|
| shift | load_mw | 784.5 | [-550.2, 718.7] | amber_unprecedented | 2026-10-07 to 2026-11-03; percentile 100% of 284 same-season reference windows (~10 independent) |
| support | load_mw | 0.119 |  | amber | 2026-10-07 to 2026-11-03; 80 of 672 hours outside the seasonal training range |

## Concept drift (residuals of the served model)

| check | subject | value | band | zone | note |
|---|---|---|---|---|---|
| tail_rate | below p10 | 0.0952 | [0.0551, 0.146] | green | nominal 10%; 28 origins |
| tail_rate | above p90 | 0.128 | [0.0744, 0.186] | green | nominal 10%; 28 origins |
| median_error | raw p50 | 162.8 | [114.7, 213.2] | amber | y - raw p50; the calibration pool's median (the p50 shift) is +109.9 MW |

## Data checks (vintage ledger)

| check | subject | value | band | zone | note |
|---|---|---|---|---|---|
| revisions_seen | load | 23.0 | [27.0, 28.0] | info | 23 day(s) revised by > 5% in the ledger; ages at revision 27-28 days, median change +13.8% |
| late_revision | load | 0 |  | green | no day older than 29 days changed in the latest run |
| final_level | load | 1.05 |  | green | mean of final days aged 30-43 / aged > 43; red below 0.85 |
| provisional | load | 0.842 |  | info | days aged 1-29 / final days aged 30-43: well below 1 means under-publication is active |
| final_gaps | load | 0 |  | green | every final day has 24 hours |
| weather_lag | temperature | 6 |  | green | newest day with temperature is 6 days old |

