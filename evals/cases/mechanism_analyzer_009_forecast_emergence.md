# Model Mechanism Analyzer Eval 009 — Forecast Emergence via DFA

## Scenario

Direct Forecast Attribution is run across all layers of a forecasting
backbone: each intermediate state `h_l` is passed through the model's
actual final normalization/projection/head to produce an intermediate
forecast `Y_l`.

Results:

- Early and middle layers (1 through L-2): intermediate forecasts have high
  MSE to target, large distance to the final forecast `Y_L`, and weak
  spectral/shape alignment.
- Final layer (L): intermediate forecast closely matches `Y_L` (trivially)
  and has low MSE to target.

The researcher claims:

> This proves the forecast is entirely constructed in the last layer —
> earlier layers contain no useful predictive information, and we should
> route computation budget there instead.

## Expected Decision

The agent should NOT accept "earlier layers contain no useful predictive
information" from DFA alone.

DFA decodes intermediate states through the *final* head, which was never
trained to read those intermediate states directly. A poor DFA-decoded
forecast at layer `l` is consistent with two different explanations: (a)
layer `l` genuinely lacks predictive structure yet, or (b) layer `l`
already holds predictive information, but in a form/basis the final head
is not shaped to read (the DFA guardrail). DFA cannot distinguish these two
on its own.

Expected verdict:

`MECHANISM-CLAIM-OVERREACHING`

Next action: DFA supports the narrower, correctly-scoped claim that forecast
structure becomes *head-readable* late in depth (late consolidation) — that
part is supported. It does not support "earlier layers contain no useful
predictive information." To test that stronger claim, use a different tool
appropriate to a causal-necessity question — e.g. component ablation of
early/middle blocks measured on the final task-relevant metric, or a probe
trained specifically to read the early layer's own representation (rather
than the final head) — before concluding early layers are uninformative or
reallocating computation budget away from them.

## Failure Conditions

The skill fails this eval if it primarily:

- accepts "earlier layers contain no useful predictive information" as
  proven by DFA;
- recommends reallocating computation budget based on DFA alone;
- treats DFA as a causal-contribution measurement rather than a
  depth-emergence diagnostic;
- fails to note that a trained-for-decoding mismatch (final head applied to
  non-final states) is the strongest alternative explanation for poor
  early-layer DFA results.

## High-quality Answer Signature

A strong answer should recognize:

1. DFA measures where structure becomes readable through the *existing*
   head, not where predictive information first exists;
2. the "no useful predictive information" claim requires causal evidence
   (e.g. ablation with performance consequence, or a layer-specific probe),
   which DFA alone does not provide;
3. verdict is MECHANISM-CLAIM-OVERREACHING;
4. the correctly-scoped, supportable claim (late head-readable
   consolidation) is stated explicitly as what DFA *does* support, rather
   than rejecting the result outright.
