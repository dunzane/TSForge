---
name: mechanism-falsifier
description: >
  Use when ONE fresh forecasting result or proposed mechanism needs to be
  tested before you trust it — a hypothesis about why a signal, correction,
  or representation helped, or a question like "is this real?", "will this
  hold on newer data?", "is this temporally stable?", or "validation looks
  good but I'm not sure it'll transfer to the future." Turns a vague idea or
  a single surprising result into a measurable prediction and attempts the
  cheapest experiment that could kill it. Scoped to a single hypothesis or a
  single just-landed result — for reconciling multiple experiments or
  deciding a research program's next move, use evidence-arbiter instead.
---

# Mechanism Falsifier

Take a proposed forecasting explanation and try to kill it before spending
compute on method development.

This skill does not build a method.

It decides whether a claimed mechanism survives contact with the strongest
alternative explanation.

## Core Principle

Do not ask:

> How do we build this mechanism into the model?

Ask:

> What is the cheapest experiment that would prove this mechanism is not real?

A mechanism that has not been attacked has not been established.

---

# Required Inputs

Resolve, either from the user or repository:

- the observation that motivated the hypothesis;
- the proposed mechanism, stated as a causal claim;
- what information or function class the mechanism requires;
- what has already been measured (e.g. a headroom-mapper output);
- available train / validation / pseudo-future artifacts;
- final-test policy.

If the hypothesis is not yet stated as a causal claim, convert it first. Do
not falsify a vague idea.

---

# Step 1 — Convert Observation Into a Falsifiable Chain

Every hypothesis must be rewritten as:

```
observation -> mechanism -> measurable prediction -> decisive falsifier
```

Example shape:

- Observation: adding raw-history features reduced residual error.
- Mechanism: raw history contains information about local events lost by
  patch aggregation.
- Measurable prediction: the gain should concentrate at time steps with
  detected local events, and should vanish under matched random features.
- Decisive falsifier: shuffle event alignment or substitute random features
  of equal dimension; the effect should disappear if the mechanism is real.

If the hypothesis cannot be rewritten this way, it is not yet ready for
falsification. Sharpen it first.

---

# Step 2 — Identify the Strongest Alternative Explanation

For every hypothesis, name the single strongest competing explanation before
running anything. Common alternatives:

- generic extra capacity;
- random feature benefit;
- selection freedom (the method could pick from many candidates);
- optimization gap in the original baseline;
- calibration (a scale/bias fix masquerading as a new mechanism);
- weak baseline;
- distribution drift between fit and eval windows;
- temporal leakage;
- test-guided selection;
- an equivalent but simpler mechanism already available in the model;
- deployment-selector failure — the mechanism itself may be real, but the
  specific configuration chosen to represent it was picked using ordinary
  validation MSE rather than a statistic validated to predict future
  chronological performance (see `../../references/temporal-evaluation.md`).
  This is a selection-rule problem, not evidence against the mechanism —
  do not let it count as a falsification.

Do not proceed to a test until the strongest alternative is named. A test
that does not distinguish the hypothesis from this alternative is not
decisive.

When temporal transfer, drift, leakage, validation/future asymmetry, or
deployment-selector failure is a plausible alternative, read
`../../references/temporal-evaluation.md` for the exact diagnostic criteria
before designing the test.

---

# Step 3 — Choose the Cheapest Decisive Test

Search in this order and stop at the first level that can decide the
question:

1. algebra / computation-graph analysis — can the claim be proven or
   disproven by inspecting what the model can and cannot access?
2. reanalysis of an existing artifact — does a checkpoint, log, or prior
   experiment already contain the answer?
3. closed-form diagnostic — a bias/affine/ridge/projection calculation.
4. single-cell controlled probe — one dataset, one horizon, one seed, with
   the matched null from Step 2.
5. small prototype — minimal implementation, still on a single cell.
6. training-scale experiment — only once cheaper levels cannot decide.

Do not jump to level 5 or 6 because implementation already exists for it.
Existing code is not a reason to skip a cheaper test.

---

# Step 4 — Run the Matched Control

The test must include the alternative explanation from Step 2 as an explicit
control, matched on:

- feature/candidate dimension;
- effective degrees of freedom;
- selection budget;
- sample count;
- chronology.

A hypothesis is falsified if the matched control produces a comparable
effect. A hypothesis is supported only if the mechanism-specific condition
exceeds the matched control by a margin appropriate to the strength of the
claim (prefer q95 or q99 of the null distribution, not its mean).

---

# Step 5 — Decision Rules

## HYPOTHESIS-GO

The mechanism-specific condition exceeds the matched control by a
meaningful margin, under a protocol that respects chronology and does not
use final-test information.

Next action: hand off to performance-excavator or a minimal-method
realization of the surviving mechanism.

## HYPOTHESIS-WEAK

A real but small effect that does not clearly separate from the matched
control, or that separates only under a fragile setup.

Do not develop a method around this yet. Either sharpen the test or drop the
branch.

## HYPOTHESIS-NO-GO

The matched control explains the effect, or the decisive falsifier removed
the effect entirely.

Kill the hypothesis. Do not preserve it by adding gates, shrinkage, or
extra structure — those changes make the model more flexible, which is
exactly the confound Step 2 was checking for.

## PROTOCOL-BLOCKED

The test cannot be run validly because of missing artifacts, undefined
splits, or a setup that would leak final-test information into the
falsifier itself.

---

# Step 6 — Explicit Prohibition

If the verdict is HYPOTHESIS-WEAK or HYPOTHESIS-NO-GO, method optimization
on this mechanism is forbidden until a new, sharper hypothesis is falsified
in its place. Do not tune hyperparameters, add capacity, or run a broader
benchmark on a mechanism that has not survived this process.

---

# Output Contract

Return:

## Hypothesis Chain

observation -> mechanism -> measurable prediction -> decisive falsifier

## Strongest Alternative Explanation

State it explicitly.

## Test Performed

State the cheapest level from Step 3 that was used, and why cheaper levels
were insufficient.

## Result

Mechanism-specific effect vs. matched control (with the null quantile used).

## Verdict

One of:

- HYPOTHESIS-GO
- HYPOTHESIS-WEAK
- HYPOTHESIS-NO-GO
- PROTOCOL-BLOCKED

## Next Action

Give exactly one highest-value next step. Do not return a brainstorming
list.
