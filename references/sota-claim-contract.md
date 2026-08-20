# SOTA Claim Contract

Define SOTA-grade as:

```
strong baseline + fair protocol + reproducible gain + mechanism-specific evidence
```

All four are required. A lower leaderboard number alone is not a SOTA-grade
claim.

## Strong baseline

The baseline must pass `baseline-integrity.md` — reproduced (not merely
quoted), correctly configured, and checked against a trivial baseline.

## Fair protocol

The comparison must hold constant, or explicitly disclose any difference
in:

- lookback window length;
- extra covariates or side information not available to the baseline;
- extra training compute or extra training data;
- test usage anywhere upstream of the reported number;
- number of seeds and whether variance is reported;
- dataset selection (all standard benchmarks reported, not a subset chosen
  post hoc).

## Reproducible gain

The gain must survive:

- multiple seeds, not a single favorable run;
- the datasets/horizons where the mechanism is expected to apply, not only
  the cells where it happened to work (cherry-picking);
- a chronological pseudo-future, per `temporal-evaluation.md`.

## Mechanism-specific evidence

The gain must be attributable to the claimed mechanism, not to a confound.
This requires the matched-null separation from `mechanism-falsifier` and the
decision-priority check from the `evidence-arbiter` skill.

## Reject pseudo-SOTA caused by

- longer lookback without disclosure;
- extra covariates without disclosure;
- extra training compute without disclosure;
- a weak or under-optimized baseline;
- test tuning (any hyperparameter, architecture, or selection choice made
  using test-set feedback);
- a single seed with no variance reporting;
- cherry-picked datasets or horizons;
- oracle actions presented as if a deployable method produced them;
- inconsistent inverse scaling between the proposed method and the
  baseline;
- a quoted baseline that does not match a local reproduction, with the
  discrepancy unexplained.

## How this contract is used

`evidence-arbiter` checks this contract before returning
`FREEZE-AND-BENCHMARK`. A result that would otherwise look positive but
violates any item here should be routed to `KILL` or
`RUN-ONE-DISAMBIGUATION`, not passed through as a claim.
