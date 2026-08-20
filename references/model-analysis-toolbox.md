# Model Analysis Toolbox

A catalog of diagnostic and interventional tools for testing scientific
claims about the internal behavior of a time-series forecasting model.

This reference does not decide which tool to use for a given question —
that decision belongs to `skills/model-mechanism-analyzer/SKILL.md`. This
file defines each tool, what it is for, and the guardrail that prevents its
most common misinterpretation.

## Hierarchy of Evidence

Tools below are not interchangeable in evidential strength. From weakest to
strongest:

```
descriptive statistic
< correlational representation diagnostic
< matched perturbation
< causal intervention
< intervention with performance consequence
```

- **Descriptive statistic** — a number computed on one artifact in
  isolation (e.g. a single stable-rank value). Says nothing without a
  comparison point.
- **Correlational representation diagnostic** — a comparison across
  layers/models/checkpoints (e.g. CKA, entropic rank). Shows association,
  not causal role.
- **Matched perturbation** — a controlled intervention compared against a
  matched null (e.g. random-direction ablation vs. the targeted ablation).
  Shows a component's role relative to a null, but not yet a claim about
  forecast quality.
- **Causal intervention** — an ablation or resampling whose effect on
  behavior is measured directly (e.g. does removing this head change the
  forecast trajectory at all?).
- **Intervention with performance consequence** — the intervention is
  shown to change a task-relevant metric (MSE/MAE/horizon-wise error),
  not just an internal activation. This is the only level that supports a
  claim about what a component contributes to forecasting performance.

A claim's evidential strength is capped by the weakest tool used to support
it. A CKA number (correlational) can motivate a hypothesis; it cannot
close it. Only an intervention with performance consequence closes a
causal-contribution claim.

---

## 1. Centered Kernel Alignment (CKA)

**Use:** compare representations across layers, models, or checkpoints.

**What it measures:** similarity of two representation matrices up to
rotation/isotropic scaling, via aligned kernel structure.

**Guardrails:**

- High CKA is not intrinsically good. It can reflect redundancy,
  under-training, or a trivial near-identity mapping just as easily as
  "good" feature learning.
- Low CKA is not intrinsically good. It can reflect noise, instability, or
  a broken layer just as easily as "diverse" feature learning.
- Interpret CKA only relative to paired controls (e.g. CKA of a shuffled or
  randomly initialized counterpart) or a depth profile across the whole
  network, never as a single number in isolation.
- Representation similarity is not causal importance. Two layers being
  similar (or dissimilar) says nothing on its own about whether either one
  matters to the forecast.

**Evidence level:** correlational representation diagnostic.

---

## 2. Direct Forecast Attribution (DFA)

Adapted from Direct Logit Attribution in language-model interpretability.

**Use:** determine where forecast structure emerges across depth.

**Method:** given an intermediate state `h_l` at layer `l`, apply the
model's actual downstream normalization/projection/head — wherever
shape-compatible — to produce an intermediate forecast `Y_l`. Compare `Y_l`
across depth using:

- MSE to the true target;
- distance to the final forecast `Y_L`;
- horizon-wise error (does structure emerge uniformly across the horizon,
  or concentrate at specific steps?);
- spectral structure (does periodic/frequency content appear before
  amplitude/level is correct, or vice versa?);
- Spearman shape distance (see tool 6) — captures trajectory-shape
  emergence separately from magnitude.

**Guardrail:** intermediate states were not necessarily trained for direct
decoding through the final head. A poor intermediate forecast does not
prove the layer lacks predictive information — it may hold information in
a form the final head is not shaped to read. DFA is diagnostic
(where structure becomes head-readable), not causal evidence
(what a layer contributes or could contribute).

**Evidence level:** correlational representation diagnostic (readable
structure across depth), not causal.

---

## 3. Component Ablation

**Use:** test causal necessity/contribution of a component under
intervention.

**Supported interventions:**

- zero ablation — set the component's output/contribution to zero;
- mean ablation — replace with its mean value over a reference
  distribution;
- activation resampling/shuffle (optional) — replace with a value drawn
  from a different input, breaking the specific input-output pairing while
  preserving the activation's marginal statistics.

**Targets:** attention head, MLP, block, residual branch, feature pathway.

**Guardrails:**

- Zero ablation may create off-distribution activations that the rest of
  the network was never trained to handle. A large effect from zero
  ablation may reflect distributional fragility, not the component's true
  functional role — pair with mean ablation or resampling when the claim
  matters.
- No degradation under ablation means "not individually necessary under
  this specific intervention," not "has no function." Redundant or
  distributed components can each show no effect individually while
  jointly mattering.

**Evidence level:** matched perturbation by default; causal intervention,
and causal intervention with performance consequence, when the ablation's
effect on a task-relevant metric (not just an internal activation) is
measured.

---

## 4. Stable Rank

**Definition:**

```
srank(A) = ||A||_F^2 / ||A||_2^2
```

(Frobenius norm squared over the squared spectral norm — the "effective"
number of singular directions an operator's energy is spread across.)

**Potential targets:** `W_Q W_K^T`, `W_V`/`W_O`-derived operators,
projection/readout operators.

**Use:** measure concentration of operator energy in singular directions —
a low stable rank means the operator's action is well-approximated by a
small number of directions; a high stable rank means energy is spread
broadly.

**Guardrail:** stable rank alone does NOT identify semantic function such
as periodicity, copying, smoothing, or redundancy. A low-stable-rank
operator could implement any of these, or none of them. Any semantic
function claim requires behavioral or interventional evidence (e.g.
ablating the low-rank subspace and checking the effect on forecasts with
known periodic structure) — stable rank only motivates the hypothesis.

**Evidence level:** descriptive statistic (single operator) or
correlational diagnostic (compared across layers/heads/checkpoints).

---

## 5. Entropic / Effective Rank

**Definition:** for normalized eigenvalues `p_i` of a Gram or covariance
matrix,

```
r_ent = exp(-sum_i p_i log p_i)
```

**Use:** measure effective directional diversity of a layer/head-output
Gram or covariance matrix.

**Important correction (do not reverse):**

- LOW entropic rank generally means stronger concentration/redundancy —
  output variance is dominated by few directions.
- HIGH entropic rank means more effective independent directions — output
  variance is spread across many directions.

**Guardrail:** entropic rank is a descriptive/correlational statistic
about directional spread, not a causal claim. High entropic rank does not
by itself mean "not redundant" in a functional sense, and low entropic
rank does not by itself mean "removable" — both require a matched
component ablation (tool 3) to confirm.

**Evidence level:** descriptive statistic / correlational diagnostic.

---

## 6. Spearman Structural Distance

**Definition:**

```
d = 1 - rho_s(y_a, y_b)
```

where `rho_s` is Spearman rank correlation between two forecast
trajectories (or a forecast and target).

**Use:** measure changes in trajectory ordering/shape that MSE/MAE may
hide — e.g. an intervention that shifts a forecast's level while
preserving its shape will show small Spearman distance but potentially
large MSE, and vice versa for an intervention that preserves level but
scrambles ordering.

**Guardrail:** always pair with a numeric magnitude metric such as MSE or
MAE. Spearman distance alone cannot distinguish "shape preserved, level
wrong" from "shape and level both preserved" — it is a shape-only lens and
must be read alongside a magnitude-only lens.

**Evidence level:** descriptive statistic, most useful as a paired
companion to MSE/MAE rather than standalone evidence.

---

## Forbidden Claims

None of the tools above license the following claims on their own. Each
requires a stronger evidence level than the named tool provides:

- "Higher CKA means better model." (CKA is correlational and uninterpretable
  without a paired control; it says nothing about task performance.)
- "Low stable rank proves a periodic head." (stable rank is descriptive;
  semantic function claims require behavioral/interventional evidence.)
- "High entropic rank means redundancy." (this reverses the definition —
  high entropic rank means directional diversity, i.e. the opposite of
  redundancy; and even correctly stated, redundancy claims need ablation.)
- "DFA proves causal contribution." (DFA is diagnostic about
  depth-emergence of head-readable structure, not a causal-contribution
  measurement.)
- "No zero-ablation loss means the component is useless." (absence of
  effect under one specific intervention does not establish absence of
  function — see the Component Ablation guardrail.)
