# herdr-delegate

**English edition · Based on v1.0.1**

Give one task to Pi, Codex, or Claude Code from an Antigravity CLI session running in Herdr. By default, the skill opens a new pane for Pi with its locally configured model and reasoning level, sends a short brief, and returns a receipt. You can keep working in the original pane.

The delegating agent reads [SKILL.md](./SKILL.md). This guide covers setup, usage, and troubleshooting.

## 1. Before you start

Use a trusted project on macOS or Linux. Install the Herdr executable and the **`herdr` skill for all three agents** — Antigravity CLI (`agy`), Pi (`pi`), and Codex (`codex`). This prerequisite applies regardless of which worker you select. Only the delegator needs `herdr-delegate`. Sign in to the delegator and the worker you plan to use. Git is needed for Git worktree checks.

Run `pi` in the intended project and use `/login` if your provider needs authentication. In `/model`, highlight a model and press `Ctrl+S` to save it as the default for new sessions. Use `/thinking` and `Ctrl+S` to save a startup reasoning level. Start a fresh `pi` session in the same directory to check both settings.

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

Check the proposed directory, model, scope, and return criteria. No worker has been started.

**Check the worker's local model**

```text
/herdr-delegate --wait
Report your provider, model, reasoning level, worktree root, branch, and HEAD.
Name one tracked source file. Do not edit files, build the project, or run tests.
```

Expect a second Herdr pane and a report tied to the current round. Compare the reported directory and HEAD with your own checkout. Compare the reported provider, model, and reasoning level with Pi's local defaults.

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
| Worker | `pi-a83f21` |
| Pane | `w1:p2` |
| Round | `pi-a83f21-r1` |
| Directory | `~/projects/image-editor` |
| Model selection | Pi local default |
| Task | Preserve annotation coordinates on Cancel |
| Check progress | `/herdr-delegate --status pi-a83f21` |

Keep your actual receipt. In the examples below, replace `pi-a83f21` with your worker name. Use one prompt at a time.

**Check once, without sending another task**

```text
/herdr-delegate --status pi-a83f21
```

**Wait for the task already in progress**

```text
/herdr-delegate --status pi-a83f21 --wait
```

**After the worker finishes, send a follow-up in the same session**

```text
/herdr-delegate --reuse pi-a83f21 --wait
The test covers one rotation. Add coverage for two rotations followed by Cancel.
Run the relevant tests and report the results.
```

A follow-up gets a new round ID. To request independent acceptance, explicitly ask the delegator to inspect the actual diff and rerun the relevant checks against your original criteria.

## 5. Reference

| Request | Behavior |
|---|---|
| `/herdr-delegate TASK` | Open a fresh Pi pane, send once, and return a receipt. |
| `/herdr-delegate pi --model PROVIDER/MODEL:high TASK` | Request high reasoning for this worker. Replace `PROVIDER/MODEL` with the provider and model ID from `pi --list-models`. |
| `/herdr-delegate codex TASK` | Use Codex CLI with its local defaults. |
| `/herdr-delegate claude TASK` | Use Claude Code with its local defaults. |
| `--model MODEL` | Override the new worker's native model ID. Only Pi accepts a `:level` suffix. Omit it to use Pi's local reasoning setting. |
| `--wait` | Collect the report. A 60-second wait interval is a status check, not a task deadline. |
| `--status WORKER` | Read the current assignment without sending input. |
| `--reuse WORKER` | Send a new round to the verified original worker after it becomes idle. |
| `--dry-run` | Preview a new task or follow-up without calling Herdr. |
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
| Worker name was reused | Check the pane, project path, and session identity against the original receipt before sending a follow-up. |

Keep credentials and sensitive logs out of briefs. Prompts and code context may be visible to local processes and sent to the selected model provider. The skill relies on the local tools' permission controls. Use an appropriately isolated environment for untrusted projects.

## 7. Release notes and references

The repository version uses Pi's local model and reasoning defaults. The original v1.0.1 release translated the skill into English and added this guide.

- [Herdr agent automation](https://herdr.dev/tui/docs/agent-automation/)
- [Herdr CLI reference](https://herdr.dev/tui/docs/cli-reference/)
- [Antigravity agent skills](https://antigravity.google/docs/skills/)
- [Pi command line](https://docs.pi.dev/latest/cli)
- [Pi subscriptions](https://docs.pi.dev/latest/subscriptions)
- [Pi environment variables](https://docs.pi.dev/latest/environment-variables)
