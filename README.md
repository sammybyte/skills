# Agent Skills

A personal collection of reusable [Agent Skills](https://agentskills.io) following the open Agent Skills specification. Compatible with `npx skills` ([skills.sh](https://skills.sh)), Antigravity, Claude Code, Codex, Cursor, and other supporting coding agents.

## Skills Catalog

| Skill | Description | Path |
| :--- | :--- | :--- |
| `git-worktree` | Manages Git worktrees only when the user or an agent explicitly mentions `worktree` in the current task. | [skills/git-worktree/SKILL.md](./skills/git-worktree/SKILL.md) |
| `herdr-delegate` | Delegates a task through Herdr to Pi, Codex, or Claude Code and checks or follows up on an existing assignment. | [skills/herdr-delegate/SKILL.md](./skills/herdr-delegate/SKILL.md) |
| `herdr-worktree-orchestrator` | Orchestrates 4 role agents (`orchestrator`, `planner`, `coder`, `reviewer`) in an isolated Git worktree and dedicated 1+3 Herdr tab with bounded plan-code-review loops. | [skills/herdr-worktree-orchestrator/SKILL.md](./skills/herdr-worktree-orchestrator/SKILL.md) |

### Using git-worktree

The skill activates only when you or an agent explicitly mention `worktree` in the current task. A request like “Refactor canvas zoom” alone does not trigger it. “Refactor canvas zoom in a worktree” does. An explicit mention in an agent's plan or handoff also counts.

Once active, the skill can keep small, low-risk edits local, reuse an existing checkout for follow-ups, or create a dedicated worktree for independent work. When you request removal, it checks for local changes and preserves the branch.

### Using herdr-delegate

Install the Herdr executable and the [`herdr` skill](https://github.com/ogulcancelik/herdr) for **all three agents** — Antigravity CLI (`agy`), Pi (`pi`), and Codex (`codex`). Only the delegator (`agy`) needs `herdr-delegate`.

Run `/herdr-delegate` in Antigravity CLI inside the intended Herdr pane. By default, the skill starts Codex in a new pane with `gpt-6.3-astra` and `high` reasoning effort, then returns a receipt. Use `--dry-run` to preview the brief or `--wait` to collect the worker's report. Add `--review` to have the delegator review the result and request up to two automatic repairs from the same worker. Status queries remain read-only. See the [herdr-delegate guide](./skills/herdr-delegate/README.md) for prerequisites, follow-ups, and troubleshooting.

### Using herdr-worktree-orchestrator

Use `herdr-worktree-orchestrator` for cross-file feature work, complex bug fixes, or refactors that benefit from an isolated Git worktree and verified review loops (skip it for lightweight single-file edits or pure code reading).

Invoke it from inside a Herdr-managed pane (`HERDR_ENV=1`). The caller session validates [config.json](./skills/herdr-worktree-orchestrator/config.json), creates a dedicated Git worktree and 1+3 Herdr tab, launches all four role agents (`agy` for `orchestrator`/`planner`, `pi` for `coder`, and `codex` for `reviewer` by default), writes role contracts to `.herdr-run/<task-slug>/prompts/`, and hands off Phases 2–5 to the `orchestrator` pane. Runtime artifacts (`state.json`, `plan-v*.md`, `coder-round-*.md`, `review-round-*.md`) stay excluded from Git via `.git/info/exclude`, with explicit user confirmation before code delivery or worktree cleanup.

## Installation

Install skills from this repository using the [Skills CLI](https://skills.sh):

```bash
# List available skills in this repository
npx skills add sammybyte/skills --list

# Install all skills
npx skills add sammybyte/skills

# Install only git-worktree
npx skills add sammybyte/skills --skill git-worktree

# Install both skills for delegation in the current project
npx skills add ogulcancelik/herdr --skill herdr -a antigravity-cli pi codex --project
npx skills add sammybyte/skills --skill herdr-delegate -a antigravity-cli --project

# Install herdr-worktree-orchestrator in the current project
npx skills add sammybyte/skills --skill herdr-worktree-orchestrator --project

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
