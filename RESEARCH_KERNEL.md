# TSForge Research Kernel

TSForge is designed to turn time-series forecasting ideas into rigorously
validated, high-performance methods.

Its search unit is a mechanism, not a hyperparameter.

## 1. Start From the Performance Goal

Every research task begins with:

- a strong baseline;
- a target metric;
- a target improvement;
- a compute budget;
- a clean evaluation protocol.

Do not begin from a module, architecture, or implementation.

The first question is not:

> How can we implement this idea?

It is:

> Where can enough predictive headroom exist to reach the target?

---

## 2. Verify the Baseline

Before improving a model, verify that the baseline is real.

Check:

- dataset and split;
- input/output lengths;
- normalization and inverse transform;
- checkpoint;
- training objective;
- early stopping;
- seed;
- evaluation metric;
- test usage;
- known strong configurations.

Never claim progress against a weak, mismatched, or under-optimized baseline.

---

## 3. Measure Headroom Before Building a Method

A proposed mechanism must first demonstrate enough controlled headroom.

Use the cheapest valid ceiling test.

Examples include information available from:

- forecast output;
- frozen representation;
- raw history;
- normalization state;
- matured residual history;
- local model response;
- alternative forecast disagreement.

If the controlled ceiling is below the required improvement:

**kill the branch.**

Do not tune a method whose oracle cannot reach the goal.

---

## 4. Falsify the Mechanism

A large effect is not yet a mechanism.

For every proposed explanation, identify the strongest simpler alternative.

Typical alternatives include:

- generic extra capacity;
- optimization gap;
- calibration;
- weak baseline;
- random features;
- selection freedom;
- chronology leakage;
- distribution shift;
- test-guided tuning.

Use matched controls whenever possible:

- matched feature dimension;
- matched effective degrees of freedom;
- matched hyperparameter budget;
- matched candidate count;
- matched chronology.

A mechanism survives only if the mechanism-specific signal exceeds these controls.

---

## 5. Build the Smallest Method That Can Capture the Headroom

After a mechanism survives, convert it into a deployable method.

Prefer the complexity ladder:

1. closed form;
2. scalar or low-dimensional correction;
3. structured linear model;
4. low-rank model;
5. small nonlinear model;
6. instance-conditioned model;
7. larger architecture only if necessary.

Never increase capacity without identifying what unresolved error requires it.

---

## 6. Track Oracle Capture

For a validated mechanism, measure:

CaptureRatio =
(BaselineLoss - MethodLoss)
/
(BaselineLoss - ControlledOracleLoss)

This separates two problems:

- insufficient headroom;
- failure to realize existing headroom.

If oracle headroom is large but capture is poor, investigate identifiability or
realization instead of enlarging the oracle family.

---

## 7. Search Mechanisms, Not Configurations

Maintain only a small number of active research branches.

For each branch track:

- controlled ceiling;
- current deployable performance;
- capture ratio;
- compute cost;
- robustness risk;
- mechanism confidence.

Kill weak branches early.

Allocate compute to the branch with the highest expected research value, not
the branch with the most existing code.

Hyperparameter search begins only after the mechanism is supported.

---

## 8. Protect Temporal Evaluation

Time-series forecasting is especially vulnerable to temporal leakage.

Never use final-test information for:

- method selection;
- architecture selection;
- feature selection;
- rank or support selection;
- hyperparameters;
- checkpoint selection;
- stopping criteria.

Respect chronology and forecast-target overlap.

When possible:

history
-> pseudo-future
-> protocol freeze
-> final test once

---

## 9. Require Strong-Baseline Evidence

A SOTA-grade result is not merely a lower number.

It requires:

Strong baseline
+ fair protocol
+ reproducible gain
+ mechanism-specific evidence.

Do not rely on:

- isolated positive cells;
- weak baselines;
- single seeds;
- test tuning;
- oracle actions;
- selectively reported datasets;
- unreported extra data or compute.

---

## 10. Escalate Benchmark Breadth Gradually

Use three stages.

### Stage A — Mechanism Cell

One difficult strong-baseline cell plus appropriate controls.

### Stage B — Transfer Set

Neighboring horizons, architectures, datasets, and negative controls.

### Stage C — Full Benchmark

Only after the mechanism and method survive A and B.

Do not spend full-benchmark compute validating an unproven mechanism.

---

## 11. Research Verdicts Must Be Explicit

Every research iteration should end in a decision such as:

- BASELINE-BLOCKED
- HEADROOM-NO-GO
- MECHANISM-NO-GO
- MECHANISM-GO
- HEADROOM-GO-METHOD-WEAK
- PERFORMANCE-GO
- FREEZE-AND-BENCHMARK

Do not convert failed experiments into narrative successes.

---

## 12. The Core TSForge Loop

Baseline
-> Headroom
-> Falsification
-> Mechanism
-> Minimal Method
-> Performance Excavation
-> Transfer
-> Benchmark Closure

At every stage ask:

> What is the cheapest experiment that could prove we should stop?

The purpose of TSForge is not to generate more experiments.

It is to reach strong methods with fewer wrong experiments.
