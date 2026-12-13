# GridCast drift and data checks

Written by `gridcast.monitoring.drift` at 2026-12-13 22:56 UTC. Thresholds:
`configs/monitoring.toml`. Feature and target drift compare the recent window with
the same season in the training years (before 2026-10-01), as
anomalies from the seasonal average; they are amber at most, because unusual
inputs are a reason to look, not evidence of worse forecasts.

## Feature drift (weather inputs)

| check | subject | value | band | zone | note |
|---|---|---|---|---|---|
| shift | temperature_2m | -2.61 | [-2.1, 1.77] | amber_unprecedented | 2026-11-09 to 2026-12-06; percentile 0% of 273 same-season reference windows (~10 independent) |
| support | temperature_2m | 0.0208 |  | green | 2026-11-09 to 2026-12-06; 14 of 672 hours outside the seasonal training range |
| shift | shortwave_radiation | 3.78 | [-10.5, 4.52] | green | 2026-11-09 to 2026-12-06; percentile 91% of 273 same-season reference windows (~10 independent) |
| support | shortwave_radiation | 0 |  | green | 2026-11-09 to 2026-12-06; 0 of 672 hours outside the seasonal training range |
| shift | wind_speed_10m | -3.84 | [-5.55, 6.31] | green | 2026-11-09 to 2026-12-06; percentile 18% of 273 same-season reference windows (~10 independent) |
| support | wind_speed_10m | 0.0729 |  | amber | 2026-11-09 to 2026-12-06; 49 of 672 hours outside the seasonal training range |

## Target drift (load)

| check | subject | value | band | zone | note |
|---|---|---|---|---|---|
| shift | load_mw | 937.7 | [-570.5, 677.4] | amber_unprecedented | 2026-10-17 to 2026-11-13; percentile 100% of 274 same-season reference windows (~10 independent) |
| support | load_mw | 0.132 |  | amber | 2026-10-17 to 2026-11-13; 89 of 672 hours outside the seasonal training range |

## Concept drift (residuals of the served model)

| check | subject | value | band | zone | note |
|---|---|---|---|---|---|
| tail_rate | below p10 | 0.064 | [0.0387, 0.0908] | amber_low | nominal 10%; 28 origins |
| tail_rate | above p90 | 0.11 | [0.0685, 0.155] | green | nominal 10%; 28 origins |
| median_error | raw p50 | 130.8 | [81.4, 185.7] | green | y - raw p50; the calibration pool's median (the p50 shift) is +109.9 MW |

## Data checks (vintage ledger)

| check | subject | value | band | zone | note |
|---|---|---|---|---|---|
| revisions_seen | load | 37.0 | [27.0, 28.0] | info | 37 day(s) revised by > 5% in the ledger; ages at revision 27-28 days, median change +16.6% |
| late_revision | load | 0 |  | green | no day older than 29 days changed in the latest run |
| final_level | load | 1.04 |  | green | mean of final days aged 30-43 / aged > 43; red below 0.85 |
| provisional | load | 0.833 |  | info | days aged 1-29 / final days aged 30-43: well below 1 means under-publication is active |
| final_gaps | load | 0 |  | green | every final day has 24 hours |
| weather_lag | temperature | 6 |  | green | newest day with temperature is 6 days old |

