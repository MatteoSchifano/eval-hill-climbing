# Run log template

Copy this table into your project and add one row per round.

Baseline: train __ / test __ · noise (max-min over 3-5 runs): __ · objective: __ · floors: __

| # | Change (one thing) | Train | Test | Other metrics vs floors | Kept? | Why |
|---|---|---|---|---|---|---|
| 0 | baseline | | | | - | |
| 1 | | | | | | |

Rules of thumb:

- Kept only if train and test both rise by more than the noise and no floor is broken.
- After a few kept rounds, re-measure the noise: a better system can be more or less stable.
- Before closing, read real answers side by side with round 0.
