---
name: git-worktree
description: >-
  Selects or reuses an isolated Git worktree before an independent task changes
  repository files. It also handles requests to locate, create, verify, or
  remove linked worktrees.
---

# Git Worktree

Before an independent task changes files in a Git repository, select its
dedicated branch and worktree. Read-only inspection can stay in the current
checkout. Follow applicable repository instructions, including `AGENTS.md`.

## Select or reuse a worktree

Inspect the current checkout and the registered paths and branches.

```bash
git rev-parse --show-toplevel
git status --short --branch
git worktree list --porcelain
```

- If the task depends on staged, unstaged, or untracked files, continue in the
  worktree that holds them, even if a task branch has yet to be created.
  A new worktree starts at a commit with its own index and working files.
  If a separate checkout is required, identify the task's changes first,
  transfer only those changes, and verify them in the destination.
- Reuse the task's registered worktree for other follow-ups.
- If the local task branch exists without a worktree, attach it at a free path.
  For a new task, create a branch at the intended base commit.
- If a separate checkout of a specific commit is needed, create a detached
  worktree at that SHA.

Keep one active writer per worktree. Resolve unexpected paths, branch
mismatches, locks, or conflicting ownership before using a checkout.

## Name the task workspace

Use a short, meaningful description in lowercase English kebab-case. Replace the
branch slash with a hyphen in the worktree directory name.

| Work type | Branch | Worktree |
|---|---|---|
| Feature | `feat/<description>` | `.worktrees/feat-<description>` |
| Bug fix | `fix/<description>` | `.worktrees/fix-<description>` |
| Refactor | `refactor/<description>` | `.worktrees/refactor-<description>` |
| Performance | `perf/<description>` | `.worktrees/perf-<description>` |
| Test | `test/<description>` | `.worktrees/test-<description>` |
| Documentation | `docs/<description>` | `.worktrees/docs-<description>` |
| Maintenance | `chore/<description>` | `.worktrees/chore-<description>` |
| Experiment | `spike/<description>` | `.worktrees/spike-<description>` |
| Urgent fix | `hotfix/<description>` | `.worktrees/hotfix-<description>` |

Follow an established repository naming convention when one exists. Include a
task ID only when the project uses one. Omit agent names, model names, dates,
and version numbers unless a date or version is part of the task itself.

## Create and verify

Run management commands from the primary working tree. Use the repository's
configured worktree root or default to `.worktrees/` beneath the primary root.
For the default, run `git check-ignore -q -- .worktrees/`. If the directory is
unignored, add `/.worktrees/` on its own line to the local exclude file
identified by `git rev-parse --git-path info/exclude` and repeat the check.
If the directory is still unignored, use the repository's designated external
location or choose a free sibling path outside the primary working tree.

Set `tree` to the chosen path. For a new branch, set `branch` to its name and
`base_ref` to the intended base. Resolve the commit once and use that SHA.

```bash
base_sha=$(git rev-parse --verify "${base_ref}^{commit}") &&
  git worktree add -b "$branch" "$tree" "$base_sha"
```

For an existing local branch, use `git worktree add "$tree" "$branch"`.
For a detached checkout, use `git worktree add --detach "$tree" "$commit_sha"`
with the verified commit SHA.

Before using a new or resumed worktree, confirm its root, branch or detached
state, and local changes. For a new branch or detached checkout, compare
`HEAD` with the chosen SHA.

```bash
git -C "$tree" rev-parse --show-toplevel
git -C "$tree" status --short --branch
git -C "$tree" rev-parse HEAD
```

## Remove a linked worktree

When removal is requested, confirm the registered path and that the worktree
is idle. Inspect local files, including ignored files that removal can discard.

```bash
git -C "$tree" status --short --untracked-files=all --ignored
git -C "$tree" ls-files -v | sed -n '/^[a-zS] /p'
```

The second command lists paths marked assume-unchanged (lowercase tag) or
skip-worktree (`S` or `s`). Status can omit edits to these paths. For each
flagged file present on disk, compare its contents and mode with the index.
For a regular file, `git -C "$tree" cat-file --filters ":$path"` gives the
indexed contents in checkout form, where `path` is relative to the worktree
root. For a symlink, compare its link target with the indexed blob. Keep the
worktree until any differences are preserved and the checks succeed.

Preserve anything still needed. For a detached worktree, also check whether
its commits need a permanent reference. Run `git worktree remove "$tree"`
without force, then confirm the path is absent from
`git worktree list --porcelain`. The named branch remains available to attach
again.
