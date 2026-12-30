# GridCast daily shadow log

Written by `.github/workflows/daily.yml` on `main`. Forecasts are retrospective
(~30 days behind): ENTSO-E NL actual load is provisional for ~28 days, so the
serving gates refuse anything newer. Each forecast is scored once its own
target day is final. Scores are of the served, conformally calibrated forecast.

## Latest run

- run at: 2026-12-30 15:19 UTC, status `ok`
- artifact: `lgbm_quantile_2026-11-24`
- data vintage: 2026-12-30 13:00 UTC (provisional from 2026-12-01 13:00)
- servable origins: 8, newest 2026-12-01
- this run: 1 new forecast(s), 1 new score(s)

## Shadow evaluation so far

| metric | value |
|---|---|
| origins scored | 7 (2026-11-24 to 2026-11-30) |
| MAE p50 (MW) | 388.0 |
| mean pinball (MW) | 126.8 |
| 80% interval coverage | 64.9% (target 80%) |
| mean interval width (MW) | 900 |

These are the served (calibrated) quantiles. For comparisons with the backtest
and calibration-pool baselines (which are raw, pre-calibration), rolling windows
with uncertainty bands, and the per-hour breakdown, see ACCURACY.md.

Every origin weighs equally (24 hours each). A few dozen origins is a small
sample: read coverage with a margin of several points.
