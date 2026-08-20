# Forecasting Protocol Notes

Shared protocol conventions assumed by TSForge skills, for multivariate
long-term forecasting research.

## Scope assumed

- long-term forecasting (multi-step horizons, not one-step-ahead only);
- direct multi-step forecasting (not purely autoregressive rollout, unless
  the method under study is specifically autoregressive);
- deep forecasting backbones, evaluated against strong frozen or trained
  baselines;
- benchmark-oriented development, where results are eventually compared
  against standard datasets/splits.

## Standard notation used across skills

- `X` — raw input history available at the forecast origin.
- `h` — frozen latent representation produced by the backbone from `X`.
- `Y0` — the backbone's original point forecast.
- `R` — the residual/error to be predicted or corrected
  (`R = Y_true - Y0`, in whatever space the metric is computed).
- `J_f(X) v` — local functional response of the forecaster to a direction
  `v` in input space, via directional JVP or finite differences.

## Metric space discipline

State explicitly, for every reported number, whether it is computed:

- in normalized or raw (inverse-transformed) space;
- per-channel or averaged across channels;
- as MSE, MAE, or another metric — do not compare numbers across metrics.

A number without an explicit metric-space statement should be treated as
unverified until confirmed.

## Relationship to the other references

- Baseline setup and reproduction: `baseline-integrity.md`.
- Chronology and leakage: `temporal-evaluation.md`.
- Recognizing why an effect appeared: `forecasting-failure-modes.md`.
- Classifying where headroom can come from: `headroom-taxonomy.md`.
- What counts as a publishable/deployable claim: `sota-claim-contract.md`.

These references are consulted by skills; they do not themselves make
research decisions.
