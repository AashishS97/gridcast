# Trial: serving-2026-10-27 (challenger) vs the champion

Written 2026-12-19 13:23 UTC. Paired comparison on origins from 2026-10-27
(the challenger's cutoff), both models scored against the same final actuals.
Mean pinball over p10/p50/p90; decide after 14 pairs, end at 28; non-inferiority margin +2%.

**Decision: wait** -- undecided after 23 paired origins (band -4.1% to +5.7%); trial runs to 28

- paired origins: 23
- mean pinball: champion 79.05, challenger 79.60 MW
- challenger relative to champion: +0.7% (95% band -4.1% to +5.7%)
- 80% coverage: challenger 81.0% (green), champion zone green

Promotion = merging the pull request that sets `train_cutoff` in
`configs/serving.toml`; CI then deploys this bundle. Rollback = revert that
commit: every bundle stays an immutable release.
