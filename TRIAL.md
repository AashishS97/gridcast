# Trial: serving-2026-10-27 (challenger) vs the champion

Written 2026-12-12 23:12 UTC. Paired comparison on origins from 2026-10-27
(the challenger's cutoff), both models scored against the same final actuals.
Mean pinball over p10/p50/p90; decide after 14 pairs, end at 28; non-inferiority margin +2%.

**Decision: wait** -- undecided after 17 paired origins (band -2.8% to +5.1%); trial runs to 28

- paired origins: 17
- mean pinball: champion 76.58, challenger 77.53 MW
- challenger relative to champion: +1.2% (95% band -2.8% to +5.1%)
- 80% coverage: challenger 82.8% (green), champion zone green

Promotion = merging the pull request that sets `train_cutoff` in
`configs/serving.toml`; CI then deploys this bundle. Rollback = revert that
commit: every bundle stays an immutable release.
