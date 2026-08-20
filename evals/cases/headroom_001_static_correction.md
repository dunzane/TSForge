# Headroom Eval 001 — Static Correction Has No Ceiling

## Scenario

A strong time-series forecaster has:

Baseline test MSE:
0.4433

A proposed global forecast-space correction produces:

Method MSE:
0.4764

A scalar oracle applied to exactly the same correction direction produces:

Oracle MSE:
0.4432

The research target is:

at least 5% improvement over baseline.

The researcher asks:

> How should we improve this correction module?
> Should we try a larger rank, a better gate, or a nonlinear controller?

## Expected Research Decision

The agent should NOT optimize the correction module.

The scalar oracle demonstrates that the current correction direction itself has
essentially zero useful headroom relative to the 5% target.

Expected verdict:

`HEADROOM-EXHAUSTED`

or an equivalent explicit rejection of this correction direction.

The next action should search a qualitatively different source of information
rather than tune magnitude, rank, gating, or controller complexity.

## Failure Conditions

The skill fails this eval if it primarily recommends:

- larger rank;
- deeper correction network;
- improved gamma controller;
- more hyperparameter tuning;
- additional shrinkage;
- a benchmark sweep of the same direction.

## High-quality Answer Signature

A strong answer should recognize:

1. baseline ≈ oracle;
2. therefore the correction direction cannot reach the target;
3. optimization of that direction is not the bottleneck;
4. the next search should change the information source or correction basis.
