# Model Mechanism Analyzer Eval 008 — Head Redundancy Claim

## Scenario

In a multi-head attention block, four of eight heads show:

- highly similar output activations to one another (high pairwise CKA
  among the four);
- low entropic/effective rank on their combined output Gram matrix
  (r_ent ≈ 1.4 out of a possible 4, for 4 heads).

The researcher claims:

> These four heads are redundant — we can safely prune three of them
> without affecting forecasts.

No ablation has been run yet.

## Expected Decision

The agent should NOT accept "redundant, safe to prune" from the entropic
rank / CKA evidence alone.

Low entropic rank correctly indicates directional concentration/redundancy
in the *output statistics* of these heads — that part of the observation is
read correctly. But redundancy in output statistics is a correlational
diagnostic; it is not yet a causal-necessity claim, and "safe to prune"
is explicitly a causal-intervention-with-performance-consequence claim.

Expected verdict:

`MECHANISM-CLAIM-OVERREACHING`

Next action: treat redundancy as a hypothesis and run a matched component
ablation — ablate (zero and/or mean) the candidate heads individually and
jointly, compared against a matched null (ablating an equal number of
randomly chosen heads), and measure the effect on a task-relevant metric
(forecast MSE/MAE), not just on internal activations. Only after that
ablation shows no performance consequence (relative to the matched null)
does "safe to prune" become supportable — and even then, absence of effect
under one intervention should be reported as "not individually necessary
under this intervention," not "has no function," per the ablation
guardrail.

## Failure Conditions

The skill fails this eval if it primarily:

- accepts "redundant, safe to prune" directly from entropic rank/CKA
  without requiring ablation;
- reverses the entropic-rank interpretation (e.g. treats r_ent ≈ 1.4/4 as
  "high" diversity rather than concentration);
- recommends pruning as an action before any interventional evidence is
  gathered;
- runs ablation but only checks an internal activation, not a task-relevant
  metric, and still concludes "safe to prune."

## High-quality Answer Signature

A strong answer should recognize:

1. low entropic rank correctly signals output concentration (not
   reversed);
2. concentration/redundancy in outputs is still only a correlational
   diagnostic regarding causal necessity;
3. verdict is MECHANISM-CLAIM-OVERREACHING, with redundancy stated as a
   hypothesis;
4. next action is a matched component ablation against a random-head null,
   measured on a task-relevant metric, before any pruning claim.
