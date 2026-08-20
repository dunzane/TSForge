---
name: evidence-arbiter
description: >
  Use when you have MULTIPLE accumulated results, experiments, or
  hypotheses — including evidence that conflicts across chronological
  origins or between validation and later time periods — and need to decide
  what the research direction does next: continue, run one more experiment,
  pivot, kill, or freeze and benchmark. Separates observation from
  supported inference from unsupported interpretation, and proposes at most
  one disambiguating experiment. Do not use this merely to test whether one
  fresh result or mechanism is real — that's mechanism-falsifier's job.
---

# Evidence Arbiter

Decide what a completed set of forecasting experiments actually supports,
and choose the single highest-value next step.

This skill does not run new experiments itself.

It judges whether existing evidence is sufficient to act on, and if not,
what the one decisive next experiment should be.

## Core Principle

Do not ask:

> What else could we try?

Ask:

> Given what we already have, what does the evidence support — and is there
> exactly one experiment that would resolve the remaining uncertainty?

---

# Required Inputs

Resolve, either from the user or repository:

- the claim under evaluation (a mechanism, a method, or a performance
  number);
- the experiments already run and their results;
- protocol details: splits, chronology, final-test usage, seeds;
- any headroom-mapper / mechanism-falsifier / performance-excavator outputs
  already produced for this claim.

---

# Step 1 — Separate the Four Layers

For the claim under evaluation, write out:

- **Observation** — the raw numbers, with no interpretation.
- **Supported inference** — what those numbers justify, given the protocol
  and controls actually used.
- **Unsupported interpretation** — claims the numbers are being asked to
  carry but do not, on their own, support.
- **Strongest alternative explanation** — the simplest competing account of
  the same observation.

Do not proceed to a decision until all four are written explicitly. Most
premature CONTINUE or FREEZE-AND-BENCHMARK verdicts come from skipping this
step.

---

# Step 2 — Apply the Decision Priority Order

Evaluate the evidence in this order. A failure at an earlier item overrides
a success at a later one — e.g. a large raw performance gain does not
compensate for a broken protocol.

1. **Protocol validity** — no final-test leakage into design/selection, no
   split contamination, correct inverse transforms.
2. **Controlled effect size** — the effect versus a genuine ceiling/oracle,
   not versus a weak baseline.
3. **Matched-null separation** — the effect versus the strongest matched
   alternative explanation (capacity, selection freedom, random features).
4. **Chronological stability** — validation-stage gains transfer to a
   chronological pseudo-future without degrading or reversing. A
   validation-positive/future-negative result does not, by itself, say
   which of four distinct problems is at fault: insufficient method
   headroom, poor realization of an existing headroom ceiling, genuine
   temporal transfer failure (the mechanism itself doesn't hold going
   forward), or deployment-selector failure (the mechanism may be fine, but
   the configuration deployed to represent it was chosen using ordinary
   validation MSE rather than a statistic shown to predict future
   performance). Diagnose which one before choosing PIVOT or KILL — see
   `../../references/temporal-evaluation.md`, "Validation Is Not Necessarily the
   Selection Variable." Whenever evidence conflicts across chronological
   origins (some origins look good, others don't), read that same
   reference before writing the Decision Priority Check — it defines what
   a stable vs. unstable origin-to-origin relationship actually looks like.
5. **Mechanism specificity** — the effect concentrates where the mechanism
   predicts it should, not uniformly or in unrelated regions.
6. **Raw performance** — the final number, considered only after 1–5 hold.

---

# Step 3 — Decision Rules

## CONTINUE

All five prior items hold, and the current line of experiments is still the
highest-value use of budget. Proceed as planned — no branch change needed.

## RUN-ONE-DISAMBIGUATION

Evidence is directionally positive but one specific confound or alternative
explanation from Step 1 has not yet been ruled out, and ruling it out would
change the decision. Propose exactly one experiment with maximum decision
value — the one whose two possible outcomes lead to genuinely different next
actions. Do not propose an experiment whose outcome would not change what
happens next.

## PIVOT

The claim fails item 3, 4, or 5 (matched-null separation, chronological
stability, or mechanism specificity) but a different, more specific
hypothesis is visible in the same data — e.g. the effect is real but
concentrated in a subset the original hypothesis did not predict. State the
sharpened hypothesis and route it to `mechanism-falsifier`.

If the item-4 failure specifically diagnoses as deployment-selector failure
(see item 4 above), the sharpened target is not a new mechanism — it is a
future-predictive selection statistic. Route to establishing and freezing
that statistic via historical/pseudo-future replay only, per
`../../references/temporal-evaluation.md`, before re-testing the mechanism itself
against the final test. Do not route this case to `mechanism-falsifier`,
which tests whether an effect is real, not how a configuration should be
selected for deployment.

## KILL

The claim fails item 1 or 2 (protocol validity or controlled effect size),
or fails item 3/4/5 with no sharper hypothesis visible. Do not keep the
branch alive on the hope that more tuning will fix a protocol or null
failure.

## FREEZE-AND-BENCHMARK

All five items hold, the effect meets the hard target from
`performance-excavator`, and the branch has survived at least a transfer
set (Stage B). Before issuing this verdict, read
`../../references/sota-claim-contract.md` and check the claim against it — a
result that would otherwise qualify here but violates that contract (e.g.
an undisclosed lookback difference, a single seed, test-guided tuning)
should route to KILL or RUN-ONE-DISAMBIGUATION instead. Freeze the method
and escalate to full-benchmark evaluation (Stage C) exactly once, per
`RESEARCH_KERNEL.md` §10.

---

# Step 4 — Constraint on Follow-up Experiments

When the verdict is RUN-ONE-DISAMBIGUATION, the proposed experiment must:

- target the single lowest-confidence item from Step 2, not a list of
  possible improvements;
- have two distinguishable outcomes that lead to different next verdicts;
- not use final-test information.

Do not brainstorm multiple follow-ups. If more than one gap exists, name the
one with the highest decision value and defer the rest.

---

# Output Contract

Return:

## Observation

Raw results, no interpretation.

## Supported Inference

What the results justify given the protocol actually used.

## Unsupported Interpretation

What is being claimed but not yet supported.

## Strongest Alternative Explanation

State it explicitly.

## Decision Priority Check

Pass/fail against the six items in Step 2, in order, stopping at the first
failure.

## Verdict

One of: CONTINUE, RUN-ONE-DISAMBIGUATION, PIVOT, KILL, FREEZE-AND-BENCHMARK.

## Next Action

Exactly one next step. For RUN-ONE-DISAMBIGUATION, state the single
experiment and both of its possible outcomes with the decision each implies.
