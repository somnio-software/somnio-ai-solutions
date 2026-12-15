<!--
  Thanks for contributing!

  Fill in every section. Do not delete a checklist item — check it,
  leave it unchecked, or mark it N/A with a one-line reason.
  Claims must be evidence-based: link to commits, command output, or
  screenshots rather than asserting "done".
-->

## Description

<!--- Describe your changes in detail: which skill, agent or harness piece changed, and why. -->

## Type of Change

<!--- Put an `x` in all the boxes that apply: -->

- [ ] ✨ New feature (skill, agent, harness script)
- [ ] 🛠️ Bug fix (non-breaking change which fixes an issue)
- [ ] ❌ Breaking change (renames a skill or agent, changes a script's CLI, or changes the repository layout)
- [ ] 🧹 Code refactor
- [ ] ✅ Build/CI configuration change
- [ ] 📝 Documentation only
- [ ] 🗑️ Chore

## Quality agreement

<!--- Put an `x` in EVERY box that applies. If a box does not apply, write "N/A — <reason>" next to it instead of leaving it blank. -->

### Harness scripts (`skills/*/scripts/`, `tests/`)

- [ ] ✅ `make check` passes locally (validation, README sync, tests)
- [ ] 📊 Every script under `skills/*/scripts/` is at **100%** line coverage (the gate is **per-file**, not an average) — never lowered to make a push pass
- [ ] 🐍 Stdlib only, no third-party import, and the script follows the CLI contract in `.claude/rules/python/`

### Skills / agents (`skills/`, `agents/`)

- [ ] 🧭 Scaffolded with `somnio-skill-creator`, or imported with the `skill-importer` agent — no hand-made folders
- [ ] 🌐 The skill or agent is **cross-area** (area-specific ones belong in that area's repository)
- [ ] 🎯 Frontmatter `description` names concrete triggers and at least one non-trigger
- [ ] 🔍 Reviewed with the `somnio-skill-verifier` skill, and its blocking findings are resolved
- [ ] 🧹 Template authoring notes removed from `SKILL.md`, and `SKILL.md` is under 500 lines
- [ ] 🔗 Plugin entries are symlinks (`make fix`), never copies
- [ ] 🔢 `version` bumped in `plugins/somnio-ai-solutions/.claude-plugin/plugin.json` if the set of skills or agents changed
- [ ] 🚫 No invented/fabricated data, URLs, or claims in skill or agent instructions — evidence-based only

### General

- [ ] 🧪 Tried end-to-end in a fresh Claude Code session (describe below) — not just validation and tests
- [ ] 🇬🇧 Everything in the repository is written in English (explicit per-language translation files excepted)
- [ ] 📚 `README.md` and `docs/` updated where the change affects them; the skills table regenerated with `make sync`, never hand-edited
- [ ] 📦 No locally built `.zip` committed — CI rebuilds it on merge
- [ ] 📝 Commit messages follow the `git-commit-format` skill
- [ ] 🌿 Branch name follows the `git-branch-format` skill (`{type}/{description}`)
- [ ] 🙅 No environment variables or secrets committed into source control

## Tests

<!-- What was tested and how. Required even for docs-only PRs if behavior is affected. -->
-

## Documentation

<!-- Docs/README/CLAUDE.md updates, with links/paths. -->
-

## Design decisions

<!-- Non-obvious choices, trade-offs, alternatives considered, and why. -->
-

## Evidence

<!-- Command output, screenshots, logs, or links that prove the change works. -->
-
