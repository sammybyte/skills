# herdr-delegate

**English edition · Based on v1.0.1**

Give one task to Pi, Codex, or Claude Code from an Antigravity CLI session running in Herdr. By default, the skill starts Codex in a new pane with `gpt-6.3-astra` and `high` reasoning effort, sends a short brief, and returns a receipt. You can keep working in the original pane.

The delegating agent reads [SKILL.md](./SKILL.md). This guide covers setup, usage, and troubleshooting.

## 1. Before you start

Use a trusted project on macOS or Linux. Install the Herdr executable and the **`herdr` skill for all three agents** — Antigravity CLI (`agy`), Pi (`pi`), and Codex (`codex`). This prerequisite applies regardless of which worker you select. Only the delegator needs `herdr-delegate`. Sign in to the delegator and the worker you plan to use. Git is needed for Git worktree checks.

For optional Pi workers, run `pi` in the intended project and use `/login` if your provider needs authentication. In `/model`, highlight a model and press `Ctrl+S` to save it as the default for new sessions. Use `/thinking` and `Ctrl+S` to save a startup reasoning level. Start a fresh `pi` session in the same directory to check both settings.

## 2. Install or upgrade

Run both installation commands for one scope. For a project install, use the project or worktree where you will delegate.

```bash
# Install for the current project
npx skills add ogulcancelik/herdr --skill herdr -a antigravity-cli pi codex --project
npx skills add sammybyte/skills --skill herdr-delegate -a antigravity-cli --project
npx skills list -a antigravity-cli pi codex

# Install globally
npx skills add ogulcancelik/herdr --skill herdr -a antigravity-cli pi codex -g
npx skills add sammybyte/skills --skill herdr-delegate -a antigravity-cli -g
npx skills list -g -a antigravity-cli pi codex
```

Check that the `herdr` entry lists Antigravity CLI, Pi, and Codex. If an agent is missing, confirm that its CLI is installed and detected, then check the installation scope and reload or restart affected sessions. Project installs share `.agents/skills`, so all three may also see `herdr-delegate`.

To install from a local checkout, replace `sammybyte/skills` with the path to that checkout. For an existing project installation that tracks this repository on GitHub, run `npx skills update herdr-delegate --project` from the consuming project's root. Use `--global` for a global installation.

Open `agy` in a Herdr pane at the intended project or feature worktree. In an existing session, enter `/skills reload`. Confirm that `/herdr-delegate` appears in the slash command menu.

## 3. Try a safe first task

Enter these prompts in Antigravity CLI. The skill interprets the options in your message. You can also describe the same request in your own language.

**Preview without opening a pane**

```text
/herdr-delegate --dry-run Identify the files that handle cancellation in the crop editor. Do not change files.
```

Expect Codex with `gpt-6.3-astra` and `high` reasoning effort. Check the proposed directory, scope, and return criteria. No worker has been started.

**Check the default Codex worker**

```text
/herdr-delegate --wait
Report the worktree root, branch, HEAD, and any model and reasoning settings you can verify.
Name one tracked source file. Do not edit files, build the project, or run tests.
```

Expect a second Herdr pane and a report tied to the current round. Compare the directory and HEAD with your checkout. The receipt should show `gpt-6.3-astra` and `high` as selected settings. Check any observed values separately.

## 4. Delegate a change

In an image editor's feature worktree, you might use this prompt.

```text
/herdr-delegate
Fix the bug where cancelling a 90-degree rotation moves existing annotations.
Keep the original image and annotation coordinates unchanged on Cancel.
Add a regression test. Avoid unrelated refactoring. Do not commit or push.
```

An illustrative receipt might look like this.

| Field | Example |
|---|---|
| State | `DISPATCHED` |
| `worker` | `codex-a83f21` |
| `kind` | `codex` |
| `pane_id` | `w1:p2` |
| `session_id` | `pending` |
| `round` | `codex-a83f21-r1` |
| `workspace` | `<absolute-project-directory>` |
| `branch` | `feature/editor` |
| `baseline_head` | `<commit-at-dispatch>` |
| Selected model and reasoning effort | `gpt-6.3-astra` · `high` |
| Observed `provider`, `model`, `reasoning` | `pending` |
| Task | Preserve annotation coordinates on Cancel |
| Check progress | `/herdr-delegate --status codex-a83f21` |

Keep your actual receipt. A native session ID available at launch appears immediately. Otherwise the first matching report collected with `--wait` or `--status` fills pending fields. Missing observations appear as `unavailable`. A session path can help verify continuity even when the ID is unavailable. Outside Git, both Git fields are `n/a`.

In the examples below, replace `codex-a83f21` with your worker name. Use one prompt at a time.

**Check once, without sending another task**

```text
/herdr-delegate --status codex-a83f21
```

**Wait for the task already in progress**

```text
/herdr-delegate --status codex-a83f21 --wait
```

**After the worker finishes, send a follow-up in the same session**

```text
/herdr-delegate --reuse codex-a83f21 --wait
The test covers one rotation. Add coverage for two rotations followed by Cancel.
Run the relevant tests and report the results.
```

Check that the follow-up keeps the same worker and verified session, advances to `codex-a83f21-r2`, and records its own Git baseline. To request independent acceptance, explicitly ask the delegator to inspect the actual diff and rerun the relevant checks against your original criteria.

### Review and automatically repair a change

Add `--review` to a new task or follow-up to wait for the result and have the delegator review it. The same worker automatically fixes confirmed problems within the original scope. No extra reviewer starts.

```text
/herdr-delegate --review
Fix annotation drift on Cancel after one or two rotations. Add regression tests.

/herdr-delegate --reuse codex-a83f21 --review
Cover three rotations followed by Cancel and fix any drift in that case.
```

The first passing review ends the task. If review 1 fails, the worker receives one repair request. If review 2 fails, it receives a second. If review 3 fails, the delegator reports `NEEDS_CHANGES` and `REPAIR_LIMIT_REACHED` with unresolved findings. The work stays available in the original pane.

To review an existing assignment **without sending repairs**, use a status query.

```text
/herdr-delegate --status codex-a83f21 --review
```

The delegator waits for that round and reviews it once, read-only. A passing review alone does not imply that the delegator reran tests. See [review criteria and stop conditions](./references/review.md).

## 5. Reference

| Request | Behavior |
|---|---|
| `/herdr-delegate TASK` | Start Codex with `gpt-6.3-astra` and `high` reasoning effort, send once, and return a receipt. |
| `/herdr-delegate codex TASK` | Use the same Codex defaults. |
| `/herdr-delegate pi TASK` | Use Pi with its local model and reasoning settings. |
| `/herdr-delegate pi --model PROVIDER/MODEL:high TASK` | Request high reasoning for this worker. Replace `PROVIDER/MODEL` with the provider and model ID from `pi --list-models`. |
| `/herdr-delegate claude TASK` | Use Claude Code with its local defaults. |
| `--model MODEL` | Override the new worker's model. Codex keeps `high` reasoning effort. Only Pi accepts a `:level` suffix. |
| `--wait` | Collect the report. A 60-second wait interval is a status check, not a task deadline. |
| `--review` | Wait for delegator review and allow up to two automatic repairs on new tasks and follow-ups. Status queries stay read-only. |
| `--status WORKER` | Read the current assignment without sending input. |
| `--reuse WORKER` | Send a new round to the verified original worker after it becomes idle. |
| `--dry-run` | Preview a new task or follow-up, including any review plan, without calling Herdr or changing files. |
| `--` | End option parsing when the task itself starts with a flag. |

The worker can be identified by a live name or pane ID. A new pane gives the worker a separate conversation. It still shares files with other panes in the same worktree. Keep only one active writer per worktree.

## 6. Read results and recover safely

- **DISPATCHED** means Herdr accepted the submission. The default flow has no background monitor. Use the receipt to check later.
- **READY_FOR_REVIEW** means the worker returned evidence for this round. Review the actual changes before accepting them.
- **ACCEPTED** means the delegator performed the requested independent checks and found sufficient evidence.
- **BLOCKED** means something needs attention. Inspect the worker pane for sign-in, approval, a workspace mismatch, or conflicting edits.
- **UNCONFIRMED** means evidence is incomplete. Inspect the existing pane before resending anything. A timeout does not cancel ongoing work.

| Symptom | What to check |
|---|---|
| Slash command missing | Check the single folder level, run `/skills reload`, and look for duplicate global and project copies. |
| Herdr environment missing | Launch `agy` from the intended Herdr pane. Never set Herdr's session variables manually. |
| Worker startup fails | Check that the chosen CLI is available in the new pane, signed in, and allowed to access the project. Inspect `herdr --skill` for the local command syntax. |
| Pi settings cannot be verified | Check the model catalog and ask Pi to inspect `PI_PROVIDER`, `PI_MODEL`, and `PI_REASONING_LEVEL` with its own shell tool. |
| Worker looks idle but no result appears | Match the response to the current round ID. An echoed prompt or an old report is insufficient. |
| Worker restarted in the same pane | A changed native session ID or path stops reuse with `UNCONFIRMED`, even if the worker name and directory match. The original receipt stays intact. |
| No live session reference | Check `herdr agent get <worker>` and `herdr pane get <pane-id>` for `agent_session`. If continuity cannot be verified, `--status` remains read-only and `--reuse` sends nothing. A previous Pi report alone cannot identify today's pane occupant. |

Keep credentials and sensitive logs out of briefs. Prompts and code context may be visible to local processes and sent to the selected model provider. The skill relies on the local tools' permission controls. Use an appropriately isolated environment for untrusted projects.

## 7. Release notes and references

The repository version defaults to Codex with `gpt-6.3-astra` and `high` reasoning effort. These launch settings leave the user's Codex configuration unchanged. The original v1.0.1 release translated the skill into English and added this guide.

- [Herdr agent automation](https://herdr.dev/tui/docs/agent-automation/)
- [Herdr CLI reference](https://herdr.dev/tui/docs/cli-reference/)
- [Herdr native session references](https://herdr.dev/tui/docs/socket-api/)
- [Antigravity agent skills](https://antigravity.google/docs/skills/)
- [Pi command line](https://docs.pi.dev/latest/cli)
- [Pi subscriptions](https://docs.pi.dev/latest/subscriptions)
- [Pi environment variables](https://docs.pi.dev/latest/environment-variables)
