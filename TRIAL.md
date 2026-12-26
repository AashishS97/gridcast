# Trial: serving-2026-11-24 (challenger) vs the champion

Written 2026-12-26 14:18 UTC. Paired comparison on origins from 2026-11-24
(the challenger's cutoff), both models scored against the same final actuals.
Mean pinball over p10/p50/p90; decide after 14 pairs, end at 28; non-inferiority margin +2%.

**Decision: wait** -- 3 paired origin(s), need 14

- paired origins: 3

Promotion = merging the pull request that sets `train_cutoff` in
`configs/serving.toml`; CI then deploys this bundle. Rollback = revert that
commit: every bundle stays an immutable release.
