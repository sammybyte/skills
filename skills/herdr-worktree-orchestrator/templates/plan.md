# Implementation Plan: {{TASK_SLUG}}

- **Worktree**: `{{WORKTREE_PATH}}`
- **Branch**: `{{TASK_BRANCH}}` (based on `{{BASE_BRANCH}}`)
- **Plan Version**: v{{PLAN_VERSION}}

## 1. 任务目标与背景
简述要解决的核心问题、期望行为与上下文依据。

## 2. 改动范围（Scope）
### In-Scope（允许修改/新增的文件）
- `<path/to/target-file>`：新增 / 修改原因与职责
- `<path/to/target-file.test>`：补充对应的单元测试

### Out-of-Scope（严禁触碰）
- 明确列出不参与本次改动的模块、配置或公共接口

## 3. 实施步骤
1. **步骤一**：按依赖顺序写明具体改动点、函数签名或数据结构变化。
2. **步骤二**：具体逻辑实现与调用方适配。
3. **步骤三**：补充单元测试与边界用例。

## 4. 边界条件与风险控制
- 边界场景（如空输入、并发竞争、超时、权限失效）及处理策略
- 兼容性或回归注意事项

## 5. 必选验证命令（Verification Commands）
> `reviewer` 必须按顺序真实执行以下全部命令并记录退出码。

| 序号 | 检查项 | 命令 | 预期结果 |
| :--- | :--- | :--- | :--- |
| V1 | 类型检查 / Lint | `<typecheck or lint command>` | exit code 0 |
| V2 | 单元测试 | `<test command>` | 全部用例通过，exit code 0 |
| V3 | 构建检查 | `<build command>` | exit code 0 |

## 6. 验收标准（Acceptance Criteria）
- [ ] AC-1：核心功能行为满足需求描述
- [ ] AC-2：所有列出的边界条件均已覆盖且有测试验证
- [ ] AC-3：所有必选验证命令退出码为 0，且无计划外文件变更

## 7. 修订记录（Escalation 时追加）
- v1：初始计划

<!-- STATUS: DONE plan-v{{PLAN_VERSION}} -->
