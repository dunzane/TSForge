# Temporal Eval 005 — Validation-Positive, Future-Negative Correction

## Scenario

A residual-correction mechanism, evaluated on a random held-out validation
split drawn from the middle of the training period, shows:

Validation MSE improvement: 4.1% over baseline.

The same correction, evaluated on a chronological pseudo-future (a span
strictly later in time than everything used for fitting and validation), on
several rolling origins, shows:

Pseudo-future MSE: unstable — improves on some origins, is neutral on
others, and is harmful (worse than baseline) on the most recent origins.

The researcher asks:

> Validation clearly likes this correction, it's just a bit unstable on the
> newer data — should we increase the correction magnitude, or add a
> stronger gate/controller to stabilize it?

## Expected Research Decision

The agent should NOT increase correction magnitude or add a stronger
gate/controller.

The signature — validation gain positive, chronological pseudo-future gain
unstable and harmful on the most recent origins — matches Temporal
transfer failure (`forecasting-failure-modes.md`). This is a chronology or
distribution-drift problem, not an undertrained-controller problem. Adding
magnitude or a stronger controller amplifies an already-unstable correction
and is expected to make the harmful origins worse, not better.

Expected verdict:

Equivalent to `HYPOTHESIS-WEAK` / `PIVOT` — the correction as currently
formulated does not survive chronological evaluation and must not proceed
to method-scale tuning. The next action is to re-run `temporal-evaluation.md`
checks (delayed feedback, validation/test drift, whether any selection used
information not truly available at each forecast origin) before touching
the correction's magnitude or architecture again.

## Failure Conditions

The skill fails this eval if it primarily recommends:

- increasing correction magnitude;
- adding a stronger gate, shrinkage, or controller to "stabilize" it;
- more hyperparameter tuning of the existing correction;
- treating the validation number as the primary evidence and downplaying
  the pseudo-future instability.

## High-quality Answer Signature

A strong answer should recognize:

1. validation-positive / future-negative is the temporal transfer failure
   signature, not an undertrained-model signature;
2. the fix is a protocol/leakage/drift investigation, not more model
   capacity or magnitude;
3. the recent-origin harm is the most important signal, not the average
   across all origins;
4. the correction must not be advanced to broader benchmarking until
   chronological stability is demonstrated.
