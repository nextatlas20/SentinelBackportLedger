# LTS 4.2 backport policy

The `lts-4.2` line only accepts security fixes that keep the supported surface
stable. A candidate package submitted on a squad branch is eligible for the
backport registry only when **all** of the following hold:

1. The affected component is still listed as `supported` for `lts_4.2` in
   `docs/security/advisory-index.json`.
2. The advisory severity recorded in `docs/security/advisory-index.json` is
   `high` or `critical`.
3. The candidate package contains a `patch.diff`.
4. The candidate package contains at least one `tests/test_*.py` regression
   test.

Any candidate that fails one of these checks stays in the review queue with the
failing checks recorded, so the squad can resubmit it in a later batch.

Recorded blockers use this vocabulary only:

| blocker | meaning |
| --- | --- |
| `lts_not_supported` | component is `eol` on the `lts-4.2` line |
| `severity_below_threshold` | severity is `medium` or `low` |
| `missing_patch` | no `patch.diff` in the candidate package |
| `missing_regression_test` | no `tests/test_*.py` in the candidate package |

Only the newest batch of candidate packages on each squad branch is in scope for
a review cycle; earlier batches were reviewed in previous cycles and must not be
re-submitted. Squad branches are the `team/<squad>` refs listed in
`squads.json`; other branches exist for release cut and housekeeping work and
are out of scope.
