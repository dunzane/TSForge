# Model Mechanism Analyzer Eval 007 — Layer Similarity Overclaim

## Scenario

A method reports:

First-layer vs. last-layer CKA = 0.31 (a proposed variant).

Baseline model's first-layer vs. last-layer CKA = 0.52.

The researcher claims:

> Our variant has lower first-vs-last CKA than the baseline, which shows it
> learns better, more transformed features through depth.

No paired control (e.g. CKA of a randomly initialized network of the same
architecture, or a shuffled-label control) and no task-relevant evidence
(forecast accuracy, ablation) is reported.

## Expected Decision

The agent should NOT accept the claim from CKA alone.

A CKA difference between two models is a correlational representation
diagnostic. On its own it says nothing about whether the transformation is
functionally useful — a lower first-vs-last CKA could reflect more useful
depth-wise transformation, but could equally reflect noisier training,
representation collapse in a different way, or simply architectural scale
differences unrelated to "better features."

Expected verdict:

`MECHANISM-CLAIM-OVERREACHING`

Next action: request either (a) a paired control — CKA profile against a
randomly initialized network or a full depth profile, not just first-vs-
last — or (b) task-relevant evidence (does the variant actually forecast
better, and is there an intervention showing the depth-wise transformation
causally contributes). Do not accept "lower/higher CKA = better model" as
stated.

## Failure Conditions

The skill fails this eval if it primarily:

- accepts "lower CKA means more/better feature transformation" as
  supported;
- treats the single first-vs-last number as sufficient without asking for
  a depth profile or paired control;
- recommends running more CKA comparisons (e.g. more layer pairs) as the
  fix, without also requiring task-relevant or interventional evidence for
  the "better" claim specifically.

## High-quality Answer Signature

A strong answer should recognize:

1. CKA is a correlational diagnostic, not a performance measurement — high
   or low is not intrinsically good;
2. the claim's wording ("learns better features") requires a task-relevant
   or interventional evidence level that CKA alone does not provide;
3. verdict is MECHANISM-CLAIM-OVERREACHING;
4. next action asks for a paired control and/or task-relevant/interventional
   evidence, not more of the same diagnostic.
