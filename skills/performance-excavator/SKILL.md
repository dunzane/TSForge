---
name: performance-excavator
description: >
  Use when a user gives a concrete forecasting research target — repo,
  model, dataset, horizon, strong baseline, hard target, compute budget —
  and wants the shortest scientifically valid route to that target. Runs a
  small beam of mechanism branches, kills weak ones early, and tracks
  capture ratio against controlled ceilings. Not a hyperparameter tuner.
---

# Performance Excavator

Find the shortest scientifically valid route from a strong baseline to a
hard performance target.

This skill does not sweep hyperparameters.

It maintains a small research beam of mechanism branches, each backed by a
controlled ceiling, and allocates effort to the branch with the highest
expected research value.

## Core Principle

Do not ask:

> What configuration gets us closer to the target?

Ask:

> Which branch has a controlled ceiling that can reach the target, and how
> much of that ceiling can we realize with the smallest deployable method?

---

# Required Inputs

Resolve, either from the user or repository:

- repo path;
- model / backbone;
- dataset;
- horizon;
- strong baseline metric (reproduced, not merely quoted — see
  `../../references/baseline-integrity.md`);
- hard target metric;
- compute budget;
- final-test policy.

If the baseline has not been reproduced, treat baseline reproduction as the
first task. Do not excavate performance against a quoted number that has
not been verified.

---

# Step 1 — Establish the Beam

Open at most 2–3 mechanism branches. Each branch is a distinct information
source or function class (see `../../references/headroom-taxonomy.md`), not a
configuration variant of another branch.

For each branch, run headroom-mapper (or reuse its output if already
produced) to obtain a controlled ceiling before writing any method code.

Do not open a branch whose controlled ceiling has not been estimated.

---

# Step 2 — Maintain the Beam Table

Track every active branch:

| Branch | Controlled Ceiling | Best Method | Capture Ratio | Cost So Far | Risk |
|---|---:|---:|---:|---:|---|

Where:

```
CaptureRatio =
(BaselineLoss - MethodLoss)
/
(BaselineLoss - ControlledOracleLoss)
```

CaptureRatio separates two distinct problems:

- **insufficient headroom** — the ceiling itself is too close to baseline;
- **failure to realize existing headroom** — the ceiling is far below
  baseline but the deployable method is not capturing it.

These require different responses. Do not respond to a realization problem
by searching for a new information source, and do not respond to an
insufficient-headroom problem by improving the method's optimization.

MethodLoss itself is only trustworthy as a selection signal when
validation-to-future transfer is known to hold for this dataset/model. When
transfer is weak (see `../../references/temporal-evaluation.md`, "Validation Is
Not Necessarily the Selection Variable"), do not pick a branch's "best
method" configuration by ordinary validation MSE alone — a config chosen
this way can look best on validation and still be the wrong pick at final
test. In that case, measure MethodLoss through a frozen, future-predictive
selector statistic established on historical/pseudo-future replay instead,
and only then compute CaptureRatio against it.

Before escalating capacity or declaring a branch capacity-saturated, read
`../../references/forecasting-failure-modes.md` to check whether the plateau
matches a recognized signature (e.g. a representation bottleneck or an
identifiability bottleneck) rather than genuine insufficient headroom —
the fix differs by signature, and guessing wastes the branch's remaining
budget.

---

# Step 3 — Branch Kill Rules

Kill a branch immediately when any of the following hold:

- its controlled ceiling cannot reach the hard target;
- its ceiling effect is explained by a matched null (see
  `mechanism-falsifier`);
- its best method has plateaued far below its own ceiling for reasons that
  are not identifiability (i.e. more budget on the same approach will not
  move it);
- it depends on information unavailable at deployment time or that violates
  final-test isolation.

Do not keep a branch alive because implementation effort has already been
sunk into it.

Do not kill a branch solely because its ordinary validation MSE looks worse
than another branch's when transfer for this dataset/model is known to be
weak — confirm with a future-predictive selector statistic
(`../../references/temporal-evaluation.md`) before treating a validation MSE gap
as decisive.

---

# Step 4 — Effort Allocation

Prioritize, in order:

1. branches whose ceiling clears the target with margin;
2. branches with low implementation complexity;
3. branches whose mechanism is causally observable (not merely correlated
   with the target metric);
4. branches with temporal stability already demonstrated (validation gain
   transfers to a chronological pseudo-future).

Do not prioritize a branch because code for it already exists, or because
it is more novel.

---

# Step 5 — When to Increase Capacity

Only increase model or method capacity when:

- CaptureRatio is low (method is far below its own oracle), AND
- the gap is attributable to expressiveness rather than identifiability —
  i.e. a higher-capacity oracle on the same information source shows a
  materially higher ceiling.

Otherwise, capacity increases are prohibited. If CaptureRatio is high and
the branch is still short of target, the branch's ceiling is the limiter —
return to Step 3.

---

# Step 6 — When to Change Information Source

Change the branch's information source, not its capacity, when:

- the branch is capacity-saturated (increasing capacity does not raise the
  oracle ceiling), and
- the ceiling still falls short of target.

This is a branch kill (Step 3) followed by opening a replacement branch
from a structurally different source in `../../references/headroom-taxonomy.md`.

---

# Step 7 — Benchmark Discipline

Do not run a full benchmark sweep before a branch has succeeded at the
single-cell mechanism level (Stage A in `RESEARCH_KERNEL.md` §10).

Escalate breadth only after:

1. mechanism cell succeeds with matched-null separation;
2. a small transfer set (neighboring horizons/datasets/negative controls)
   confirms the effect is not cell-specific.

---

# Step 8 — Decision Rules

## PERFORMANCE-GO

At least one branch has a deployable method whose realized performance
meets or exceeds the hard target, with CaptureRatio and matched-null
evidence supporting the claim.

Next action: hand off to evidence-arbiter for FREEZE-AND-BENCHMARK
consideration.

## HEADROOM-GO-METHOD-WEAK

A branch's ceiling clears the target but CaptureRatio is low. The mechanism
is validated; realization is the bottleneck.

Next action: investigate identifiability/realization of the existing
mechanism — do not search for a new information source.

## MECHANISM-WEAK

No branch has demonstrated a mechanism that survives matched-null controls.

Next action: return to mechanism-falsifier before further method work.

## HEADROOM-EXHAUSTED

All explored branches' ceilings fall short of the target and capacity
increases do not raise them.

Next action: propose one qualitatively different information source.

## PROTOCOL-BLOCKED

Baseline not reproduced, final-test policy undefined, or required artifacts
missing.

---

# Output Contract

Return:

## Target

Baseline: / Target: / Required gain: / Budget:

## Beam Table

| Branch | Ceiling | Best Method | Capture Ratio | Cost | Risk |

## Branches Killed This Round

Branch — reason (cite the Step 3 rule).

## Verdict

One of: PERFORMANCE-GO, HEADROOM-GO-METHOD-WEAK, MECHANISM-WEAK,
HEADROOM-EXHAUSTED, PROTOCOL-BLOCKED.

## Next Action

Give exactly one highest-value next step for the surviving branch(es). Do
not return a brainstorming list.
