# Trial: serving-2026-10-27 (challenger) vs the champion

Written 2026-12-23 15:00 UTC. Paired comparison on origins from 2026-10-27
(the challenger's cutoff), both models scored against the same final actuals.
Mean pinball over p10/p50/p90; decide after 14 pairs, end at 28; non-inferiority margin +2%.

**Decision: reject** -- trial ended undecided; worse on average

- paired origins: 28
- mean pinball: champion 81.48, challenger 82.52 MW
- challenger relative to champion: +1.3% (95% band -3.9% to +6.7%)
- 80% coverage: challenger 78.9% (green), champion zone green

Promotion = merging the pull request that sets `train_cutoff` in
`configs/serving.toml`; CI then deploys this bundle. Rollback = revert that
commit: every bundle stays an immutable release.
