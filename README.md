# GridCast daily shadow log

Written by `.github/workflows/daily.yml` on `main`. Forecasts are retrospective
(~30 days behind): ENTSO-E NL actual load is provisional for ~28 days, so the
serving gates refuse anything newer. Each forecast is scored once its own
target day is final. Scores are of the served, conformally calibrated forecast.

## Latest run

- run at: 2026-12-02 04:46 UTC, status `ok`
- artifact: `lgbm_quantile_2026-10-01`
- data vintage: 2026-12-02 03:00 UTC (provisional from 2026-11-03 03:00)
- servable origins: 34, newest 2026-11-03
- this run: 2 new forecast(s), 2 new score(s)

## Shadow evaluation so far

| metric | value |
|---|---|
| origins scored | 33 (2026-10-01 to 2026-11-02) |
| MAE p50 (MW) | 261.3 |
| mean pinball (MW) | 89.9 |
| 80% interval coverage | 80.6% (target 80%) |
| mean interval width (MW) | 908 |

These are the served (calibrated) quantiles. For comparisons with the backtest
and calibration-pool baselines (which are raw, pre-calibration), rolling windows
with uncertainty bands, and the per-hour breakdown, see ACCURACY.md.

Every origin weighs equally (24 hours each). A few dozen origins is a small
sample: read coverage with a margin of several points.
