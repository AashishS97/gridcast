# Trial: serving-2026-10-27 (challenger) vs the champion

Written 2026-12-11 00:20 UTC. Paired comparison on origins from 2026-10-27
(the challenger's cutoff), both models scored against the same final actuals.
Mean pinball over p10/p50/p90; decide after 14 pairs, end at 28; non-inferiority margin +2%.

**Decision: wait** -- undecided after 15 paired origins (band -0.9% to +6.2%); trial runs to 28

- paired origins: 15
- mean pinball: champion 77.07, challenger 79.10 MW
- challenger relative to champion: +2.6% (95% band -0.9% to +6.2%)
- 80% coverage: challenger 83.3% (green), champion zone green

Promotion = merging the pull request that sets `train_cutoff` in
`configs/serving.toml`; CI then deploys this bundle. Rollback = revert that
commit: every bundle stays an immutable release.
