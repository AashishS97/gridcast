# GridCast daily shadow log

Written by `.github/workflows/daily.yml` on `main`. Forecasts are retrospective
(~30 days behind): ENTSO-E NL actual load is provisional for ~28 days, so the
serving gates refuse anything newer. Each forecast is scored once its own
target day is final. Scores are of the served, conformally calibrated forecast.

## Latest run

- run at: 2027-01-01 16:20 UTC, status `ok`
- artifact: `lgbm_quantile_2026-11-24`
- data vintage: 2027-01-01 14:00 UTC (provisional from 2026-12-03 14:00)
- servable origins: 10, newest 2026-12-03
- this run: 1 new forecast(s), 1 new score(s)

## Shadow evaluation so far

| metric | value |
|---|---|
| origins scored | 9 (2026-11-24 to 2026-12-02) |
| MAE p50 (MW) | 376.7 |
| mean pinball (MW) | 124.5 |
| 80% interval coverage | 64.8% (target 80%) |
| mean interval width (MW) | 891 |

These are the served (calibrated) quantiles. For comparisons with the backtest
and calibration-pool baselines (which are raw, pre-calibration), rolling windows
with uncertainty bands, and the per-hour breakdown, see ACCURACY.md.

Every origin weighs equally (24 hours each). A few dozen origins is a small
sample: read coverage with a margin of several points.
