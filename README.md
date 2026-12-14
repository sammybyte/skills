# Agent Skills

A personal collection of reusable [Agent Skills](https://agentskills.io) following the open Agent Skills specification. Compatible with `npx skills` ([skills.sh](https://skills.sh)), Antigravity, Claude Code, Codex, Cursor, and other supporting coding agents.

## Skills Catalog

| Skill | Description | Path |
| :--- | :--- | :--- |
| `git-worktree` | Selects a worktree before a task changes files and reuses it for follow-up work. | [skills/git-worktree/SKILL.md](./skills/git-worktree/SKILL.md) |

### Using git-worktree

For an independent task, the skill creates a worktree at the intended commit or reuses one already on the task branch. If the task depends on uncommitted changes, it uses the checkout that holds those files. When you ask to remove a worktree, it checks for local changes and preserves the branch for future use.

For example, ask “Continue the `fix/canvas-zoom` task in its existing worktree, using my uncommitted changes.”

## Installation

Install skills from this repository using the [Skills CLI](https://skills.sh):

```bash
# List available skills in this repository
npx skills add sammybyte/skills --list

# Install all skills
npx skills add sammybyte/skills

# Install only git-worktree
npx skills add sammybyte/skills --skill git-worktree

# Install globally (user-level)
npx skills add sammybyte/skills --skill <skill-name> -g

# Check for and apply updates
npx skills check
npx skills update
```

## Repository Structure

```text
.
├── skills/
│   └── <skill-name>/
│       ├── SKILL.md        # Required: YAML frontmatter + core instructions
│       ├── scripts/        # Optional: executable helper scripts
│       ├── references/     # Optional: detailed reference docs (loaded on demand)
│       └── assets/         # Optional: templates, schemas, or static files
├── AGENTS.md               # Authoring conventions for AI coding agents
├── CONTRIBUTING.md         # Contributor guide and SKILL.md starter template
├── LICENSE                 # MIT License
└── README.md               # Repository overview and skills catalog
```

## Contributing

See [CONTRIBUTING.md](./CONTRIBUTING.md) for the `SKILL.md` starter template, naming conventions, and checklist before adding or updating a skill.

## License

This repository is licensed under the [MIT License](./LICENSE).
