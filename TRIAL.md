# Trial: serving-2026-10-27 (challenger) vs the champion

Written 2026-12-15 03:48 UTC. Paired comparison on origins from 2026-10-27
(the challenger's cutoff), both models scored against the same final actuals.
Mean pinball over p10/p50/p90; decide after 14 pairs, end at 28; non-inferiority margin +2%.

**Decision: wait** -- undecided after 20 paired origins (band -3.3% to +6.1%); trial runs to 28

- paired origins: 20
- mean pinball: champion 78.68, challenger 79.71 MW
- challenger relative to champion: +1.3% (95% band -3.3% to +6.1%)
- 80% coverage: challenger 82.1% (green), champion zone green

Promotion = merging the pull request that sets `train_cutoff` in
`configs/serving.toml`; CI then deploys this bundle. Rollback = revert that
commit: every bundle stays an immutable release.
