# TSForge Adapter — Codex

`skills/` (plus `references/`, its sibling directory) is the canonical
source of TSForge. This adapter does not duplicate their content — it
tells Codex how to discover and install them, and nothing else.

## Install (primary path — plugin marketplace)

Codex CLI (v0.120.0+) has its own plugin manifest and marketplace command,
separate from Claude Code's. TSForge ships one at `.codex-plugin/plugin.json`,
whose `skills` field points at the same canonical `../skills/` directory —
not a copy:

```json
{
  "name": "tsforge",
  "skills": "../skills/",
  ...
}
```

Install from a clone or a git remote:

```bash
codex marketplace add /path/to/TSForge
codex plugin install tsforge
```

(Exact subcommands may shift as Codex's plugin system matures — this
mechanism launched recently. If `codex marketplace add` rejects the
manifest, fall back to the development path below, which only needs
filesystem symlinks and no plugin-loader support.)

## Install (development path — filesystem skill discovery)

Codex also discovers skills directly from `~/.codex/skills/<name>/SKILL.md`
(personal, all projects) or `.codex/skills/<name>/SKILL.md` (project-local).
Some Codex-compatible tools instead read `~/.agents/skills/` — the same
symlink works for either name.

Symlink the whole canonical `skills/` directory as a unit, not individual
files, so every skill's relative reference paths keep resolving:

```bash
ln -s /path/to/TSForge/skills ~/.codex/skills
# or, for a cross-tool alias some agents expect:
ln -s /path/to/TSForge/skills ~/.agents/skills
# or, project-local instead of personal:
ln -s /path/to/TSForge/skills .codex/skills
```

This works because each `SKILL.md` points at its reference material with
`../../references/<file>.md` — relative to its own directory, not to
wherever it happens to be discovered from. Since the symlink target is the
real `skills/` directory (sibling to the real `references/` directory),
path resolution walks through the symlink to the real files on disk and
`../../references/` lands in the right place regardless of where the
symlink itself lives. Do **not** symlink or copy individual `SKILL.md`
files out of their skill directory — that breaks this relationship and is
exactly the mistake this adapter used to make (fixed as of this revision).

## Rules

- Never fork or paraphrase a skill's logic into this adapter or into
  `.codex-plugin/plugin.json`. If a skill needs to change, change it in
  `skills/`.
- `RESEARCH_KERNEL.md` and `AGENTS.md` at the repo root apply regardless of
  which coding agent is running — they are not duplicated here either.
- Codex-specific plumbing (this file, the manifest) is the only place
  Codex-specific concerns belong. `skills/*/SKILL.md` must stay free of
  Codex-specific instructions.
