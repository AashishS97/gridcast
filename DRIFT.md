# GridCast drift and data checks

Written by `gridcast.monitoring.drift` at 2026-12-20 13:33 UTC. Thresholds:
`configs/monitoring.toml`. Feature and target drift compare the recent window with
the same season in the training years (before 2026-10-01), as
anomalies from the seasonal average; they are amber at most, because unusual
inputs are a reason to look, not evidence of worse forecasts.

## Feature drift (weather inputs)

| check | subject | value | band | zone | note |
|---|---|---|---|---|---|
| shift | temperature_2m | -1.66 | [-2.08, 1.77] | green | 2026-11-16 to 2026-12-13; percentile 9% of 273 same-season reference windows (~10 independent) |
| support | temperature_2m | 0.0119 |  | green | 2026-11-16 to 2026-12-13; 8 of 672 hours outside the seasonal training range |
| shift | shortwave_radiation | 0.374 | [-8.44, 4.83] | green | 2026-11-16 to 2026-12-13; percentile 69% of 273 same-season reference windows (~10 independent) |
| support | shortwave_radiation | 0 |  | green | 2026-11-16 to 2026-12-13; 0 of 672 hours outside the seasonal training range |
| shift | wind_speed_10m | -2.78 | [-5.69, 6.31] | green | 2026-11-16 to 2026-12-13; percentile 30% of 273 same-season reference windows (~10 independent) |
| support | wind_speed_10m | 0.0565 |  | amber | 2026-11-16 to 2026-12-13; 38 of 672 hours outside the seasonal training range |

## Target drift (load)

| check | subject | value | band | zone | note |
|---|---|---|---|---|---|
| shift | load_mw | 1,022.7 | [-607.6, 670.2] | amber_unprecedented | 2026-10-24 to 2026-11-20; percentile 100% of 273 same-season reference windows (~10 independent) |
| support | load_mw | 0.122 |  | amber | 2026-10-24 to 2026-11-20; 82 of 672 hours outside the seasonal training range |

## Concept drift (residuals of the served model)

| check | subject | value | band | zone | note |
|---|---|---|---|---|---|
| tail_rate | below p10 | 0.0848 | [0.0536, 0.121] | green | nominal 10%; 28 origins |
| tail_rate | above p90 | 0.103 | [0.061, 0.149] | green | nominal 10%; 28 origins |
| median_error | raw p50 | 114.4 | [53.6, 166.2] | green | y - raw p50; the calibration pool's median (the p50 shift) is +109.9 MW |

## Data checks (vintage ledger)

| check | subject | value | band | zone | note |
|---|---|---|---|---|---|
| revisions_seen | load | 48.0 | [26.0, 28.0] | info | 48 day(s) revised by > 5% in the ledger; ages at revision 26-28 days, median change +14.3% |
| late_revision | load | 0 |  | green | no day older than 29 days changed in the latest run |
| final_level | load | 1.05 |  | green | mean of final days aged 30-43 / aged > 43; red below 0.85 |
| provisional | load | 0.805 |  | info | days aged 1-29 / final days aged 30-43: well below 1 means under-publication is active |
| final_gaps | load | 0 |  | green | every final day has 24 hours |
| weather_lag | temperature | 6 |  | green | newest day with temperature is 6 days old |

