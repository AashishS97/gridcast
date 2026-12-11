# GridCast drift and data checks

Written by `gridcast.monitoring.drift` at 2026-12-11 00:20 UTC. Thresholds:
`configs/monitoring.toml`. Feature and target drift compare the recent window with
the same season in the training years (before 2026-10-01), as
anomalies from the seasonal average; they are amber at most, because unusual
inputs are a reason to look, not evidence of worse forecasts.

## Feature drift (weather inputs)

| check | subject | value | band | zone | note |
|---|---|---|---|---|---|
| shift | temperature_2m | -2.81 | [-2.1, 1.77] | amber_unprecedented | 2026-11-07 to 2026-12-04; percentile 0% of 273 same-season reference windows (~10 independent) |
| support | temperature_2m | 0.0208 |  | green | 2026-11-07 to 2026-12-04; 14 of 672 hours outside the seasonal training range |
| shift | shortwave_radiation | 5.02 | [-11.1, 4.34] | amber | 2026-11-07 to 2026-12-04; percentile 97% of 273 same-season reference windows (~10 independent) |
| support | shortwave_radiation | 0 |  | green | 2026-11-07 to 2026-12-04; 0 of 672 hours outside the seasonal training range |
| shift | wind_speed_10m | -3.57 | [-5.29, 6.31] | green | 2026-11-07 to 2026-12-04; percentile 18% of 273 same-season reference windows (~10 independent) |
| support | wind_speed_10m | 0.0461 |  | green | 2026-11-07 to 2026-12-04; 31 of 672 hours outside the seasonal training range |

## Target drift (load)

| check | subject | value | band | zone | note |
|---|---|---|---|---|---|
| shift | load_mw | 834.2 | [-551.6, 676.5] | amber_unprecedented | 2026-10-14 to 2026-11-10; percentile 100% of 277 same-season reference windows (~10 independent) |
| support | load_mw | 0.109 |  | amber | 2026-10-14 to 2026-11-10; 73 of 672 hours outside the seasonal training range |

## Concept drift (residuals of the served model)

| check | subject | value | band | zone | note |
|---|---|---|---|---|---|
| tail_rate | below p10 | 0.0848 | [0.0476, 0.132] | green | nominal 10%; 28 origins |
| tail_rate | above p90 | 0.103 | [0.061, 0.147] | green | nominal 10%; 28 origins |
| median_error | raw p50 | 123.5 | [68.6, 175.2] | green | y - raw p50; the calibration pool's median (the p50 shift) is +109.9 MW |

## Data checks (vintage ledger)

| check | subject | value | band | zone | note |
|---|---|---|---|---|---|
| revisions_seen | load | 34.0 | [27.0, 28.0] | info | 34 day(s) revised by > 5% in the ledger; ages at revision 27-28 days, median change +14.0% |
| late_revision | load | 0 |  | green | no day older than 29 days changed in the latest run |
| final_level | load | 1.03 |  | green | mean of final days aged 30-43 / aged > 43; red below 0.85 |
| provisional | load | 0.853 |  | info | days aged 1-29 / final days aged 30-43: well below 1 means under-publication is active |
| final_gaps | load | 0 |  | green | every final day has 24 hours |
| weather_lag | temperature | 5 |  | green | newest day with temperature is 5 days old |

