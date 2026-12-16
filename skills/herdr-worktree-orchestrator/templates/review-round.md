# Review Report: {{TASK_SLUG}} (Round {{ROUND}})

VERDICT: PASS | FAIL | ESCALATE_TO_PLANNER
ROUND: {{ROUND}}
PLAN_VERSION: v{{PLAN_VERSION}}
BLOCKER_COUNT: <integer>
NIT_COUNT: <integer>
ERROR_FINGERPRINT: <CODE_OR_KIND:rel_path:line | NONE>
DIFF_STAT: <git diff --stat summary>

## 1. 验证命令执行证据（必填）

| 序号 | 命令 | 退出码 | 关键输出摘要 |
| :--- | :--- | :--- | :--- |
| V1 | `<typecheck or lint command>` | `<exit_code>` | `<关键输出或错误摘要>` |
| V2 | `<test command>` | `<exit_code>` | `<用例通过/失败统计>` |
| V3 | `<build command>` | `<exit_code>` | `<构建结果摘要>` |

## 2. 验收标准核对
- [ ] AC-1：<核对结果说明>
- [ ] AC-2：<核对结果说明>
- [ ] AC-3：<核对结果说明>

## 3. Blockers（阻断项，必须修复）
> 无则填“无”；存在阻断项时按 `B1`、`B2` 编号逐条填写。

### B1：<阻断项标题>
- **位置**：`<rel/path/to/file>:<line>`
- **严重度**：Blocker（<Logic Bug / Test Failure / Typecheck / Security / Scope Violation>）
- **证据**：`<报错堆栈或客观事实>`
- **修复建议**：<具体可执行的修复方式与补充测试要求>

## 4. Nits（非阻断建议，不影响 PASS）
> 无则填“无”；存在建议时按 `N1`、`N2` 编号逐条填写。

### N1：<建议标题>
- **位置**：`<rel/path/to/file>:<line>`
- **建议**：<轻微优化或风格建议>

## 5. Escalation 说明（仅 `VERDICT: ESCALATE_TO_PLANNER` 时填写）
- 无

<!-- STATUS: DONE review-round-{{ROUND}} -->
