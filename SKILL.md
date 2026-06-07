---
name: writing-codex-goals
description: Use when the user asks to write a Codex /goal prompt, optimize a goal for long-running agent tasks, or turn a vague task into a goal with outcome/verification/constraints/boundaries/iteration/stop conditions. Also use when the user says "write a goal for this", "/goal怎么写", mentions Codex goal mode optimization, or needs a domain-specific goal template (performance, migration, flaky test, Sentry, coverage, dependency upgrade, security audit, doc sync, research, data analysis, email triage, backlog cleanup, product brief, PR prep).
---

# Writing Codex /goal Prompts

Codex `/goal` 将线程绑定到持久目标：多轮规划→执行→检查→修正，直到证据证明完成/阻塞/暂停。Goal 文本同时是起始 prompt 和完成标准。

**Goal = 完成契约，非任务描述。** 好 goal > 一个 prompt，< 一个开放 backlog。

## 铁律

用户第一句话通常只是方向，不是契约。缺失六要素中任一项 = goal 执行中的灾难：
- 跳过 Verification → 永远完不成
- 跳过 Stop Conditions → 无限循环烧 token
- 跳过 Constraints → 为达指标不择手段

**缺信息就追问，不能猜测。**

## 生命周期与命令

| 状态 | 含义 |
|---|---|
| active | 正在执行或可继续 |
| paused | 用户暂停 (`/goal pause`) |
| complete | 证据证明完成 |
| blocked | 缺权限/信息/外部服务/人工确认 |
| budget_limited | 达到 token 预算（≠ 失败，需交接报告) |
| usage_limited | 达到硬性配额限制 |
| cleared | 目标被清除 (`/goal clear`) |
| interrupted | 线程/工具/网络中断 |

**Goal 是线程状态，非全局记忆**。跨线程复用时写入 `GOAL.md`、`PLAN.md` 等仓库文件。

**Continuation 是事件驱动**，非后台守护进程。无工具调用的 turn 后自动 continuation 被抑制。`/plan` 不触发 continuation。

## When to Use /goal

```
终点清楚但路径未知？
  ├─ 是 → 继续
  │   ├─ 可机读验证(测试/benchmark/CSV/报告)？→ ✅ /goal
  │   └─ 依赖审美/商业判断？→ ❌ 只取可验证部分
  └─ 否 → ❌ 先 /plan 压成可验证形式
```

**适合**: 性能优化(有 benchmark)、迁移/重构(有 typecheck+test)、flaky test 修复、Sentry 错误清零、覆盖率提升、研究复现、数据报告、backlog 清理、邮件 triage、PR 准备

**不适合**: 一行修改、简单解释、"让代码更优雅"、主要由人拍板的决策、高风险生产操作(删数据/发邮件/改权限/部署到生产)

**一句话判断法**: "这个任务是否需要 Codex 在多轮中自主选下一步，且有可测试、可审计、可停止的完成条件？"

## 六要素框架

### 1. Outcome — 最终世界状态
```
❌ "优化 checkout 性能"          （方向）
✅ "checkout benchmark p95 <120ms"（状态）
```

### 2. Verification surface — 证明完成的证据
必须可运行/可读取：测试命令、benchmark、CSV、截图、报告文件。
验证面最好满足三点：Codex 能运行/读取、输出明确、人能复核。
如果验证面不存在，先让 Codex 创建验证脚本。

### 3. Constraints — 不能破坏什么
不改变公开 API、不降低测试覆盖率、不绕过安全校验、不禁用失败测试、不引入新依赖、不发邮件/外部消息、不关闭真实 issue、不进行 destructive operation。

### 4. Boundaries — 允许/禁止写入
```
Allowed writes: `packages/checkout/**`, `tests/checkout/**`
Do not edit: contracts, migrations, generated clients, deploy configs
```

### 5. Iteration policy — 每轮怎么做
- 每轮改一个假设
- 跑最小验证 → 需要时跑全量
- 恶化立即回滚
- 每轮记录 `GOAL_PROGRESS.md`（假设→变更→命令→结果→下一步）
- 不重复相同失败路线

### 6. Blocked stop condition — 何时停
- 5 次尝试无改善 → pause
- credentials 缺失 → pause
- 需要业务判断 → pause
- 外部服务不可用 → pause
- 需要生产操作 → pause
- 目标满足+证据充分 → complete

## 好 Goal 最小模板

```text
/goal [Outcome].
Verification: [commands/artifacts].
Constraints: [what must NOT change].
Boundaries: [allowed writes / forbidden paths].
Iteration: [one change at a time, rerun checks, log progress].
Stop when: [evidence proves completion].
Pause if: [blocked / human decisions / budget cap].
```

## 进阶模式

### 过拟合预防（量化/ML 类任务必备）
Train（近 1 年）优化，OOS（1-2 年前）只验证不改。Train↑ OOS↓ = 过拟合 = 回滚。参数趋极端 = 警示。每 5 轮 Meta-Review：趋势/过拟合/漂移/维度/复杂度/下一步。

### 外部系统操作（邮箱/Linear/Sentry/GitHub）
```
读权限: ✅  写权限: ❌（除非明确批准）
Draft-only. Read-only. No external writes without explicit approval.
Do not send, post, close, resolve, merge, deploy, delete, unsubscribe.
```

### 证据矩阵
完成前输出: `| Requirement | Evidence | Command/Link | Status | Notes |`。每项 pass/fail/blocked。不确定性 = 未完成。

### 组合技: /plan → /goal
先 `/plan Help me turn this vague task into a strong Codex goal...`，等 Codex 问完六要素，再把生成的 goal 粘回 `/goal`。

### 其他关键技巧
- **Checklist 写入文件**: 要求 `GOAL_CHECKLIST.md`，上下文压缩后细节不丢
- **最小反馈环**: 迭代用最小验证(单测试)，完成前跑全量
- **每轮一个变量**: 不同时改入口过滤+止盈
- **最佳版本跟踪**: `artifacts/best/` vs `artifacts/latest/`
- **行为预算**: "5 次无改善则 pause"，不用系统级 budget
- **拆分 goals**: 一个 goal > 一个 prompt，< 开放 backlog
- **Worktree 并行**: 每 goal 一个 worktree，不互踩模块

## 领域模板速查

详见 `templates/` 目录。[完整文档: README.md](./README.md) | [中文版: README_CN.md](./README_CN.md)

模板列表：
- **性能优化**: p95 阈值 + baseline 记录 + benchmark 命令
- **TypeScript strict 迁移**: tsconfig + typecheck + 小批量改错
- **Flaky test 修复**: N 次连续通过 + 不得 skip/weaken
- **Sentry 错误清零**: issue 列表 + 根因聚类 + 安全操作策略
- **覆盖率提升**: 阈值 + 行为测试优先 + 不改生产代码
- **依赖升级**: 版本 + lockfile + 记录 breaking changes
- **安全审计**: CVE/依赖 + 可达路径 + 只读报告
- **文档同步**: API/代码 → docs + 示例可运行 + 链接检查
- **研究复现**: Claims 清单 + 最小实验 + 区分 reproduced/blocked
- **数据分析报告**: 业务问题 + 可复现脚本 + 因果 vs 相关
- **邮件清理**: 分类策略 + 只归档不打开发送
- **Backlog 清理**: 只读分类 + 不关闭/删除/变更
- **产品证据简报**: 客户反馈整理 + 不替 PM 做决策
- **PR 准备**: 代码+测试+描述+不推不审

## 写 Goal 前三步改写

1. **动词→状态**: "优化 checkout" → "checkout p95 <120ms"
2. **感觉→证据**: "明显更快" → "`npm run bench` 三次中位数 <120ms"
3. **自由发挥→边界**: "随便改" → "只改 `packages/checkout/**` 和测试"

## 常见失败与修复

| 症状 | 原因 | 修复 |
|---|---|---|
| 无限循环 | 无停止条件 | 加"5轮无改善则暂停" |
| 过早宣布完成 | 无证据要求 | 加"必须输出 cmd output + checklist" |
| 改范围外文件 | 无 Boundaries | 加 Allowed/Forbidden paths |
| 删测试/降断言 | 无 Constraints | 加"Do not skip/delete/weaken tests" |
| Context 压缩后遗忘 | 进度只存对话 | 要求外部文件(GOAL_PROGRESS.md 等) |
| 指标改善行为崩 | 无 Constraints | 加"Preserve public behavior" |
| 一个改动多变量 | 无 Iteration policy | 加"One change per round" |
| Goal 不显示 | 版本/feature 未启用 | `codex features enable goals` |
| 破坏真实行为 | 为通过测试改代码 | 加"不要绕过边界/吞异常/删日志" |
| 修改范围失控 | 无 Boundaries | git diff --name-only 检查 |

## 启动前 10 问（终极清单）

1. 目标是最终状态而非模糊动作？
2. 有明确验证命令或产物？
3. 有量化阈值？
4. 写了不能改变的业务/安全约束？
5. 写了允许写入路径？
6. 写了禁止路径？
7. 写了每轮迭代方式？
8. 写了停止/暂停条件？
9. 要求保留外部进度日志？
10. 在 clean branch/worktree 上运行？

## 红牌 — STOP

- "用户说'改一下就行'，不需要完整 goal" → 先判断是否真需要 /goal
- "先写大概，验证命令等跑起来再说" → 无验证面 = 无锚之船
- "缺两三个要素问题不大" → 缺任一 = 定时炸弹
- "用户急，不问了直接写" → 追问只需 10 秒
- "跟之前差不多，改改就行" → 每个 goal 约束/边界/验证面可能完全不同
- "六要素太啰嗦" → 一个缺要素的 goal 执行的代价远超写它的时间

## 完成后审计

1. `git diff` 全量审查
2. 查看 GOAL_PROGRESS.md
3. 重新运行关键命令
4. 高风险代码人工 review
5. 检查新依赖/权限/网络调用
6. 检查不在边界内的文件修改
7. 生成 PR 描述和测试计划
8. CI 再跑一次再合并

## 参考来源

- OpenAI Developers — Follow a goal (developers.openai.com/codex/use-cases/follow-a-goal)
- OpenAI Cookbook — Using Goals in Codex
- OpenAI Developers — Codex CLI slash commands & config
- Claire Vo on Lenny's Podcast — Codex goal mode long-running tasks
- Chris Hayduk — Goal Mode checklist and experiment tracking
- J.D. Hodges — Goal quality five-point framework
