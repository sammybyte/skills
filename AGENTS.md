# AGENTS.md

Instructions for AI coding agents creating, editing, or reviewing skills in this repository.

## Repository Layout

- Every installable skill lives in `skills/<skill-name>/` and must contain a `SKILL.md` entry point.
- Keep `skills/` strictly reserved for real, ready-to-use skills. Do **not** place draft or template directories containing `SKILL.md` inside `skills/`, as package managers (`npx skills`) and agents scan `skills/*/SKILL.md` automatically.
- Remove `skills/.gitkeep` once the first skill directory is added.

## `SKILL.md` Specification

Every `SKILL.md` must begin with valid YAML frontmatter containing `name` and `description`:

```yaml
---
name: my-skill-name
description: >-
  Third-person summary explaining what this skill does and the exact situations
  in which the agent should activate it.
---
```

### Frontmatter Rules

1. **`name`** (required):
   - Lowercase ASCII letters, digits, and single hyphens only (`^[a-z0-9]+(-[a-z0-9]+)*$`).
   - Maximum 64 characters.
   - Must exactly match the parent directory name (`skills/<name>/SKILL.md`).
2. **`description`** (required):
   - Written in third person.
   - Clearly states both **what** the skill does and **when** to use it (trigger phrases, domains, or workflows).
   - Concise and under 1024 characters.

## Authoring Principles

- **Progressive Disclosure**: Keep `SKILL.md` focused and concise (ideally under 500 lines). Move lengthy documentation to `references/`, reusable automation to `scripts/`, and templates or static files to `assets/` (or `examples/`). Link to supporting files using relative Markdown links (e.g. `[reference.md](./references/reference.md)`).
- **No Unnecessary Filler**: Avoid restating general software engineering advice the agent already knows. Focus on unique procedures, decision rules, edge cases, and concrete verification steps.
- **Portability**: Never hardcode machine-specific absolute paths, credentials, or private tokens inside skills.
- **Verification Included**: Every procedural skill should specify how to verify that its workflow succeeded.

## Required Sync on Changes

Whenever adding, renaming, or removing a skill:

1. Update the **Skills Catalog** table in [README.md](./README.md).
2. Confirm that every relative link inside `SKILL.md` resolves to an existing file.
3. Confirm the folder name and YAML frontmatter `name` match exactly.
