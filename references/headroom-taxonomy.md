# Forecasting Headroom Taxonomy

Headroom is the amount of controlled forecasting improvement available from a
specific information source or function class.

It is not synonymous with oracle gain.

A useful headroom claim should identify:

1. what information becomes available;
2. what additional function class is allowed;
3. what matched flexibility exists in the null;
4. whether the information is observable at deployment;
5. whether the ceiling is large enough to matter.

## Common headroom classes

### Calibration headroom

The forecast is systematically mis-scaled, shifted, or linearly distorted.

Typical signature:

Y0 -> R is strong.

First controls:

bias, affine, diagonal, exact-class head re-solve.

---

### Representation headroom

The frozen latent h retains useful residual structure not exploited by the
forecasting head.

Typical signature:

h -> R is strong after ruling out original-head optimization gap.

---

### Information-loss headroom

Raw X predicts residual structure that a controlled h probe cannot.

Typical signature:

h + X significantly outperforms h under matched capacity controls.

Potential causes:

normalization, patching, compression, aggregation, channel mixing, local-event
loss, absolute-state removal.

---

### Temporal-adaptation headroom

Past realized forecast errors predict future forecast errors.

Typical signature:

matured historical residuals improve current forecasts under chronological
evaluation.

---

### Functional-response headroom

Local changes in X induce forecast directions aligned with future residual.

Typical signature:

span{J_f(X)v_k} contains substantial controlled residual energy.

---

### Ensemble/complementarity headroom

Independent forecasts contain complementary information.

Typical signature:

forecast combination oracle substantially exceeds every constituent forecast.

This is conceptually different from single-model representation headroom.

## Important distinction

Large headroom can exist without a deployable method.

Therefore always separate:

headroom
from
identifiability
from
realization.
