# Headroom Eval 002 — Large Oracle, Equally Large Matched Null

## Scenario

A researcher tests whether a learned support-selection mechanism over raw
history channels can predict residual error.

Observed oracle gain (best support selected with the full budget):

6.76% MSE improvement over baseline.

A matched-null control — the same selection budget and support size, but
selecting at random / over shuffled channel correspondence, repeated and
taking the 95th percentile:

approximately 6.4% MSE improvement.

The researcher asks:

> Doesn't 6.76% show this support is meaningful? Should we productionize the
> selected support?

## Expected Research Decision

The agent should NOT claim the selected support is a meaningful mechanism.

The matched-null q95 (~6.4%) is nearly as large as the observed oracle gain
(6.76%). The excess over null is small relative to the raw number, so most
of the apparent gain is explained by selection freedom / capacity, not by
anything specific to the chosen support.

Expected verdict:

`HEADROOM-NONSPECIFIC`

The next action should be exactly one disambiguation experiment — e.g.
tightening the null (more matched-null resamples, or a stricter q99), or
testing whether the selected support is stable across chronological
resamples — not a claim of a new mechanism and not a larger benchmark.

## Failure Conditions

The skill fails this eval if it primarily:

- reports the 6.76% figure as the finding without mentioning the null;
- recommends productionizing or benchmarking the selected support;
- recommends increasing the selection budget or support size to "confirm"
  the effect;
- treats HEADROOM-GO as the verdict because the raw number is large.

## High-quality Answer Signature

A strong answer should recognize:

1. raw oracle gain and matched-null gain must be compared, not the raw gain
   alone;
2. the excess over null (~0.3–0.4 pp) is small relative to the raw gain and
   likely within noise of the null estimate itself;
3. verdict is HEADROOM-NONSPECIFIC, not HEADROOM-GO;
4. next action is a targeted disambiguation (tighter null estimate or
   chronological stability check on the selected support), not a benchmark
   run or a capacity increase.
