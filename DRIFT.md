# GridCast drift and data checks

Written by `gridcast.monitoring.drift` at 2026-12-31 15:26 UTC. Thresholds:
`configs/monitoring.toml`. Feature and target drift compare the recent window with
the same season in the training years (before 2026-10-01), as
anomalies from the seasonal average; they are amber at most, because unusual
inputs are a reason to look, not evidence of worse forecasts.

## Feature drift (weather inputs)

| check | subject | value | band | zone | note |
|---|---|---|---|---|---|
| shift | temperature_2m | 0.528 | [-2.13, 1.78] | green | 2026-11-27 to 2026-12-24; percentile 75% of 273 same-season reference windows (~10 independent) |
| support | temperature_2m | 0.00595 |  | green | 2026-11-27 to 2026-12-24; 4 of 672 hours outside the seasonal training range |
| shift | shortwave_radiation | -3.23 | [-6.14, 4.83] | green | 2026-11-27 to 2026-12-24; percentile 24% of 273 same-season reference windows (~10 independent) |
| support | shortwave_radiation | 0 |  | green | 2026-11-27 to 2026-12-24; 0 of 672 hours outside the seasonal training range |
| shift | wind_speed_10m | -3.08 | [-5.88, 6.46] | green | 2026-11-27 to 2026-12-24; percentile 34% of 273 same-season reference windows (~10 independent) |
| support | wind_speed_10m | 0.0506 |  | amber | 2026-11-27 to 2026-12-24; 34 of 672 hours outside the seasonal training range |

## Target drift (load)

| check | subject | value | band | zone | note |
|---|---|---|---|---|---|
| shift | load_mw | 1,341.0 | [-697.1, 722.5] | amber_unprecedented | 2026-11-04 to 2026-12-01; percentile 100% of 273 same-season reference windows (~10 independent) |
| support | load_mw | 0.287 |  | amber | 2026-11-04 to 2026-12-01; 193 of 672 hours outside the seasonal training range |

## Concept drift (residuals of the served model)

| check | subject | value | band | zone | note |
|---|---|---|---|---|---|
| tail_rate | below p10 | 0.0789 | [0.0431, 0.119] | green | nominal 10%; 28 origins |
| tail_rate | above p90 | 0.161 | [0.106, 0.22] | amber_high | nominal 10%; 28 origins |
| median_error | raw p50 | 139.6 | [65.4, 239.8] | green | y - raw p50; the calibration pool's median (the p50 shift) is +109.9 MW |

## Data checks (vintage ledger)

| check | subject | value | band | zone | note |
|---|---|---|---|---|---|
| revisions_seen | load | 70.0 | [26.0, 28.0] | info | 70 day(s) revised by > 5% in the ledger; ages at revision 26-28 days, median change +14.3% |
| late_revision | load | 0 |  | green | no day older than 29 days changed in the latest run |
| final_level | load | 1.07 |  | green | mean of final days aged 30-43 / aged > 43; red below 0.85 |
| provisional | load | 0.724 |  | info | days aged 1-29 / final days aged 30-43: well below 1 means under-publication is active |
| final_gaps | load | 0 |  | green | every final day has 24 hours |
| weather_lag | temperature | 6 |  | green | newest day with temperature is 6 days old |

