# Baseline Integrity Checklist

A performance claim is only as strong as the baseline it is measured
against. Run this checklist before treating any baseline number as usable
for headroom, falsification, or excavation work.

## Identity checks

- **Dataset identity** — exact dataset version/file, not just a name shared
  across papers with different preprocessing.
- **Train/val/test split** — exact boundaries, and whether they match the
  split used to produce the quoted number.
- **seq_len / label_len / pred_len** — must match exactly; small changes in
  lookback or horizon shift reported metrics substantially.
- **Channel mode** — channel-independent vs. channel-mixed; multivariate vs.
  per-channel evaluation.

## Data handling checks

- **Scaler fit range** — fit on train only, or leaked into val/test?
- **Normalization** — instance norm, global norm, or none; whether it
  matches the original method's protocol.
- **Inverse transform** — applied consistently before computing the metric;
  a baseline evaluated in normalized space is not comparable to one
  evaluated in raw space.

## Training checks

- **Checkpoint** — best-val checkpoint, last checkpoint, or a specific
  epoch; state which.
- **Training objective / loss** — matches what the metric is reported in
  (e.g. trained on MSE but reported in MAE is fine; trained on a different
  target variable is not).
- **Early stopping criterion** — and whether it used validation or test
  signal.
- **Seed** — single seed or averaged; report variance when available.

## Usage checks

- **Test usage** — has test data been touched anywhere upstream of this
  number (feature selection, architecture search, hyperparameter tuning)?
  If yes, the "baseline" is already contaminated.
- **Persistence / simple baselines** — has a trivial baseline (naive
  persistence, seasonal naive, linear) been checked? A sophisticated
  baseline that barely beats a trivial one is a weak baseline regardless of
  its name recognition. See `sota-claim-contract.md`.
- **Original-head optimization gap** — before crediting a "new" mechanism,
  verify the original model's own head was trained to convergence on the
  same data. A gain that comes from simply re-solving/re-training the
  original head is an optimization-gap artifact, not a new mechanism (see
  `forecasting-failure-modes.md`, Representation bottleneck).
- **Reproduced vs. quoted** — is this baseline number reproduced locally,
  or copied from a paper/leaderboard? A quoted number without a reproduction
  cannot be trusted for headroom or capture-ratio calculations, because
  differences in any of the above checks silently change it.

## When to return BASELINE-AUDIT-REQUIRED

Return this verdict, and do not proceed into mechanism or method work, when:

- the baseline number is quoted rather than reproduced, and reproduction is
  feasible within budget;
- any identity or data-handling check above cannot be confirmed;
- test usage upstream of the number cannot be ruled out;
- a trivial baseline has not been checked and the claimed gain is within the
  range a trivial baseline could plausibly close.
