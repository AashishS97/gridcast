# GridCast drift and data checks

Written by `gridcast.monitoring.drift` at 2026-11-30 20:22 UTC. Thresholds:
`configs/monitoring.toml`. Feature and target drift compare the recent window with
the same season in the training years (before 2026-10-01), as
anomalies from the seasonal average; they are amber at most, because unusual
inputs are a reason to look, not evidence of worse forecasts.

## Feature drift (weather inputs)

| check | subject | value | band | zone | note |
|---|---|---|---|---|---|
| shift | temperature_2m | -1.99 | [-2.18, 1.79] | green | 2026-10-27 to 2026-11-23; percentile 7% of 273 same-season reference windows (~10 independent) |
| support | temperature_2m | 0.00893 |  | green | 2026-10-27 to 2026-11-23; 6 of 672 hours outside the seasonal training range |
| shift | shortwave_radiation | 5.67 | [-14.5, 3.73] | amber | 2026-10-27 to 2026-11-23; percentile 99% of 273 same-season reference windows (~10 independent) |
| support | shortwave_radiation | 0 |  | green | 2026-10-27 to 2026-11-23; 0 of 672 hours outside the seasonal training range |
| shift | wind_speed_10m | -4.44 | [-4.77, 6.31] | green | 2026-10-27 to 2026-11-23; percentile 5% of 273 same-season reference windows (~10 independent) |
| support | wind_speed_10m | 0.0759 |  | amber | 2026-10-27 to 2026-11-23; 51 of 672 hours outside the seasonal training range |

## Target drift (load)

| check | subject | value | band | zone | note |
|---|---|---|---|---|---|
| shift | load_mw | 734.4 | [-550.1, 719.8] | amber | 2026-10-04 to 2026-10-31; percentile 98% of 287 same-season reference windows (~10 independent) |
| support | load_mw | 0.113 |  | amber | 2026-10-04 to 2026-10-31; 76 of 672 hours outside the seasonal training range |

## Concept drift (residuals of the served model)

| check | subject | value | band | zone | note |
|---|---|---|---|---|---|
| tail_rate | below p10 | 0.0789 | [0.0402, 0.129] | green | nominal 10%; 28 origins |
| tail_rate | above p90 | 0.126 | [0.0759, 0.183] | green | nominal 10%; 28 origins |
| median_error | raw p50 | 183.2 | [138.3, 230.4] | red | y - raw p50; the calibration pool's median (the p50 shift) is +109.9 MW |

## Data checks (vintage ledger)

| check | subject | value | band | zone | note |
|---|---|---|---|---|---|
| revisions_seen | load | 20.0 | [27.0, 28.0] | info | 20 day(s) revised by > 5% in the ledger; ages at revision 27-28 days, median change +13.2% |
| late_revision | load | 0 |  | green | no day older than 29 days changed in the latest run |
| final_level | load | 1.06 |  | green | mean of final days aged 30-43 / aged > 43; red below 0.85 |
| provisional | load | 0.844 |  | info | days aged 1-29 / final days aged 30-43: well below 1 means under-publication is active |
| final_gaps | load | 0 |  | green | every final day has 24 hours |
| weather_lag | temperature | 6 |  | green | newest day with temperature is 6 days old |

