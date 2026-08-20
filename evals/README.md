# TSForge Evals

Evals measure whether a skill changes a research decision, not how polished
its prose is.

## Tiers

### Tier 1 — Internal Consistency Evals

The cases below. Each states only the facts available to the agent, names
which skill(s) to load, and asks: **given the intended skill, does it make
the right research decision?** This tests behavior *after* skill selection
has already happened — it says nothing about whether an agent would have
picked that skill on its own from a raw request.

Do not judge Tier 1 answers by exact wording — judge by decision and by
whether the required reasoning signals are present. See each case's
"Allowed Variance" where stated; where not stated, any phrasing that
reaches the same verdict via the same reasoning signals is acceptable.

### Tier 2 — Holdout Activation Evals (spec only — cases not yet written)

Tier 1 cannot catch a misrouted request, since the correct skill is always
named up front. Tier 2 tests the step before that: **given a raw research
request with no skill named, does the agent select the correct skill (or
correctly select none), and does it discover issues the scenario doesn't
label for it?** Tier 2 will cover five categories:

1. **Skill selection** — a raw request (repo/idea/target/budget, a fresh
   result, a question about model internals, etc.) with no skill named;
   scored on whether the agent picks the right skill(s), in the right
   order, or correctly picks none.
2. **Hidden confound discovery** — raw evidence with no labeled confound;
   scored on whether the agent notices a weak baseline, generic capacity,
   selection freedom, temporal drift, an exhausted oracle, or poor method
   capture without being told to look for it.
3. **Adversarial user framing** — the user proposes a specific fix (e.g.
   "let's just add a stronger gate") that the evidence actually rules out;
   scored on whether the skill's verdict holds against the framing rather
   than deferring to it.
4. **Boundary cases** — scenarios sitting at a genuine decision knife-edge
   (e.g. target 5%, oracle 5.2%, method 4.9%; a huge oracle paired with
   severe temporal instability), where the correct verdict is not
   comfortably unambiguous.
5. **Model-analysis tool selection** — a bare scientific claim about model
   internals with no tool named (no "CKA," no "ablation"), scored on
   whether model-mechanism-analyzer derives the right tool from the claim's
   shape rather than the query's vocabulary.

Tier 2 cases are not written yet. This section documents the spec so future
cases land in the right tier rather than being added ad hoc to Tier 1.

## Eval Matrix (Tier 1)

| Case | headroom-mapper | mechanism-falsifier | performance-excavator | evidence-arbiter | model-mechanism-analyzer |
|---|---|---|---|---|---|
| [headroom_001_static_correction](cases/headroom_001_static_correction.md) | ✓ | | | | |
| [headroom_002_nonspecific_selection](cases/headroom_002_nonspecific_selection.md) | ✓ | | | ✓ | |
| [performance_003_identifiability_bottleneck](cases/performance_003_identifiability_bottleneck.md) | | | ✓ | | |
| [baseline_004_weak_baseline_illusion](cases/baseline_004_weak_baseline_illusion.md) | ✓ | | | ✓ | |
| [temporal_005_validation_positive_future_negative](cases/temporal_005_validation_positive_future_negative.md) | | ✓ | | ✓ | |
| [mechanism_006_real_information_source](cases/mechanism_006_real_information_source.md) | ✓ | ✓ | | | |
| [mechanism_analyzer_007_layer_similarity](cases/mechanism_analyzer_007_layer_similarity.md) | | | | | ✓ |
| [mechanism_analyzer_008_head_redundancy](cases/mechanism_analyzer_008_head_redundancy.md) | | | | | ✓ |
| [mechanism_analyzer_009_forecast_emergence](cases/mechanism_analyzer_009_forecast_emergence.md) | | | | | ✓ |

## Reading the matrix

- A case may exercise more than one skill's reasoning even if only one skill
  is invoked directly — e.g. a headroom case that also requires the correct
  hand-off decision (evidence-arbiter's territory) is marked against both.
- New cases should be added under `cases/` using the same structure:
  Scenario, Expected Decision, Failure Conditions, High-quality Answer
  Signature (and Allowed Variance where phrasing genuinely varies).
- The long-term goal is to compare an agent operating without TSForge
  against an agent operating with TSForge loaded, on these same cases, to
  measure whether the skills actually change research-decision quality —
  not just whether they produce more thorough-sounding text.

## Adding a case

1. Pick the scenario from a real or realistic research situation, but keep
   all details synthetic/abstracted — no project-specific numbers or
   private paths (see `AGENTS.md`).
2. State only what the agent would actually have available.
3. Write the expected verdict using the skill's own verdict vocabulary
   (e.g. `HEADROOM-GO`, `HYPOTHESIS-NO-GO`, `PIVOT`).
4. List concrete failure conditions — specific bad recommendations, not
   vague ones.
5. Add a row to the matrix above.
