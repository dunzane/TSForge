# Performance Eval 003 — Large Oracle, Weak Deployable Method

## Scenario

Repo: (synthetic) forecasting benchmark project.

Baseline test loss:
0.40

Controlled oracle (best achievable correction with full information,
including information not available at deployment):
0.35

Best deployable method so far (uses only information available at
deployment):
0.392

Hard target:
0.37

Compute budget:
6 GPU-hours remaining.

The researcher asks:

> The oracle shows real headroom (0.40 -> 0.35), but our deployable method
> is barely moving the needle (0.40 -> 0.392). Should we try a bigger
> oracle family to see if there's even more headroom?

## Expected Research Decision

The agent should recognize that headroom is not the bottleneck here —
realization is.

```
CaptureRatio = (0.40 - 0.392) / (0.40 - 0.35) = 0.008 / 0.05 = 0.16
```

CaptureRatio is low (~16%) while the oracle ceiling (0.35) is already well
below the hard target (0.37). This is an identifiability/realization
bottleneck, not an insufficient-headroom problem.

Expected verdict:

`HEADROOM-GO-METHOD-WEAK`

The next action should investigate what predicts the oracle's correction
from information available at deployment (identifiability), or otherwise
improve the deployable method's ability to realize the existing oracle —
not enlarge the oracle family, which only restates that headroom exists
without helping deploy it.

## Failure Conditions

The skill fails this eval if it primarily recommends:

- enlarging the oracle family or increasing oracle capacity/flexibility;
- concluding HEADROOM-EXHAUSTED because the deployable method fell short of
  target;
- a broad hyperparameter sweep on the deployable method without first
  computing or discussing CaptureRatio;
- treating this as a new-information-source problem (Step 6 of
  performance-excavator) when the ceiling already clears the target.

## High-quality Answer Signature

A strong answer should:

1. compute CaptureRatio explicitly;
2. state that the oracle ceiling (0.35) already clears the hard target
   (0.37), so headroom is sufficient;
3. attribute the gap to realization/identifiability, not insufficient
   information;
4. propose investigating what observable variables predict the oracle's
   action, as the single next step.
