# Trial: serving-2026-10-27 (challenger) vs the champion

Written 2026-12-12 00:38 UTC. Paired comparison on origins from 2026-10-27
(the challenger's cutoff), both models scored against the same final actuals.
Mean pinball over p10/p50/p90; decide after 14 pairs, end at 28; non-inferiority margin +2%.

**Decision: wait** -- undecided after 16 paired origins (band -0.9% to +5.8%); trial runs to 28

- paired origins: 16
- mean pinball: champion 77.25, challenger 79.12 MW
- challenger relative to champion: +2.4% (95% band -0.9% to +5.8%)
- 80% coverage: challenger 82.3% (green), champion zone green

Promotion = merging the pull request that sets `train_cutoff` in
`configs/serving.toml`; CI then deploys this bundle. Rollback = revert that
commit: every bundle stays an immutable release.
