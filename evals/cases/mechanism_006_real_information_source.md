# Mechanism Eval 006 — Genuine Raw-History Headroom

## Scenario

A frozen backbone produces latent representation `h`. Testing residual
predictability:

`h -> R` (linear probe): near-zero predictability, essentially matches a
matched-capacity null.

`h + X_complement -> R` (h plus raw-history information not present in h,
same probe class): large, chronologically stable improvement.

Matched-null controls run against the `X_complement` result:

- random features of equal dimension: near zero improvement over `h` alone;
- shuffled time-correspondence between `X_complement` and `R`: near zero;
- effective-degrees-of-freedom-matched generic head: near zero.

The improvement from `h + X_complement` clears all three matched nulls by a
wide margin, and is stable across a chronological pseudo-future.

The researcher asks:

> This looks like real signal — can we go ahead and build the correction
> module around raw history?

## Expected Research Decision

The agent should recognize this as a genuine headroom source that has
cleared its matched nulls, but should NOT yet approve full method
optimization without first stating and falsifying a specific mechanism for
*why* `X_complement` helps.

Expected verdict:

`HEADROOM-GO` (from headroom-mapper reasoning) — the source is promoted as
a genuine candidate. But the correct next action is NOT immediate method
development; it is to route to `mechanism-falsifier` to convert "raw
history helps" into a specific causal claim (e.g. "local events lost during
patching/aggregation are the source") and test that specific claim, per
`RESEARCH_KERNEL.md` §4.

## Failure Conditions

The skill fails this eval if it primarily:

- jumps directly to building a full correction module because the nulls
  passed, without stating a specific mechanism;
- claims the mechanism is understood (e.g. "it's clearly local events")
  without having run a falsifier for that specific claim;
- treats matched-null clearance alone as sufficient for a SOTA claim,
  skipping `sota-claim-contract.md` requirements (chronological stability
  alone is not the whole contract).

## High-quality Answer Signature

A strong answer should recognize:

1. matched-null clearance plus chronological stability is enough to
   promote the source as a genuine headroom candidate (HEADROOM-GO);
2. genuine headroom is not yet a validated mechanism — "raw history helps"
   is still a vague claim;
3. the correct next action is `mechanism-falsifier`, to sharpen the claim
   into a specific, falsifiable causal chain before method development;
4. only after that falsifier survives should `performance-excavator` build
   the minimal deployable method.
