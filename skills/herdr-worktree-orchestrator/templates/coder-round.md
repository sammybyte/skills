# Coder Summary: {{TASK_SLUG}} (Round {{ROUND}})

- **Round**: {{ROUND}}
- **Plan Version**: v{{PLAN_VERSION}}
- **Status**: READY_FOR_REVIEW | BLOCKED_NEED_PLANNER

## 1. 改动文件清单
- `M` `<path/to/target-file>`：简要说明改动内容（若偏离计划需写明原因）
- `A` `<path/to/target-file.test>`：新增测试覆盖范围

## 2. 实现 / 修复说明
- （首轮）按 `plan-v{{PLAN_VERSION}}.md` 实施的关键逻辑摘要。
- （修复轮）逐项对应上一轮 `review-round-{{PREV_ROUND}}.md` 中 Blocker ID 的修复说明：
  - `B1`：已修正……

## 3. Coder 自测记录
- `<command>` -> exit code `<exit_code>`（摘要结果）

## 4. 遗留风险与 Escalation 说明
- 若无则填“无”；若发现计划存在架构障碍需回退 Planner，必须将顶部 `Status` 设为 `BLOCKED_NEED_PLANNER` 并在此明确说明原因。

<!-- STATUS: DONE coder-round-{{ROUND}} -->
