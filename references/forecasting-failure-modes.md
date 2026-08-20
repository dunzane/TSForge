# Forecasting Failure Modes

A compact taxonomy of recurring failure signatures in forecasting-mechanism
research. Recognizing the signature quickly routes to the right check
instead of the wrong fix.

---

## Output calibration failure

**Signature:** `Y0 -> residual` is strong — the existing forecast output
alone predicts its own error well.

**Check:** bias / affine / diagonal / exact-class head re-solve (see
`headroom-taxonomy.md`, Calibration headroom). This is usually not a new
mechanism; it is an under-calibrated existing head.

**Wrong fix:** building a new representation-consuming module when a scalar
or affine correction on the existing output already captures the effect.

---

## Representation bottleneck

**Signature:** `h -> residual` is weak on its own, but raw `X` beyond `h`
predicts residual well (`X`-complement is strong).

**Check:** normalization, compression, patching, aggregation, or local
events discarded between `X` and `h`. Confirm the loss is structural
(present in the computation graph), not merely an artifact of an
under-trained probe on `h`.

**Wrong fix:** increasing probe capacity on `h` instead of testing whether
the missing information was structurally removed before `h` was formed.

---

## Temporal transfer failure

**Signature:** a correction is useful on train/validation data but harmful
or unstable on a chronological pseudo-future or final test.

**Check:** re-run `temporal-evaluation.md` — chronology, delayed feedback,
validation/test drift, and whether the correction was implicitly selected
using information not truly available at forecast origin.

**Wrong fix:** increasing the correction's magnitude or adding a stronger
controller/gate to "fix" instability. This treats a leakage or drift
symptom as an undertrained-model symptom, and typically makes the instability
worse, not better.

---

## Identifiability bottleneck

**Signature:** the controlled oracle ceiling is large, but the deployable
method realizes only a small fraction of it (low CaptureRatio).

**Check:** is the oracle's action predictable from observable variables at
deployment time? If the oracle correction cannot be identified from
information available at inference, no amount of extra model capacity will
close the gap — the problem is identifiability, not expressiveness.

**Wrong fix:** enlarging the oracle family further (a bigger oracle just
restates that headroom exists; it does not make the existing headroom
realizable). Focus on what predicts the oracle's action, not on how much
more headroom a bigger oracle could reach.

---

## Weak-baseline illusion

**Signature:** a large *relative* improvement is reported, but a trivial
baseline (persistence, seasonal naive, linear) already closes most of the
gap to the proposed method.

**Check:** run `baseline-integrity.md` before crediting the mechanism.
Compute the proposed method's gain against the trivial baseline, not just
against the reported baseline.

**Wrong fix:** treating the percentage gain over the reported baseline as
evidence of a real mechanism without first auditing whether the reported
baseline itself was weak.

---

## Selection-freedom illusion

**Signature:** a method with many candidate features, supports, or ranks to
choose from outperforms a fixed baseline, but a matched-null version with
the same selection budget over random/shuffled candidates performs
similarly.

**Check:** run the matched-null control from `mechanism-falsifier` with
selection budget, candidate count, and effective degrees of freedom matched.

**Wrong fix:** interpreting the selected features/supports as meaningful
without first ruling out that any equally flexible selection process over
noise would do about as well.
