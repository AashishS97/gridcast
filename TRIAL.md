# Trial: serving-2026-10-27 (challenger) vs the champion

Written 2026-12-17 14:29 UTC. Paired comparison on origins from 2026-10-27
(the challenger's cutoff), both models scored against the same final actuals.
Mean pinball over p10/p50/p90; decide after 14 pairs, end at 28; non-inferiority margin +2%.

**Decision: wait** -- undecided after 22 paired origins (band -4.9% to +4.8%); trial runs to 28

- paired origins: 22
- mean pinball: champion 79.71, challenger 79.64 MW
- challenger relative to champion: -0.1% (95% band -4.9% to +4.8%)
- 80% coverage: challenger 82.0% (green), champion zone green

Promotion = merging the pull request that sets `train_cutoff` in
`configs/serving.toml`; CI then deploys this bundle. Rollback = revert that
commit: every bundle stays an immutable release.
