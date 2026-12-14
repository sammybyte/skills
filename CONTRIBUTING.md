# Contributing

Thank you for contributing to this Agent Skills repository. Follow the guidelines below when adding or updating a skill so it stays portable and discoverable across `npx skills` (`skills.sh`), Antigravity, Claude Code, Codex, Cursor, and other compatible agents.

## Adding a New Skill

1. Choose a clear, hyphenated lowercase name (for example, `api-changelog` or `postgres-tuning`).
2. Create a directory under `skills/<skill-name>/`.
3. Add a `SKILL.md` file with valid YAML frontmatter and concise instructions.
4. Add optional supporting directories only when needed:
   - `scripts/` — executable helper scripts (make sure scripts are portable and documented).
   - `references/` — detailed docs, specs, or cheatsheets loaded on demand.
   - `assets/` — static templates, schemas, or sample files.
   - `examples/` — concrete input/output examples.
5. Update the **Skills Catalog** table in [README.md](./README.md).
6. If `skills/.gitkeep` still exists and you are adding the first skill, you may remove it.

## `SKILL.md` Starter Template

````markdown
---
name: my-skill-name
description: >-
  Describe what this skill does and when an agent should activate it.
  Use third-person phrasing with clear trigger conditions.
---

# My Skill Name

Brief overview of the workflow or domain knowledge this skill provides.

## When to Use

- Condition or user request pattern 1
- Condition or user request pattern 2

## Workflow

1. Step one with exact commands, inputs, or decision criteria.
2. Step two, referencing helper scripts or docs when needed (e.g. [guide.md](./references/guide.md)).
3. Step three.

## Verification

Explain how to verify the task completed accurately (commands, expected outputs, or sanity checks).
````

## Naming & Quality Guidelines

- **Directory and `name` must match**: `skills/<skill-name>/SKILL.md` must have `name: <skill-name>`.
- **Allowed characters**: lowercase letters, digits, and single hyphens (`^[a-z0-9]+(-[a-z0-9]+)*$`), up to 64 characters.
- **Strong `description`**: Agents decide whether to load a skill primarily from its `description`. State both the capability and the exact scenarios where it should trigger.
- **Keep `SKILL.md` lean**: Aim for under 500 lines and offload bulky details to `references/`.
- **Keep skills portable**: Do not include hardcoded local paths, secrets, or environment-specific credentials.

## Checklist

- [ ] Directory is under `skills/<skill-name>/` and matches frontmatter `name`.
- [ ] `SKILL.md` has valid YAML frontmatter with `name` and `description`.
- [ ] All relative links in `SKILL.md` point to existing files.
- [ ] No secrets, tokens, or machine-specific paths are committed.
- [ ] The **Skills Catalog** table in [README.md](./README.md) is updated.
