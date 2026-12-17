---
name: git-worktree
description: >-
  Manages Git worktrees only when the user or an agent explicitly mentions
  "worktree" in the current task. It locates, creates, reuses, verifies, or
  removes linked worktrees. Task complexity, experiments, parallel development,
  and conflicting edits alone never trigger this skill.
---

# Git Worktree

## When to use this skill

Proceed only if the user or an agent has already mentioned `worktree` explicitly
in a request, plan, or handoff for the current task. Ignore mentions found only
in skill descriptions, repository files, or tool output. Without an explicit
mention, stop here. Apply the rules below only after activation.

## Decide whether isolation is needed

Honor the user's workspace choice and follow applicable repository instructions,
including `AGENTS.md`. Stay in the current checkout for read-only inspection
unless the user requests a separate one.

Before editing, check the branch, local changes, and registered worktrees.

```bash
git rev-parse --show-toplevel
git status --short --branch
git worktree list --porcelain
```

Keep one active writer per worktree. Resolve unexpected paths, branch
mismatches, locks, or conflicting ownership before using a checkout.

Apply the first matching rule unless the user specified a workspace.

1. **Required local changes.** Work where the task's staged, unstaged, or
   untracked files live. A new worktree starts at a commit. If isolation is
   required, transfer only the task's changes and verify them at the destination.
2. **Follow-up.** Reuse the task's checkout for review fixes, debugging, or
   related tests. If only its local branch remains, attach that branch.
3. **Isolation needed.** Use a dedicated worktree for experiments, parallel
   writers, or changes that would mix with unrelated work or land on an
   unsuitable branch.
4. **Small edit.** Stay in the current checkout when the change is clear,
   low risk, easy to verify and undo, and needs no separate review or merge.
   Examples include correcting a typo or adjusting a label's spacing.
5. **Other independent tasks.** Use a dedicated worktree for the remaining
   cases, such as substantial features, complex fixes, or cross-module refactors.

Judge risk by impact. A typo repeated across files can stay local, while a
one-line data migration may need isolation. When unsure, stay local for
low-risk edits and isolate work that could interfere with another task.

## Select an isolated worktree

Reuse a registered worktree on the intended task branch when available.
If the local branch exists without a worktree, attach it at a free path.
For a new task, create a branch at the intended base commit. For a separate
checkout of a specific commit, create a detached worktree at that SHA.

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

After creating a new worktree, copy `Configs/Signing.xcconfig.local` from the
current directory into the new worktree when present (preserve the `Configs/`
subdirectory, keep it gitignored, and never stage or commit it):

```bash
if [ -f "Configs/Signing.xcconfig.local" ]; then
  mkdir -p "$tree/Configs" &&
    cp "Configs/Signing.xcconfig.local" "$tree/Configs/Signing.xcconfig.local"
fi
```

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
