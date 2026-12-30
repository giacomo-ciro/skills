# Skills Repository

Personal collection of agent skills under `skills/<name>/SKILL.md`, installed globally via `npx skills add giacomo-ciro/skills`.

## Creating or Editing a Skill

1. **Skim similar skills first.** Before writing a new skill, briefly read the 2–4 most relevant existing skills in `skills/` to match their format, structure, tone, and level of detail.
2. **Layout.** One directory per skill: `skills/<kebab-case-name>/SKILL.md`.
3. **Frontmatter.** YAML block with `name` (matching the directory name) and `description` (what the skill does, when to use it, and key boundaries or constraints). Add `disable-model-invocation: true` only for manual-only skills.
4. **Structure.** Open with a short 1–2 sentence overview, then ordered `##` sections following execution flow. Include a fenced template only when the skill produces a specific output format.

## Style

- Simple, minimal, concise, and dense in content.
- Direct, imperative instructions and concrete facts—no filler, no empty sentences, no generic best practices.
- Include concrete examples only when they calibrate taste or remove ambiguity.

## Archiving a Skill

1. Move the entire `skills/<name>/` directory to `archived/<name>/` at the repository root. Rename its `SKILL.md` to `SKILL.md.archived` so full-depth installs and `update --discover` cannot reinstall it.
2. Run `npx skills add . --list` and repeat with `--full-depth`. Check that all active skills appear and archived skills are absent.
3. Commit and push only when requested. After pushing, refresh locally as described below.
4. Always remove the archived skill locally and on every additional machine the user names. Run `npx skills remove -g <name> -y` on each machine and verify with `npx skills list -g`.

## After Pushing

Whenever a skill is added or edited and pushed, refresh the globally installed skills immediately so changes are available right away:

```sh
npx skills update -g -y --discover --source giacomo-ciro/skills
```

This updates existing skills from this repo and installs newly added ones. If a new skill is still missing (e.g., skipped by `--discover` or on a machine where this repo is not yet tracked), install it directly:

```sh
npx skills add giacomo-ciro/skills -g -s <skill-name> -y
```

Always remove outdated skills as part of every update, on each machine updated. The update skips deletions in non-interactive mode and only lists the archived, renamed, or deleted skills it left behind. Remove each one, then verify with `npx skills list -g`:

```sh
npx skills remove -g <old-skill-name>... -y
```
