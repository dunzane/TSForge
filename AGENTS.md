# TSForge Agent Instructions

Read `RESEARCH_KERNEL.md` before designing or modifying any research skill.

## Core rules

- Do not treat research tasks as normal implementation tickets.
- Prefer decisive experiments over broad experimentation.
- Measure headroom before optimizing a method.
- Match capacity and selection freedom in mechanism controls.
- Never lower a frozen success threshold after observing results.
- Preserve strict temporal/test isolation.
- A skill must improve research decisions, not merely produce more code.

## Repository structure

- `skills/` — executable research workflows
- `references/` — time-series domain knowledge
- `evals/` — cases used to evaluate research-skill quality

Do not add a new skill until its responsibility is clearly distinct from
existing skills.
