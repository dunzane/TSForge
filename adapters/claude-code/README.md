# TSForge Adapter — Claude Code

`skills/` (plus `references/`, its sibling directory) is the canonical
source of TSForge. This adapter does not duplicate their content — it
tells Claude Code how to discover and install them, and nothing else. Any
research logic belongs in `skills/`, not here.

## Install (primary path — plugin marketplace)

TSForge ships a self-hosted marketplace at `.claude-plugin/marketplace.json`
and a plugin manifest at `.claude-plugin/plugin.json`, both at the repo
root. Once installed, all five skills activate automatically wherever
Claude Code decides their frontmatter description matches — no per-project
setup, no CLAUDE.md edits, no naming the skill.

From any project, inside a Claude Code session:

```
/plugin marketplace add dunzane/TSForge
/plugin install tsforge@tsforge-marketplace
```

(or the equivalent `claude plugin marketplace add` / `claude plugin
install` CLI commands, or a local path / git URL instead of the GitHub
shorthand if you're developing against a clone).

Claude Code copies the plugin's root directory recursively into its plugin
cache on install. Because `skills/` and `references/` are copied together
as siblings, and every cross-reference inside the five `SKILL.md` files
uses a path relative to its own skill directory (`../../references/...`,
not a bare `references/...`), all reference lookups keep resolving
correctly after install — see the root `README.md`'s "Portability" note if
you're auditing this.

No skill needs to be named to activate. Ask a natural research question in
an unrelated forecasting repo (e.g. "my PatchTST model on ETTh1 is stuck at
0.443, where's the headroom?") and Claude Code selects the matching skill
from its frontmatter description, per the empirical trigger testing already
run against these five descriptions (see the project's own audit history
for that evidence).

## Install (development path — no marketplace)

While iterating on TSForge itself, skip the marketplace and let Claude Code
discover the skills directly from a checkout:

```bash
ln -s /path/to/TSForge/skills ~/.claude/skills/tsforge
```

This makes every skill personally available (across all your projects)
without a plugin install step, while still reading the live files in your
TSForge checkout. `references/` resolves the same way as above, because
the symlink preserves the real `skills/<name>/` → `../../references/`
relationship on disk.

## Rules

- Never fork or paraphrase a skill's logic into this adapter, into
  `plugin.json`, or into `marketplace.json`. If a skill needs to change,
  change it in `skills/`.
- Do not add a `CLAUDE.md` instruction block that re-explains what a skill
  does — that duplicates the frontmatter description and drifts from it.
  If a project genuinely needs a pointer, link to this file, not to a
  restatement.
- Runtime-specific plumbing (this file, the two manifests) is the only
  place Claude-specific concerns belong. `skills/*/SKILL.md` must stay
  free of Claude Code-specific instructions.
