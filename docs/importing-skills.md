# Importing a skill

Copied a skill from another repository, a plugin or a teammate? Hand it to the
[`skill-importer`](../agents/skill-importer.md) agent instead of adapting
it by hand.

```
Use the skill-importer agent
https://github.com/somnio-software/somnio-ai-tools/blob/main/skills/<name>/SKILL.md
```

## It ships with the plugin

Installing `somnio-ai-solutions` installs the agent too, as
`somnio-ai-solutions:skill-importer` — see [Installation](installation.md). It
works in this repository and in every `somnio-*-ai` area repository:

- **Target repository** — the git root of the current directory, as long as it
  has `skills/` and a `plugins/<plugin>/.claude-plugin/plugin.json`. Otherwise it
  asks which repository to import into.
- **Harness** — the `somnio-skill-creator` and `somnio-skill-verifier` skills
  whose references and scripts it uses. In this repository it uses the working
  copy under `skills/`; anywhere else it uses the plugin it was installed from
  (`${CLAUDE_PLUGIN_ROOT}`), and runs every script with `--repo-root` pointing at
  the target.

Upgrading from `0.2.0`? That version had no agents, and this repository no longer
keeps a project-level copy in `.claude/agents/`, so the agent only appears after
you update the plugin — see [Installation](installation.md#updating).

## It never starts without a source

The agent needs the URL or path before it does anything. It runs as a subagent,
so it cannot pause to ask: when the request has no source it returns at once
asking for one, and Claude asks you and resumes it with your answer. It never
scans `skills/` for untracked folders and never picks the obvious candidate — a
wrong guess rewrites the wrong skill. It accepts:

- a local path — `skills/foo`, `../other-repo/skills/foo`, `~/Downloads/foo/SKILL.md`;
- a GitHub `blob`, `tree` or `raw` URL;
- a git remote plus the path inside it.

A lone `SKILL.md` is fetched raw. A skill with `references/`, `scripts/` or
`assets/` is cloned, over SSH when the repository is private — HTTPS without a
token and an unauthenticated `gh` both fail against Somnio's private repos.

## What it does

1. Confirms the skill matches the target repository's scope — cross-area for
   this repository, one area for an area repository — and redirects it when it
   does not.
2. Strips the foreign material — `.git/`, lockfiles, CI config, the origin's own
   README — and asks before deleting anything it cannot classify.
3. Normalizes the folder name and frontmatter `name` to the spec.
4. Translates it to English if it arrived in another language — **and nothing
   else**: same steps, same commands, same thresholds, same outputs. It reports
   the counts that prove it. Quoted Spanish trigger vocabulary and per-language
   translation files are the two exceptions and stay as they are.
5. Rewrites the description for *this* skill library, then runs the trigger test
   from the rubric.
6. Rewrites the body to the standard: under 500 lines, references one level deep,
   forward slashes, no time-sensitive statements.
7. Audits any bundled script against the [Python rules](../.claude/rules) and
   flags a third-party import as blocking.
8. Warns that an imported script needs tests when the target repository has a
   suite, because here the [coverage gate](testing.md) is 100% per file for the
   whole repository.
9. Wires the plugin symlink, syncs the README, and loops on the validator until
   it is clean.

It reports what it renamed, deleted and rewrote, the trigger test, the real gate
output, and every decision it refused to take alone.

## It uses the harness skills

The agent drives `somnio-skill-creator` and `somnio-skill-verifier` and runs
`validate_skills.py` — it does not reimplement the checks. That is what keeps an
imported skill indistinguishable from one written here.
