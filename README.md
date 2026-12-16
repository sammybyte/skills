# Agent Skills

A personal collection of reusable [Agent Skills](https://agentskills.io) following the open Agent Skills specification. Compatible with `npx skills` ([skills.sh](https://skills.sh)), Antigravity, Claude Code, Codex, Cursor, and other supporting coding agents.

## Skills Catalog

| Skill | Description | Path |
| :--- | :--- | :--- |
| `git-worktree` | Keeps small edits local, reuses task worktrees, and isolates substantial or conflicting work. | [skills/git-worktree/SKILL.md](./skills/git-worktree/SKILL.md) |
| `herdr-delegate` | Delegates a task through Herdr to Pi, Codex, or Claude Code and checks or follows up on an existing assignment. | [skills/herdr-delegate/SKILL.md](./skills/herdr-delegate/SKILL.md) |

### Using git-worktree

Small, low-risk edits stay in the current checkout when the branch fits and the edit won't interfere with other work. Follow-ups reuse the task's checkout, including any uncommitted changes they depend on. Substantial independent tasks, experiments, and parallel writers get dedicated worktrees.

For example, correcting a tooltip can stay local. Refactoring canvas zoom gets a dedicated worktree, and adding tests for that refactor reuses it. When you request removal, the skill checks for local changes and preserves the branch.

### Using herdr-delegate

Run `/herdr-delegate` in Antigravity CLI inside the intended Herdr pane. By default, the skill opens a Pi worker pane using Pi's locally configured model and reasoning level, then returns a receipt. Use `--dry-run` to preview the brief or `--wait` to collect the worker's report. See the [herdr-delegate guide](./skills/herdr-delegate/README.md) for prerequisites, follow-ups, and troubleshooting.

## Installation

Install skills from this repository using the [Skills CLI](https://skills.sh):

```bash
# List available skills in this repository
npx skills add sammybyte/skills --list

# Install all skills
npx skills add sammybyte/skills

# Install only git-worktree
npx skills add sammybyte/skills --skill git-worktree

# Install herdr-delegate for Antigravity CLI in the current project
npx skills add sammybyte/skills --skill herdr-delegate -a antigravity-cli --project

# Install globally (user-level)
npx skills add sammybyte/skills --skill <skill-name> -g

# Check for updates from the consuming project's root
npx skills check

# Update only git-worktree in this project
npx skills update git-worktree --project

# Update all skills in this project
npx skills update --project
```

For GitHub installs, push changes to the tracked branch before updating. Review the project's `skills-lock.json` and installed files after the update. See the [Skills CLI reference](https://github.com/vercel-labs/skills/blob/main/docs/commands.md#skills-update) for other scopes.

## Repository Structure

```text
.
├── skills/
│   └── <skill-name>/
│       ├── SKILL.md        # Required: YAML frontmatter + core instructions
│       ├── README.md       # Optional: user-facing installation and usage guide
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
