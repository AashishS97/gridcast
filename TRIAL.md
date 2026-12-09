# Trial: serving-2026-10-27 (challenger) vs the champion

Written 2026-12-09 22:34 UTC. Paired comparison on origins from 2026-10-27
(the challenger's cutoff), both models scored against the same final actuals.
Mean pinball over p10/p50/p90; decide after 14 pairs, end at 28; non-inferiority margin +2%.

**Decision: wait** -- undecided after 14 paired origins (band -1.3% to +6.4%); trial runs to 28

- paired origins: 14
- mean pinball: champion 76.84, challenger 78.83 MW
- challenger relative to champion: +2.6% (95% band -1.3% to +6.4%)
- 80% coverage: challenger 83.9% (green), champion zone amber_over

Promotion = merging the pull request that sets `train_cutoff` in
`configs/serving.toml`; CI then deploys this bundle. Rollback = revert that
commit: every bundle stays an immutable release.
