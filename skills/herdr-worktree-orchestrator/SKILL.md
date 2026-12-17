---
name: herdr-worktree-orchestrator
description: >-
  在隔离的 git worktree 与独立 herdr 标签页中编排 4 个角色 Agent（orchestrator、
  planner、coder、reviewer）完成跨文件开发、复杂修复或重构任务，并执行有界的
  “规划 → 编码 → 审查与修复”自动化闭环。禁止用于单文件微调、改文案/注释、纯代码阅读
  或无需运行验证的轻量任务。
---

# Herdr Worktree Orchestrator

在隔离的 `git worktree` 与独立 `herdr` 标签页（1+3 拓扑）中，以 **结构化配置驱动 + 单写入者 + 文件交付物 + 有界闭环** 编排 4 个角色 Agent 完成开发任务。

## 1. 适用边界

- **触发**：跨文件功能开发、复杂 Bug 修复、重构，或明确要求在独立 `git worktree` + `herdr` 四窗格中执行规划、编码、审查闭环的任务。
- **跳过（When NOT to use）**：单文件微调、改文案/注释、纯技术问答或代码阅读、无需跑测试验证的小改动——直接单窗格完成，不启动本流程。

## 2. 配置读取与前置校验（由调用方主会话执行）

执行任何写操作或创建窗格前，按顺序完成配置加载与环境校验：

1. **读取 Skill 同目录配置**：
   - 读取 [config.json](./config.json)，校验 JSON 有效且满足：
     - `roles.<role>.kind`（`orchestrator` / `planner` / `coder` / `reviewer`）均为非空字符串且属于本机 `herdr agent` 支持的 kind；
     - `roles.<role>.args` 均为字符串数组（允许 `[]`），`roles.<role>.env` 为键值对象（可选）；
     - `defaults.mode` 为 `"auto"` 或 `"plan_gate"`，`defaults.max_rounds >= 1`，`defaults.max_planner_escalations >= 0`，`defaults.wait_timeout_ms > 0`。
   - **缺失或校验失败**：立即停止并报告缺失路径或非法字段，禁止猜测或回退到未声明的默认命令。
   - **优先级**：用户在当前对话中显式指定的临时覆盖（如某角色 `kind`/`args`、`mode`、`max_rounds`）优先于 `config.json`，仅对本次任务生效，不回写配置文件。
2. **Pre-flight 环境检查**：
   - 校验 Herdr 托管环境：`test "${HERDR_ENV:-}" = 1` 且 `HERDR_WORKSPACE_ID`、`HERDR_PANE_ID` 非空、`herdr` CLI 可用；若未处于 Herdr 窗格内，立即停止并提示用户，禁止操控外部会话。
   - 校验处于有效 Git 仓库，记录主仓库根目录绝对路径 `{{REPO_ROOT}}` 与目标基准分支 `{{BASE_BRANCH}}`（优先级：用户指定 → `defaults.base_branch` → 当前分支）。
   - 生成 kebab-case `{{TASK_SLUG}}`，将 `${defaults.worktree_dir_prefix}{{TASK_SLUG}}` 基于 `{{REPO_ROOT}}` 解析为规范绝对路径 `{{WORKTREE_PATH}}`，任务分支为 `feat/{{TASK_SLUG}}` 或 `fix/{{TASK_SLUG}}`。
   - **冲突防覆写**：检查目标 worktree 目录、任务分支与 `herdr tab list --workspace "$HERDR_WORKSPACE_ID"` 同名标签页；任一已存在时立即停止并询问用户：**复用现场断点续跑**，还是**追加短后缀新建**。
3. **创建 Worktree 与环境同步**：
   - 基于 `{{BASE_BRANCH}}` 创建独立 `git worktree` 与 `{{TASK_BRANCH}}`。
   - 按 `defaults.sync_env_files` 从当前工作区复制存在的未追踪本地配置（包含 `.env`、`.env.local` 与 `Configs/Signing.xcconfig.local`，含子目录时自动创建父目录并保持相对路径一致），并确认这些文件已被 `.gitignore` 忽略、绝不纳入提交；按项目包管理器（优先 frozen lockfile）就地准备基础依赖，避免盲目软链 `node_modules` 破坏 pnpm/workspace 解析。
   - **幂等排除协作目录**：先检查 `git -C "{{WORKTREE_PATH}}" rev-parse --git-path info/exclude` 是否已包含 `.herdr-run/`，未包含时再追加，防止被 `git status` 或 `git add .` 纳入提交。

## 3. 4 窗格拓扑、唯一命名与角色契约落盘

在当前 workspace（`{{WORKSPACE_ID}}`）新建标签页并拆分为 1+3 拓扑，所有窗格 `cwd` 必须指向 `{{WORKTREE_PATH}}`：

| 窗格位置 | 角色 | 写入权限 | 配置路径 | 核心职责 |
| :--- | :--- | :--- | :--- | :--- |
| 左侧全高 | `orchestrator` | 仅限 `{{RUN_DIR}}/state.json` | `roles.orchestrator.{kind,args,env}` | 接管阶段二至阶段五的状态机推进、短指令路由、轮次/熔断控制与用户交互；**严禁修改业务代码** |
| 右侧上方 | `planner` | 仅限 `{{RUN_DIR}}/plan-v*.md` | `roles.planner.{kind,args,env}` | **只读**分析代码库与需求，输出改动范围、步骤、边界条件、可执行验证命令与验收标准 |
| 右侧中间 | `coder` | **唯一业务代码写入者** | `roles.coder.{kind,args,env}` | 严格在 `{{WORKTREE_PATH}}` 内按最新计划实现代码与测试，输出 `coder-round-{{ROUND}}.md` |
| 右侧下方 | `reviewer` | 仅限 `{{RUN_DIR}}/review-round-*.md` | `roles.reviewer.{kind,args,env}` | **只读**审查 `git diff` 并真实执行验证命令，按严重度分级输出审查结论与退出码 |

**建窗格、唯一命名、启动与契约落盘规则**：
1. **解析真实 Herdr ID**：使用 `herdr tab create --workspace "$HERDR_WORKSPACE_ID" --cwd "{{WORKTREE_PATH}}" --label "{{TASK_SLUG}}"` 与 `herdr pane split ... --cwd "{{WORKTREE_PATH}}"`（环境变量通过 `--env KEY=VALUE` 传入），从 JSON 响应直接读取 `{{TAB_ID}}`（`w<ws>:t<tab>`）与 4 个 `pane_id`（`w<ws>:p<pane>`），核对右侧自上而下为 `planner`、`coder`、`reviewer`。
2. **全局唯一 Agent 命名**：基于 `{{TASK_SLUG}}` 生成符合 `[a-z][a-z0-9_-]{0,31}` 且不与 `herdr agent list` 冲突的 4 个唯一名称（如 `<slug-prefix>-orch` / `-plan` / `-code` / `-rev`，总长 ≤ 32）。
3. **结构化启动 Agent**：针对每个角色，将 `args` 作为离散参数传给 `herdr agent start <agent-name> --kind <kind> --pane <pane-id> -- <args...>`（严禁拼接 shell 字符串或 `eval`），确认返回就绪后再进入下一步；若启动返回 `agent_not_ready` / `blocked`，停止交接并请用户在对应窗格处理登录或授权。
4. **角色 Prompt 文件化落盘**：按 [references/role-prompts.md](./references/role-prompts.md) 的变量约定替换占位符，将 4 份角色 System Prompt 写入 `{{RUN_DIR}}/prompts/{orchestrator,planner,coder,reviewer}.md`（避免向终端粘贴大段提示词）。

## 4. 文件交付、生命周期监听与跨窗格通信契约

禁止跨窗格粘贴大段 Prompt、Plan 或 Diff，统一通过 `{{RUN_DIR}}`（`{{WORKTREE_PATH}}/.herdr-run/{{TASK_SLUG}}`）传递上下文，静态模板以 `templates/` 为唯一真源：

| 静态模板文件（Skill 目录内） | 运行时生成文件（`{{RUN_DIR}}/` 内） | 维护角色 | 完成标记 |
| :--- | :--- | :--- | :--- |
| [templates/state.json](./templates/state.json) | `state.json`（`phase`: `init \| planning \| plan_gate \| coding \| reviewing \| completed \| halted`） | `orchestrator` | — |
| [templates/plan.md](./templates/plan.md) | `plan-v{{PLAN_VERSION}}.md`（`v1` 起，修订递增） | `planner` | `<!-- STATUS: DONE plan-v{{PLAN_VERSION}} -->` |
| [templates/coder-round.md](./templates/coder-round.md) | `coder-round-{{ROUND}}.md` | `coder` | `<!-- STATUS: DONE coder-round-{{ROUND}} -->` |
| [templates/review-round.md](./templates/review-round.md) | `review-round-{{ROUND}}.md` | `reviewer` | `<!-- STATUS: DONE review-round-{{ROUND}} -->` |

- **短指令派发**：交接指令与各阶段短指令统一维护在 [references/role-prompts.md](./references/role-prompts.md)；通过 `herdr agent prompt <agent-name> "<brief>"` 仅传递角色契约路径、模板路径、运行时交付路径与本轮动作。
- **生命周期优先监听（禁止忙轮询）**：
  1. 派发后先执行有界等待 `herdr agent wait <agent-name> --timeout {{WAIT_TIMEOUT_MS}}`，结合 `herdr agent get <agent-name>` 观察状态。
  2. 若为 `blocked`（审批/提问弹窗）或进程异常退出，读取可见画面后立即暂停并向用户汇报现场（绝不代用户确认）；若超时仍为 `working`，检查 `herdr agent read <agent-name> --source visible` 确认活跃后继续有界等待（连续多次无进展则暂停上报）。
  3. 仅当 Agent 进入 `idle`/`done` 后，校验目标交付文件已生成且末行匹配本轮/本版本唯一完成标记（避免旧文件标记误判）；若已 `idle` 但漏写标记，最多补发 1 次轻量提醒，仍缺失则暂停上报。

## 5. 五阶段执行流程与熔断机制

运行模式与上限取自 [config.json](./config.json) 的 `defaults.mode`（默认 `auto`）、`defaults.max_rounds`（默认 `3`）、`defaults.max_planner_escalations`（默认 `1`），状态机推进：`init -> planning -> [plan_gate] -> coding -> reviewing -> completed / halted`。

### 阶段一：初始化与控制面交接（调用方主会话）
完成第 2、3 节的环境检查、worktree 与依赖准备、1+3 建窗格与 4 角色启动、4 份 `prompts/*.md` 落盘，参照 [templates/state.json](./templates/state.json) 写入初始 `{{RUN_DIR}}/state.json`（`phase: "init"`、`plan_version: 1`）。随后用 [references/role-prompts.md](./references/role-prompts.md) 的交接短指令唤醒 `{{AGENT_ORCHESTRATOR}}`，向用户返回交接回执（`tab_id`、`worktree_path`、`task_branch`、4 个唯一 `agent_name`）即结束主会话驱动——**此后阶段二至阶段五由新标签页的 `orchestrator` 统一主导**，避免双大脑冲突。

### 阶段二：架构与规划（`orchestrator` → `planner`）
- `orchestrator` 将 `state.json` 置为 `phase: "planning"`，派发 `planner` 按 [templates/plan.md](./templates/plan.md) 生成 `{{RUN_DIR}}/plan-v1.md`。
- **可选 Plan 确认门禁（Plan Gate）**：`mode` 为 `auto` 且边界清晰时自动进入阶段三；若 `mode` 为 `plan_gate`，或涉及大型重构、高风险改动、多方案取舍时，将 `phase` 置为 `plan_gate`，在 `orchestrator` 窗格向用户汇报 `plan-v1.md` 核心摘要，获批后再放行。

### 阶段三：编码实现（`orchestrator` → `coder`）
- 将 `state.json` 置为 `phase: "coding"`、`round: 1`，派发 `coder` 读取 `plan-v1.md`，按 [templates/coder-round.md](./templates/coder-round.md) 输出 `{{RUN_DIR}}/coder-round-1.md`。
- **Coder 阻塞拦截**：进入阶段四前，先检查 `coder-round-{{ROUND}}.md` 的 `Status`：
  - `READY_FOR_REVIEW` → 进入阶段四审查；
  - `BLOCKED_NEED_PLANNER` → 跳过本轮审查，按下方 `ESCALATE_TO_PLANNER` 分支处理（若已达回退上限则直接熔断）。

### 阶段四：审查与修复闭环（上限 `defaults.max_rounds` 轮）
每轮将 `state.json` 置为 `phase: "reviewing"`，派发 `reviewer` 并把结论记入 `state.json` 的 `history`（含 `verdict`、`plan_version`、`blocker_count`、`nit_count`、`error_fingerprint`、`diff_hash`）：

1. **审查与强制实测**：`reviewer` 对照最新 `plan-v{{PLAN_VERSION}}.md` 与 `coder-round-{{ROUND}}.md` 审查 `git diff` 并**真实执行**全部必选验证命令，按 [templates/review-round.md](./templates/review-round.md) 输出 `review-round-{{ROUND}}.md`。
   - **证据强制**：严禁未运行验证命令给出 `PASS`，必须如实记录每条命令的退出码与输出摘要。
   - **严重度分级**：仅存在 **Blocker**（逻辑错误、验证失败、未达验收、安全隐患、越界改动）时判未通过；**Nit** 不得触发打回。
2. **判定与分支流转**：
   - **`VERDICT: PASS`**（无 Blocker 且验证命令全部退出码 0）：置 `phase: "completed"`，进入阶段五。
   - **`VERDICT: FAIL`（`round < max_rounds`）**：先计算包含 tracked 改动与未追踪业务文件的 `diff_hash`（详见 [references/role-prompts.md](./references/role-prompts.md)），并与上一轮比对防原地打转——若 `ERROR_FINGERPRINT` 完全一致，或 `diff_hash` 无实质变化，立即置 `phase: "halted"`、写入 `halt_reason` 并提前熔断上报；否则递增 `round`、置 `phase: "coding"`，派发 `coder` 按修复模板输出 `coder-round-{{ROUND}}.md` 后复查。
   - **`VERDICT: ESCALATE_TO_PLANNER`**（或 `coder` 上报 `BLOCKED_NEED_PLANNER`）：若 `planner_escalations < max_planner_escalations` 且未超出 `max_rounds`，递增 `planner_escalations` 与 `plan_version`，置 `phase: "planning"` 派发 `planner` 输出新版 `plan-v{{PLAN_VERSION}}.md`（必要时重新经用户确认），再递增 `round` 派发 `coder` 对照新版计划继续实施；超出上限则触发熔断。
   - **达到 `max_rounds` 仍未通过**：立即置 `phase: "halted"` 并写入 `halt_reason`，保留 worktree、`.herdr-run/` 交付物与窗格现场，向用户汇报各轮阻塞摘要。

### 阶段五：汇报、交付与安全清理确认（`orchestrator`）
1. 汇总输出：`worktree_path`、`task_branch`、`git diff --stat` 概览、最新 `plan_version`、`reviewer` 验证命令与退出码结果、保留的 Nit 建议（如有）。
2. 向用户确认两项操作（未经确认不自动执行）：
   - **代码交付**：保留未提交改动供检视 / 由 `coder` 按规范提交 commit / 准备合并或提 PR。
   - **现场处置**：保留 `herdr` 标签页与 worktree 供排查，还是执行安全清理。

## 6. 安全红线、非自杀清理与成功核验

- **单写入者铁律**：同一时间仅 `coder` 修改业务代码；`orchestrator`、`planner`、`reviewer` 严格保持调度/只读/验证职责。
- **隔离协作文件**：`.herdr-run/` 必须排除在 Git 追踪外，严禁被 `git add .` 暂存或提交。
- **高危操作禁令**：未经用户明确授权，任何角色严禁执行 `git push`、`git reset --hard`、`git branch -D` 或修改 `{{WORKTREE_PATH}}` 之外的业务文件。
- **安全清理顺序（禁止自杀中断）**：
  - **在 `orchestrator` 窗格内执行清理时**：
    1. 仅关闭右侧 3 个 worker 窗格（`herdr pane close` 关闭 `planner`、`coder`、`reviewer`），**严禁先关闭当前 `orchestrator` 所在标签页**；
    2. 检查 `{{WORKTREE_PATH}}` 是否存在未预期的未提交改动；
    3. 执行 `git -C "{{REPO_ROOT}}" worktree remove "{{WORKTREE_PATH}}"`（若因当前窗格 `cwd` 占用被系统拒绝，输出主会话可一键复制的 2 行外部清理命令）；
    4. 仅在用户明确同意后执行 `git -C "{{REPO_ROOT}}" branch -d "{{TASK_BRANCH}}"`；
    5. 向用户汇报清理完成并提示手动关闭本标签页。
  - **在主会话（标签页外）执行清理时**：按“先 `herdr tab close {{TAB_ID}}` → 核查工作树状态 → `git -C "{{REPO_ROOT}}" worktree remove "{{WORKTREE_PATH}}"` → 按确认删分支”顺序执行。

### 工作流成功核验清单（Verification）
- **阶段一完成核验**：`herdr agent list` 中 4 个唯一 `agent_name` 均在线且就绪，`{{RUN_DIR}}/prompts/*.md` 与初始 `state.json` 已落盘，`.herdr-run/` 未出现在 `git status` 中。
- **阶段四通过核验**：最新 `review-round-{{ROUND}}.md` 含 `VERDICT: PASS`、末尾带匹配的版本/轮次 `<!-- STATUS: DONE ... -->`、且表格中全部必选验证命令均有真实退出码 `0`。
- **阶段五结束核验**：用户确认交付与现场处置方式；若执行清理，`git -C "{{REPO_ROOT}}" worktree list` 中已无 `{{WORKTREE_PATH}}`。
