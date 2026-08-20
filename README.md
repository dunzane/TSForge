# TSForge

**Research skills for turning time-series forecasting ideas into rigorously validated, SOTA-grade methods.**

TSForge gives AI coding agents a professional research workflow for time-series forecasting. Instead of treating a research idea as an implementation ticket, TSForge helps the agent ask:

> **Where can enough performance headroom exist, what mechanism explains it, and what is the cheapest experiment that can prove or kill the idea?**
>
> **The search unit is a mechanism, not a hyperparameter.**

---

## Quick Install

```bash
git clone https://github.com/dunzane/TSForge.git
```

**Claude Code** (recommended — works directly from GitHub, no clone needed):

```
/plugin marketplace add dunzane/TSForge
/plugin install tsforge@tsforge-marketplace
```

**Codex** (plugin distribution is newer — if `marketplace add` doesn't work on your version, use the local/filesystem install in [`adapters/codex/README.md`](adapters/codex/README.md) instead, which is the more reliable path today):

```bash
codex marketplace add /path/to/TSForge
codex plugin install tsforge
```

Either way, install once — all five skills then activate automatically on natural research questions in any forecasting repo. See [`adapters/claude-code/README.md`](adapters/claude-code/README.md) and [`adapters/codex/README.md`](adapters/codex/README.md) for host-specific detail.

---

## What TSForge Supports

| Research need | TSForge capability |
|---|---|
| **Find where performance can still come from** | Map controlled headroom across forecast output, latent representation, raw history, preprocessing state, temporal feedback, model response, and complementary forecasts |
| **Test whether an idea is actually real** | Convert a proposed mechanism into a falsifiable prediction, a matched control, and a decisive GO / NO-GO experiment |
| **Push a strong baseline toward a hard target** | Run mechanism-level performance excavation using controlled ceilings, oracle capture, compute-aware branch selection, and strict stop rules |
| **Decide what to do after experiments finish** | Separate observation from interpretation and decide whether to continue, disambiguate, pivot, kill, or freeze for benchmarking |
| **Analyze what the model is doing internally** | Select the right diagnostic — CKA, Direct Forecast Attribution, ablation, stable/effective rank, structural trajectory metrics — without overclaiming what it proves |

TSForge also enforces forecasting-specific safeguards throughout: strong-baseline verification, chronological and pseudo-future evaluation, validation/future asymmetry and future-predictive deployment selectors, final-test isolation, matched-capacity and matched-selection controls, oracle-vs-deployable-method separation, and temporal transfer failure detection.

TSForge is **not** a generic hyperparameter-tuning toolkit. It answers one path:

**Idea → Headroom → Falsification → Mechanism → Method → Performance**

## You Don't Need to Choose a Skill

Ask your research question in plain language. The host agent (Claude Code or Codex) selects the matching TSForge skill from its frontmatter description automatically — you don't need to name one.

## Example Research Requests

```
My PatchTST model on ETTh1 is stuck at 0.443 MSE and I have no idea where to look.

I think this correction helps because it recovers scale information lost during
normalization — can we check that before I build anything around it?

We've tried three correction ideas over two weeks and none clearly beats baseline.
What should we actually do next?

Is head 3 in layer 6 doing anything, or can we prune it?

Our validation numbers look great but I'm nervous they won't hold up on newer data.
```

## Available Skills (v0.1)

| Skill | Question it answers |
|---|---|
| [`headroom-mapper`](skills/headroom-mapper/SKILL.md) | Where could enough predictive headroom exist to reach the target? |
| [`mechanism-falsifier`](skills/mechanism-falsifier/SKILL.md) | Can this proposed explanation be killed before we build on it? |
| [`performance-excavator`](skills/performance-excavator/SKILL.md) | What is the shortest valid route from baseline to a hard target? |
| [`evidence-arbiter`](skills/evidence-arbiter/SKILL.md) | Given finished experiments, do we continue, pivot, kill, or freeze? |
| [`model-mechanism-analyzer`](skills/model-mechanism-analyzer/SKILL.md) | Given a claim about model internals, which diagnostic actually tests it? |

Supporting domain knowledge lives in [`references/`](references/); skills consult it rather than restating it. The shared research principles behind every skill are defined in [`RESEARCH_KERNEL.md`](RESEARCH_KERNEL.md).

## Portability

Every `SKILL.md` resolves its reference material with a path relative to its own directory, so `skills/` (and its sibling `references/`) keeps working whether installed as a plugin, symlinked into an agent's skill directory, or read from a checkout. Detail: [`adapters/claude-code/README.md`](adapters/claude-code/README.md), [`adapters/codex/README.md`](adapters/codex/README.md).

## Research Philosophy

> The search unit is a mechanism, not a hyperparameter.

## Status

v0.1 / experimental.
