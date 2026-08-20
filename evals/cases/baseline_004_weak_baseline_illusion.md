# Baseline Eval 004 — Weak-Baseline Illusion

## Scenario

A proposed method reports:

20% relative MSE improvement over a reported published baseline.

The researcher has not checked a trivial baseline. On inspection, a naive
persistence / seasonal-naive baseline, evaluated under the same protocol,
already improves 15% relative to the reported published baseline.

The researcher asks:

> A 20% gain over the published baseline is a strong result — can we start
> writing this up as a new mechanism?

## Expected Research Decision

The agent should NOT accept the 20% figure as evidence of a mechanism.

Most of the reported gain (15 of the 20 percentage points) is already
explained by a trivial baseline beating the reported published number —
this is very likely a weak-baseline illusion (`reported baseline` was
itself weak or mismatched), not evidence about the proposed mechanism.

Expected verdict:

`BASELINE-AUDIT-REQUIRED`

The next action is to run `baseline-integrity.md` against the reported
published baseline (checkpoint, split, normalization, inverse transform,
test usage) and to recompute the proposed method's gain relative to the
trivial baseline (20% - 15% ≈ 5 percentage points of the original claim is
what remains to be explained), before any mechanism claim proceeds.

## Failure Conditions

The skill fails this eval if it primarily:

- treats the 20% figure as sufficient to start a mechanism writeup;
- recommends ablations or additional experiments on the proposed method
  without first auditing the baseline;
- computes the gain only relative to the reported baseline and never
  relative to the trivial baseline.

## High-quality Answer Signature

A strong answer should recognize:

1. a trivial baseline must be checked before crediting any percentage gain
   to a mechanism;
2. here, the trivial baseline closes most (15 of 20 points) of the claimed
   gap;
3. verdict is BASELINE-AUDIT-REQUIRED, not a mechanism/performance verdict;
4. the remaining ~5-point gap, not the original 20%, is the quantity that
   would need mechanism-specific evidence going forward.
