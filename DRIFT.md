# GridCast drift and data checks

Written by `gridcast.monitoring.drift` at 2026-12-19 13:23 UTC. Thresholds:
`configs/monitoring.toml`. Feature and target drift compare the recent window with
the same season in the training years (before 2026-10-01), as
anomalies from the seasonal average; they are amber at most, because unusual
inputs are a reason to look, not evidence of worse forecasts.

## Feature drift (weather inputs)

| check | subject | value | band | zone | note |
|---|---|---|---|---|---|
| shift | temperature_2m | -1.83 | [-2.05, 1.77] | green | 2026-11-15 to 2026-12-12; percentile 7% of 273 same-season reference windows (~10 independent) |
| support | temperature_2m | 0.0119 |  | green | 2026-11-15 to 2026-12-12; 8 of 672 hours outside the seasonal training range |
| shift | shortwave_radiation | 0.0544 | [-8.88, 4.83] | green | 2026-11-15 to 2026-12-12; percentile 65% of 273 same-season reference windows (~10 independent) |
| support | shortwave_radiation | 0 |  | green | 2026-11-15 to 2026-12-12; 0 of 672 hours outside the seasonal training range |
| shift | wind_speed_10m | -2.89 | [-5.69, 6.31] | green | 2026-11-15 to 2026-12-12; percentile 28% of 273 same-season reference windows (~10 independent) |
| support | wind_speed_10m | 0.0565 |  | amber | 2026-11-15 to 2026-12-12; 38 of 672 hours outside the seasonal training range |

## Target drift (load)

| check | subject | value | band | zone | note |
|---|---|---|---|---|---|
| shift | load_mw | 1,043.6 | [-606.2, 670.2] | amber_unprecedented | 2026-10-22 to 2026-11-18; percentile 100% of 273 same-season reference windows (~10 independent) |
| support | load_mw | 0.149 |  | amber | 2026-10-22 to 2026-11-18; 100 of 672 hours outside the seasonal training range |

## Concept drift (residuals of the served model)

| check | subject | value | band | zone | note |
|---|---|---|---|---|---|
| tail_rate | below p10 | 0.0685 | [0.0432, 0.0967] | amber_low | nominal 10%; 28 origins |
| tail_rate | above p90 | 0.128 | [0.0818, 0.177] | green | nominal 10%; 28 origins |
| median_error | raw p50 | 125.9 | [70.7, 188.8] | green | y - raw p50; the calibration pool's median (the p50 shift) is +109.9 MW |

## Data checks (vintage ledger)

| check | subject | value | band | zone | note |
|---|---|---|---|---|---|
| revisions_seen | load | 46.0 | [27.0, 28.0] | info | 46 day(s) revised by > 5% in the ledger; ages at revision 27-28 days, median change +14.6% |
| late_revision | load | 0 |  | green | no day older than 29 days changed in the latest run |
| final_level | load | 1.05 |  | green | mean of final days aged 30-43 / aged > 43; red below 0.85 |
| provisional | load | 0.819 |  | info | days aged 1-29 / final days aged 30-43: well below 1 means under-publication is active |
| final_gaps | load | 0 |  | green | every final day has 24 hours |
| weather_lag | temperature | 5 |  | green | newest day with temperature is 5 days old |

