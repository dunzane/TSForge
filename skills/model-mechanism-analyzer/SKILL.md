---
name: model-mechanism-analyzer
description: >
  Use when a scientific claim is made about a forecasting model's internal
  behavior — representation similarity, where a forecast emerges, whether a
  component matters causally, whether an operator is low-dimensional, or
  whether heads/layers are redundant. Chooses the smallest diagnostic or
  intervention from the model-analysis toolbox that can directly test the
  claim, and blocks the tool's most common overclaim.
---

# Model Mechanism Analyzer

Given a scientific claim about a forecasting model's internal behavior,
choose the smallest diagnostic or intervention that can directly test that
claim.

This skill does not run a battery of tools. It routes one specific claim to
one specific tool (or a minimal tool + confirmation pair), and enforces the
evidence-level ceiling that tool can support.

## Core Principle

Do not ask:

> Which interpretability tools should we apply to this model?

Ask:

> What is the exact causal or structural claim being made, and what is the
> smallest tool whose evidence level actually supports that claim?

The search unit is a claim-to-tool mapping, not a battery of metrics. See
`../../references/model-analysis-toolbox.md` for full tool definitions and the
hierarchy of evidence they belong to.

---

# Required Inputs

Resolve, either from the user or repository:

- the exact claim under test, stated as a sentence about model internals
  (not a vague "let's look at the representations");
- the artifacts available (checkpoints, hooks, whether gradients/JVPs are
  accessible, whether the model can be run with modified activations);
- whether the claim is about representation structure, causal necessity,
  operator geometry, or forecast emergence;
- whether a task-relevant metric (MSE/MAE/horizon-wise error) can be
  measured under intervention, or only an internal activation can.

If the claim is not yet stated as a specific, testable sentence, sharpen it
first. "Do the representations look interesting?" is not a claim; "layer 8
is more similar to the final layer than layer 4 is" is a claim.

---

# Step 1 — Classify the Claim

Route the claim to exactly one of the following question types. If a claim
spans more than one type, split it and handle each separately.

## Representation similarity?

> Are two representations (across layers, models, checkpoints) similar or
> dissimilar?

-> **CKA**, read against a paired control (random/shuffled counterpart) or
a full depth profile, never as a single number.

## Where does the forecast emerge?

> At what depth does the model's internal state become sufficient to
> produce something close to the final forecast?

-> **Direct Forecast Attribution (DFA)**, decoding each intermediate state
through the model's actual downstream head where shape-compatible.

## Does a component causally matter?

> Does removing/replacing this head/MLP/block/branch/pathway change
> behavior or performance?

-> **Component Ablation** (zero, mean, and/or resampling), matched against
the alternative-explanation risks in Step 3.

## Is an operator intrinsically low-dimensional?

> Does this weight operator concentrate its action in a small number of
> directions?

-> **Stable Rank** on the specific operator named in the claim.

## Are heads/layers directionally redundant?

> Do several heads/layers produce highly similar, low-diversity outputs?

-> **Entropic/Effective Rank** first (descriptive), then **confirm with
component ablation** before any removability claim. Entropic rank alone
never licenses a redundancy or removability conclusion.

## Did an intervention preserve trajectory structure?

> After an ablation/perturbation, is the forecast's shape preserved even if
> its magnitude changed (or vice versa)?

-> **Spearman Structural Distance**, always paired with MSE/MAE — never
reported alone.

Do not run a tool that was not selected by this classification. A claim
about causal necessity is not answered by CKA; a claim about representation
similarity is not answered by ablation.

---

# Step 2 — Identify the Claim's Required Evidence Level

Before running anything, state which level of `../../references/model-analysis-
toolbox.md`'s hierarchy the claim actually requires:

```
descriptive statistic
< correlational representation diagnostic
< matched perturbation
< causal intervention
< intervention with performance consequence
```

- A claim phrased as "X is associated with / correlates with / looks like
  Y" only requires a correlational diagnostic (CKA, DFA, stable rank,
  entropic rank).
- A claim phrased as "X causes / is necessary for / contributes to Y"
  requires at minimum a causal intervention, and if Y is a performance
  claim ("...contributes to forecast accuracy"), requires an intervention
  with performance consequence.

If the claim's phrasing requires a higher evidence level than the tool
selected in Step 1 can provide on its own, either downgrade the claim's
wording to what the tool actually supports, or add the confirming tool
(usually component ablation) needed to reach the required level.

---

# Step 3 — Identify the Strongest Alternative Explanation

For every result, name the strongest competing explanation before
interpreting it as support for the claim:

- for CKA: is the similarity/dissimilarity driven by scale, isotropic
  rotation, or a trivial near-identity/near-constant mapping rather than
  anything semantically meaningful?
- for DFA: is a poor intermediate forecast explained by the state simply
  being in a form the final head cannot read, rather than by an absence of
  predictive information?
- for ablation: is an effect (or lack of one) explained by off-distribution
  activations (zero ablation) rather than by the component's true role? Is
  a null effect explained by redundancy across other components rather
  than by the ablated component having no function?
- for stable/entropic rank: is a low or high value explained by generic
  training dynamics (e.g. weight decay, normalization) rather than by a
  specific semantic function?
- for Spearman distance: is a shape-preserved result masking a large
  magnitude shift, or vice versa?

A result that has not been checked against its own tool's guardrail (see
`model-analysis-toolbox.md`) is not yet interpretable.

---

# Step 4 — Choose the Smallest Sufficient Test

Prefer, in order, whichever is sufficient to reach the evidence level from
Step 2:

1. a single descriptive statistic on existing artifacts (stable rank,
   entropic rank on an already-computed Gram/covariance matrix);
2. a correlational diagnostic with a paired control (CKA vs. shuffled
   baseline; DFA across depth);
3. a matched perturbation (ablation vs. a matched null such as random-
   direction or random-component ablation of equal magnitude/count);
4. a causal intervention measured on an internal activation;
5. a causal intervention measured on a task-relevant metric.

Do not run level 5 (full intervention-with-performance-consequence,
typically the most expensive) when the claim only requires level 2 or 3.
Do not stop at level 2 when the claim's own wording requires level 4 or 5.

---

# Step 5 — Decision Rules

## MECHANISM-CLAIM-SUPPORTED

The selected tool's evidence level meets or exceeds what the claim's
wording requires (Step 2), the result survives the alternative explanation
from Step 3, and — for any causal-necessity or redundancy claim — a
component ablation confirms it.

Next action: the claim may be stated at the evidence level actually
achieved. State that level explicitly in any write-up.

## MECHANISM-CLAIM-OVERREACHING

The tool used only supports a lower evidence level than the claim's
wording requires (e.g. a redundancy claim resting on entropic rank alone,
a causal-contribution claim resting on DFA alone, a "better model" claim
resting on CKA alone).

Next action: either downgrade the claim's wording to match the evidence
actually obtained, or run the one additional confirming test (usually
component ablation) needed to close the gap. Do not publish or act on the
overreaching version of the claim.

## MECHANISM-CLAIM-NULL

The selected tool, run at the appropriate evidence level with its matched
control, shows no meaningful effect.

Next action: report the null result as evidence against the claim as
stated. Do not re-run the same tool with different hyperparameters hoping
for a different answer; if the claim is still plausible, propose a
different tool from Step 1's classification, not a re-run of the same one.

## PROTOCOL-BLOCKED

The claim cannot be tested because the required artifacts, hooks, or
intervention access are unavailable (e.g. gradients not accessible for a
functional-response-style claim, no ability to run the model with modified
activations for an ablation claim).

---

# Step 6 — Explicit Prohibitions

Regardless of results, never state or accept any of the following (see
`model-analysis-toolbox.md`, "Forbidden Claims" for the full list and
rationale):

- "higher CKA means better model";
- "low stable rank proves [a specific semantic function, e.g. a periodic
  head]";
- "high entropic rank means redundancy" (this also reverses the
  definition — see the toolbox reference);
- "DFA proves causal contribution";
- "no zero-ablation loss means the component is useless".

If a draft claim matches the shape of one of these, it is
MECHANISM-CLAIM-OVERREACHING regardless of how strong the underlying number
looks.

---

# Output Contract

Return:

## Claim Under Test

State the exact sentence being tested.

## Question Type

One of: representation similarity / forecast emergence / causal necessity /
operator dimensionality / directional redundancy / trajectory structure.

## Tool(s) Selected

Name the tool(s) from `model-analysis-toolbox.md`, and the smallest
sufficient level from Step 4.

## Required vs. Achieved Evidence Level

State both explicitly, per Step 2.

## Strongest Alternative Explanation

State it, and whether the result survives it.

## Verdict

One of:

- MECHANISM-CLAIM-SUPPORTED
- MECHANISM-CLAIM-OVERREACHING
- MECHANISM-CLAIM-NULL
- PROTOCOL-BLOCKED

## Next Action

Give exactly one highest-value next step. Do not return a brainstorming
list of tools to try.
