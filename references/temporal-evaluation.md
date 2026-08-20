# Temporal Evaluation

Time-series forecasting has evaluation failure modes that do not occur in
i.i.d. settings. Ordinary cross-validation intuition is not safe here.

## Chronology

Any information used to design, select, or tune a method must be available
strictly before the forecast origin it is applied to. This includes:

- feature/support selection;
- rank or capacity selection;
- regularization strength;
- checkpoint selection;
- early-stopping decisions.

If any of these were chosen using data at or after the point they are
applied to, the result is contaminated regardless of how the final metric
is computed.

## Target overlap

Multi-step and direct-forecasting targets often overlap in time (e.g.
overlapping windows in a rolling evaluation). Overlapping targets are not
independent samples — treat variance estimates and significance claims with
this in mind, and do not let overlap silently inflate apparent sample size.

## Rolling origins

Prefer evaluating across multiple forecast origins (rolling-origin
evaluation) over a single train/test split when the budget allows. A method
that wins at one origin and loses at neighboring origins has not
demonstrated stability.

## Pseudo-futures

Before touching the real final test, construct a chronological
pseudo-future: a held-out span later in time than everything used for
design and tuning, but still earlier than the frozen final test. Use it to
check that gains observed during development transfer forward in time.

```
history -> chronological pseudo-future -> protocol freeze -> final test once
```

A method that performs well on randomly-held-out data from the middle of
the training period, but poorly on a chronologically later pseudo-future,
has a temporal transfer failure — see `forecasting-failure-modes.md`.

## Delayed feedback

Some mechanisms (e.g. temporal-adaptation headroom using past residuals)
depend on residuals that "mature" — i.e. become known — only after some
delay. Only use residuals that would actually be available at the forecast
origin under the deployment protocol. Do not use a residual from time t to
correct a forecast made at time t if that residual would not be observable
until t + k under real deployment.

## Ordinary random CV dangers

Random k-fold cross-validation across time steps:

- breaks chronology, allowing future information to leak into training folds
  that precede it in real time;
- treats overlapping-target samples as independent;
- can make a temporally unstable method look stable, because random splits
  average over instabilities that a chronological evaluation would expose.

Do not use random CV as a substitute for chronological evaluation when
making GO/NO-GO decisions. It may still be useful for pure hyperparameter
noise estimation once the mechanism and protocol are already validated.

## Validation/test temporal drift

If the validation window and test window are far apart in time, or span a
regime change (e.g. a structural break in the series), a method tuned on
validation may not transfer to test even without any leakage. Check the
temporal gap and, where feasible, verify stability across it using a
pseudo-future rather than assuming transfer.

## Protocol freeze

Once a method's design, hyperparameters, and stopping criteria are decided
using train/validation/pseudo-future data, freeze them. The final test is
then run exactly once. If the frozen method fails on the final test, that
failure is itself evidence — it must not trigger another round of tuning
against the same final test.

## Validation Is Not Necessarily the Selection Variable

In time-series forecasting, validation and future/test performance can be
asymmetric because the data distribution changes along time.

Therefore:

validation improvement != reliable future improvement

A method should not be rejected or selected solely because its ordinary
validation MSE is better or worse.

The relevant question is:

> Which test-free statistic predicts whether the method will improve the next
> unseen temporal segment?

### Future-Predictive Selection Metric

Let A_t be a statistic available at historical origin t.

Let:

Delta_t =
MSE_method(t_future) - MSE_baseline(t_future)

be the realized future performance difference on a later chronological block.

A valid deployment selector should establish, using historical/pseudo-future
origins only, that A_t has a stable relationship with Delta_t.

Useful evidence includes:

- sign consistency;
- Spearman rank correlation;
- Pearson correlation when a linear relation is plausible;
- monotonic performance across bins of A;
- stability across origins;
- stability across seeds/cells when relevant.

The final test must not be used to discover, tune, or choose A.

Correct protocol:

historical origins
-> compute A
-> observe later pseudo-future MSE
-> validate A-to-future relationship
-> freeze selector
-> evaluate final test once

### Important distinction

A poor validation MSE does not by itself imply that a method cannot improve the
future test period.

Likewise, a strong validation MSE does not imply that the method will transfer.

The failure mode is not necessarily the method itself.

It may be the selection rule.

Therefore always distinguish:

1. method headroom;
2. method realization;
3. temporal transfer;
4. deployment selection.

These are separate research problems.
