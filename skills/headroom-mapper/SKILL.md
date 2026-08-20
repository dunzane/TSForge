---
name: headroom-mapper
description: >
  Use when a time-series forecasting method is weak, stuck, or being extended,
  and the next question is where enough predictive headroom can exist to reach
  a specified performance target — or when you need to check whether a
  reported/quoted baseline is actually trustworthy before treating it as the
  bar to beat. Measure controlled ceilings across plausible information
  sources and function classes before method optimization.
---

# Headroom Mapper

Determine where meaningful forecasting improvement can physically come from
before spending compute on method development.

This skill does not optimize a method.

It decides which source of information or function class is worth optimizing.

## Core Principle

Do not ask:

> How can we improve the current module?

Ask:

> Which currently unavailable or unused predictive information contains enough
> controlled headroom to reach the target?

The search unit is an information/mechanism source, not a hyperparameter.

---

# Required Inputs

Resolve, either from the user or repository:

- repository path;
- model / backbone;
- dataset;
- forecasting horizon;
- current strong baseline metric;
- target metric or required relative improvement;
- available checkpoint;
- allowed train / validation / pseudo-future data;
- final-test policy;
- compute budget.

If a target effect size is not explicit, ask for one before performing a large
search.

Do not silently redefine success based on the result.

---

# Step 1 — Validate the Question

Before mapping headroom, verify that the requested improvement is measured
against a meaningful baseline.

Check only enough to detect obvious blockers:

- correct checkpoint;
- correct dataset/split;
- correct horizon;
- correct metric;
- correct normalization/inverse transform;
- no obvious baseline mismatch.

If the baseline itself is questionable, return:

`BASELINE-AUDIT-REQUIRED`

Do not continue into mechanism search.

---

# Step 2 — Convert the Target Into a Hard Ceiling Requirement

Example:

Baseline MSE = 0.443

Required improvement = 5%

Target MSE:

0.443 × 0.95 = 0.42085

Every candidate information source must therefore demonstrate a controlled
ceiling capable of reaching approximately 0.421 or lower.

A 1–2% oracle is not promising when the required paper-level effect is 5%.

Do not optimize below the required ceiling.

---

# Step 3 — Identify Distinct Sources of Headroom

Construct the smallest relevant headroom map.

Do NOT mechanically test every category below. Choose only sources that are
scientifically plausible for the current model.

| Category | Core question | Notation |
|---|---|---|
| A. Output-space headroom | Can the existing forecast itself expose recoverable error (calibration/readout slack)? | `Y0 -> R` |
| B. Representation headroom | Does the frozen latent representation retain predictive residual information the original head doesn't use? Do not confuse an optimization gap with a new mechanism. | `h -> R` |
| C. Raw-history complement | Does raw `X` contain residual-predictive information the controlled `h` probe doesn't? | `(h, X) -> R`, tested incrementally as `h` vs. `h + X_complement` |
| D. Discarded preprocessing state | Did normalization/patching/aggregation/differencing remove a variable that still matters? Only test variables actually removed or constrained by the computation graph. | — |
| E. Temporal feedback headroom | Do matured historical forecast errors, available at forecast origin, predict current error? Respect delayed feedback. | `past residuals -> current correction` |
| F. Local functional response headroom | Does the trained forecaster's local response contain useful correction directions even when its point forecast doesn't? | `J_f(X) v`, via directional JVP/finite differences |
| G. Forecast disagreement headroom | Do independent forecasts contain complementary predictive information? Keep separate from single-model representation research — do not accidentally turn a single-model question into an ensemble one. | `Y0^(1), ..., Y0^(m) -> R` |

For any category on your shortlist, read the matching section of
`../../references/headroom-taxonomy.md` before running its ceiling test in Step 4
— it carries the full signature, examples, and interpretation guardrails
for that class. Do not read the whole reference up front; only the classes
you're actually considering.

---

# Step 4 — Use the Cheapest Controlled Ceiling

For each candidate source, search in this order:

1. algebraic/computation-graph analysis;
2. reanalysis of existing frozen artifacts;
3. scalar or low-dimensional closed-form oracle;
4. structured linear probe;
5. low-rank probe;
6. only then small learned diagnostic.

Do not start with a neural network if a ridge or projection can answer the
headroom question.

The purpose of the diagnostic is to estimate available performance space, not
to produce the final method.

---

# Step 5 — Match the Null

A headroom result is valid only relative to an appropriate null.

Match as many as relevant:

- feature dimension;
- effective degrees of freedom;
- candidate count;
- support size;
- regularization budget;
- sample count;
- chronology;
- selection freedom.

Common nulls:

- shuffled X/R correspondence;
- random features;
- random projections;
- random support of equal size;
- chronology-destroyed historical candidates;
- capacity-matched generic heads.

If matched null explains the gain, the source has not demonstrated meaningful
headroom.

---

# Step 6 — Separate Three Quantities

Always distinguish:

## Raw oracle gain

How much improvement can the flexible diagnostic obtain?

## Null gain

How much would matched flexibility obtain without the proposed information?

## Mechanism-specific excess

MechanismExcess =
ObservedOracleGain - NullQuantile

Prefer q95 or q99 depending on the strength of the claim.

Do not call raw oracle gain "available information" if matched null is nearly
as large.

---

# Step 7 — Rank Surviving Headroom Sources

Maintain a compact table:

| Source | Controlled Ceiling | Excess vs Null | Deployable? | Complexity | Status |
|---|---:|---:|---|---|---|

Rank sources by:

1. ability to exceed the hard target;
2. separation from matched null;
3. causal availability;
4. simplicity;
5. temporal stability;
6. expected method capture.

Do not rank by novelty or narrative elegance before the effect exists.

---

# Step 8 — Decision Rules

Use one of these verdicts.

## HEADROOM-GO

A controlled source:

- can reach the required target;
- materially exceeds matched null;
- uses information available under the intended deployment setting.

Next action:

invoke a mechanism-specific falsifier or minimal method realization.

---

## HEADROOM-WEAK

There is a real signal, but its controlled ceiling is below the required target.

Do not spend large compute optimizing it.

---

## HEADROOM-NONSPECIFIC

Raw oracle is large, but matched null/capacity explains most of the effect.

Investigate capacity or selection freedom before claiming a mechanism.

---

## HEADROOM-EXHAUSTED

Plausible controlled sources tested so far cannot reach the required target.

Do not continue tuning the current path.

Propose a qualitatively different information source or model assumption.

---

## PROTOCOL-BLOCKED

A valid decision cannot be made because of:

- missing checkpoint;
- unresolved split;
- test contamination;
- unavailable artifact;
- baseline mismatch.

---

# Step 9 — Stop Rules

Stop a branch immediately when:

- its controlled ceiling is below the hard performance target;
- the effect is explained by matched null;
- it depends on unavailable future information;
- it merely re-solves an under-optimized baseline;
- the proposed information is already contained in the controlled representation;
- the experiment requires final-test selection.

Do not rescue a weak branch with:

- more gates;
- more shrinkage;
- more experts;
- more ranks;
- more hyperparameters;

unless a larger controlled ceiling already demonstrates unused headroom.

---

# Output Contract

Return:

## Target

Baseline:
Target:
Required gain:

## Headroom Map

| Source | Ceiling | Null | Excess | Status |

## Best Surviving Source

State exactly what information/function class contains the strongest controlled
headroom.

## Strongest Alternative Explanation

State the simplest remaining explanation.

## Verdict

One of:

- BASELINE-AUDIT-REQUIRED
- HEADROOM-GO
- HEADROOM-WEAK
- HEADROOM-NONSPECIFIC
- HEADROOM-EXHAUSTED
- PROTOCOL-BLOCKED

## Next Action

Give exactly one highest-value next experiment or method step.

Do not return a brainstorming list.
