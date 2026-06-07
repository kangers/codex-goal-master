# Codex Goal Master

*释放 OpenAI Codex `/goal` 模式的全部威力——把模糊任务转成可审计的"完成契约"。*

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Claude Code Skill](https://img.shields.io/badge/Claude%20Code-Skill-blue)](https://claude.ai/code)
[![Codex](https://img.shields.io/badge/OpenAI-Codex-green)](https://developers.openai.com/codex)

[English](README.md) | 中文版

---

## 什么是 /goal

`/goal` 是 Codex 的目标模式。普通 prompt 一轮就结束；`/goal` 把当前线程绑定到**持久目标**——Codex 跨越多轮持续规划、执行、检查、修正，直到**证据证明完成**或被阻塞、暂停、预算耗尽。

核心是把任务改写成一份**完成契约**：

- 要达成什么结果
- 用什么证据证明
- 不能改变什么
- 允许和禁止的行动范围
- 何时停止尝试、请求人工介入
- 每轮如何记录、复盘、继续

---

## 快速开始

### 最小可行 Goal

```text
/goal [结果状态].
Verification: [验证命令/产物].
Constraints: [不能改变什么].
Boundaries: [允许写入 / 禁止路径].
Iteration: [每轮一个假设，跑验证，记日志].
Stop when: [证据证明完成].
Pause if: [阻塞 / 人工决策 / 预算上限].
```

### 三步改写任何任务

| 步骤 | 从 | 到 |
|---|---|---|
| 动词→状态 | "优化 checkout" | "checkout p95 < 120ms" |
| 感觉→证据 | "明显更快" | "`npm run bench` 中位数 < 120ms" |
| 自由→边界 | "随便改" | "只改 `packages/checkout/**` 和测试" |

### 差 → 好

```text
# ❌ 差 — 无终点、无证据、无停止条件
/goal Clean up the repo.

# ✅ 好 — 结果、验证、约束、边界、迭代、停止六要素齐全
/goal Remove unused code from `packages/legacy-ui` only.
Verification: 测试+构建通过，git diff 不涉及边界外文件
Constraints: 不改公开导出；不改生成文件
Iteration: 识别候选→小批量删→重跑测试
Pause if 静态分析无法判定是否在用。
```

---

## 六要素框架（The Six-Element Framework）

| # | 要素 | 回答的问题 |
|---|---|---|
| 1 | **Outcome 结果** | 最终世界状态是什么？（非动作） |
| 2 | **Verification 验证面** | 什么可运行/可读取的证据能证明完成？ |
| 3 | **Constraints 约束** | 什么绝对不能破坏或改变？ |
| 4 | **Boundaries 边界** | 可以写哪里？哪里禁止？ |
| 5 | **Iteration 迭代策略** | 每轮怎么做？一次一个假设？全部记日志？ |
| 6 | **Stop 停止条件** | 何时暂停？何时宣布完成？ |

### 1. Outcome

```text
❌ "/goal Look into performance."     ← 动作，非状态
✅ "/goal Reduce checkout p95 < 120ms." ← 期望的最终状态
```

### 2. Verification Surface

必须可运行或可读取：测试、benchmark、CSV、截图、报告文件。如果验证面不存在，让 Codex 先创建验证脚本再动生产代码。

```text
npm test / npm run bench:checkout / pytest tests/ / cargo test
python scripts/evaluate.py --json
coverage/lcov-report/index.html
```

### 3. Constraints

**没有约束的 goal = 诱导投机取巧。** 常见约束：不改公开 API、不降覆盖率、不跳过测试、不引入新依赖、不碰生产系统、不发送外部消息。

### 4. Boundaries

```text
允许: `packages/checkout/**`, `tests/checkout/**`, `scripts/bench/**`
禁止: contracts, DB migrations, generated clients, deployment configs
```

### 5. Iteration Policy

```text
每轮一个假设 → 最小相关测试 → 需要时跑全量
恶化立即回滚
记录: 假设→变更→命令→结果→下一步
不重复失败路线
```

### 6. Stop Conditions

**Pause**（暂停，不是失败——是高质量交接）:
```text
- 5 次尝试无改善
- 凭据缺失或被外部服务阻塞
- 需要业务决策或生产操作
- 涉及删除文件/关闭 ticket/发消息/部署
```

**Complete**: 所有验证通过 + `GOAL_CHECKLIST.md` 全部审计通过 + 最终报告交付。

---

## /goal vs 普通 Prompt

| 维度 | 普通 Prompt | `/goal` |
|---|---|---|
| **持续时间** | 通常一回合 | 跨多回合持久 |
| **停止时机** | 答案给出 | 证据证明完成/阻塞/暂停/预算耗尽 |
| **适合** | 解释、单次编辑、审查 | 迁移、多文件改动、实验循环、Bug 歼灭 |
| **用户提供** | 问题或任务 | 结果+验证+约束+边界+迭代+停止 |
| **风险** | 可能遗漏上下文 | 可能消耗预算在模糊目标上 |

**一句话判断法**：

> 任务是否需要 Codex 在多轮中自主选择下一步，且有可测试、可审计、可停止的完成条件？

是 → `/goal`。否 → 普通 prompt 或 `/plan`。

---

## 生命周期与命令

```bash
/goal <objective>   # 设置或替换目标
/goal               # 查看当前 goal 状态
/goal pause         # 暂停（当前 turn 完成后生效）
/goal resume        # 恢复
/goal clear         # 清除
```

| 状态 | 含义 | 需人工？ |
|---|---|---|
| `active` | 执行中或可继续 | 否 |
| `paused` | 用户暂停 | 是 (resume) |
| `complete` | 证据确认完成 | 否 (建议人工 review) |
| `blocked` | 缺权限/信息/服务/决策 | 是 (提供或批准) |
| `budget_limited` | Token 预算用尽 | 是 (查看交接报告) |
| `cleared` | 已清除 | — |
| `interrupted` | 线程/工具/网络中断 | 是 (重启/resume) |

**关键**: `budget_limited` ≠ 失败。交接报告应包含：已完成/未完成/当前证据/下一步/风险/阻塞项。

**Goal 是线程本地状态**，非全局记忆。跨线程复用时写入文件：`GOAL.md`、`PLAN.md`、`EXPERIMENTS.md`。完成后的 goal 如需固化为团队规范，写入 `AGENTS.md`、README、测试脚本或 CI 配置。

**Continuation 是事件驱动**的，非后台守护进程。无工具调用的 turn 后自动 continuation 被抑制。

---

## 14 个领域模板

完整模板见 [`templates/`](templates/) 目录。

1. **性能优化** — p95 阈值 + baseline + benchmark 命令
2. **TypeScript Strict 迁移** — tsconfig + typecheck + 小批量改错
3. **Flaky Test 修复** — N 次连续通过 + 不得 skip/weaken
4. **Sentry 错误清零** — issue 聚类 + 根因定位 + 安全操作策略
5. **覆盖率提升** — 阈值 + 有意义的边界行为测试
6. **依赖升级** — 版本 + lockfile + breaking changes 记录
7. **安全审计** — CVE/依赖 → 只读风险报告
8. **文档同步** — API/代码 → docs + 示例可运行
9. **研究复现** — claims 清单 + 最小实验 + blocked 标注
10. **数据分析报告** — 业务问题 → 可复现脚本 + caveats
11. **邮件清理** — 只分类 + 草稿回复 + 不发送
12. **Backlog 清理** — 只读分类 + 不关闭/删除/分派
13. **产品证据简报** — 客户反馈整理 + 不替 PM 做决策
14. **PR 准备** — 代码 + 测试 + 描述 + 不推送/不请求 review

---

## 启动前准备

1. **更新并启用**: `codex --version` (≥ 0.128.0) → `codex features enable goals`
2. **清理 Git**: `git checkout -b codex-goal/<task-name>` — 绝不在脏仓库跑长 goal
3. **定义验证命令**: 精确到命令和预期输出
4. **设置写入边界**: `允许: ...` / `禁止: ...`
5. **准备日志文件**: `GOAL_PROGRESS.md`, `PLAN.md`, `EXPERIMENTS.md`, `DECISIONS.md`, `BLOCKERS.md`
6. **Sandbox 默认**: 本地可写，网络/危险操作受限，逐步审批

---

## 运行中监督

监督关键边界，不是每一行代码：

> ✅ 按目标推进？跑了正确命令？文件在范围内？无重复失败？错误未隐藏？进度已记录？权限/决策时暂停？

### 干预提示

```text
在完成当前命令后暂停，总结与原始目标的进度对比。

更新 GOAL_PROGRESS.md 之前不要再做任何编辑。

你正在修改范围外的文件。重新评估或回滚。

继续之前创建 checklist——每个需求映射到证据。

这个方向在重复。换一个假设，或在再试一次后暂停。

先别标记完成。跑全量验证并附上确切输出。

这需要产品决策。停下来列出选项，不要擅自选择。
```

---

## 完成后审计

`complete` ≠ 可直接合并。始终：

1. `git diff` 全量审查
2. 阅读 `GOAL_PROGRESS.md`
3. 重新运行关键命令
4. 高风险代码人工 review
5. 检查新依赖/权限/网络调用
6. 验证边界外文件未被触碰
7. 生成 PR 描述 + 测试计划
8. 合并前 CI 再跑一次

---

## 进阶技巧

1. **先 `/plan`**: `/plan Help me turn this vague task into a strong Codex goal...` 等 Codex 问完六要素再输出 goal
2. **Checklist 写文件**: `GOAL_CHECKLIST.md` 不受上下文压缩影响
3. **最小反馈循环**: 迭代用单测试，完成前跑全量；1% sample → 全量
4. **每轮只改一个假设**: 绝不捆绑不相关的改动
5. **追踪最佳版本**: `artifacts/best/` vs `artifacts/latest/`
6. **行为预算**: "5 次无改善则暂停"
7. **"'不得执行'比'要做什么'更响"**: `Read-only. Draft-only. No external writes.`
8. **证据矩阵**: `需求 → 证据 → 命令 → 状态 → 备注` 表格
9. **拆分 goals**: 一个 goal > 一个 prompt，< 一个开放 backlog
10. **Worktree 隔离**: 一个 goal 一个 worktree，不重叠模块
11. **过拟合防护**: Train(近) + OOS(远) 双窗口，量化任务必备
12. **Meta-Review 每 5 轮**: 审计趋势、过拟合、参数漂移、维度覆盖

---

## 失败模式

| 症状 | 原因 | 修复 |
|---|---|---|
| 无限循环 | 无停止条件 | 加"N轮无改善即暂停" |
| 过早宣布完成 | 无证据要求 | 要求 command output + checklist 审计 |
| 范围失控 | 无 Boundaries | 加 Allowed/Forbidden paths |
| 测试被弱化 | 无 Constraints | "不得 skip/delete/weaken tests" |
| 上下文丢失 | 进度只在聊天里 | 写 GOAL_PROGRESS.md 等外部文件 |
| 指标好行为崩 | 无 Constraints | "Preserve public behavior" |
| 一次改太多 | 无 Iteration | "每轮只改一个" |

---

## 团队治理

### AGENTS.md 模板

```markdown
# Agent Rules
## Verification
- 完成前运行 `npm run lint`, `npm run typecheck`, `npm test`
## Safety
- 不部署、不合并、不推送、不删数据、不轮换密钥、不改生产配置
- 未经批准不跳过或弱化测试
## Scope
- 优先小范围聚焦改动
- 长任务在 GOAL_PROGRESS.md 记录进度
## Dangerous operations
- 删除、破坏性迁移、修改外部系统前请求明确确认
```

### 权限分层

| 层级 | 允许 | /goal 自主执行？ |
|---|---|---|
| 低 | 读本地文件、跑测试、生成报告 | ✅ |
| 中 | 改代码、装 dev 依赖、起草 PR | ✅ (需 review) |
| 高 | 写外部系统、关 issue、发邮件、部署 | ❌ |
| 极高 | 删生产数据、改权限、支付/退款 | ❌ 绝不 |

---

## 验证面设计

| 任务类型 | 推荐验证面 | 补充证据 |
|---|---|---|
| 性能优化 | Benchmark 命令 | Baseline vs final |
| 测试修复 | 单测+集成测试 | 连续通过次数 |
| 迁移 | Typecheck+build+test | Migration notes |
| 重构 | Test+lint+API snapshot | Diff summary |
| 覆盖率 | Coverage report | 新增行为列表 |
| 安全审计 | Lockfile scan | 可达性分析 |
| 数据分析 | 可复现脚本 | Data quality notes |
| 文档同步 | Docs build+link check | 变更摘要 |
| 邮件清理 | Inbox count | 保留原因 |
| Backlog 清理 | Issue 分类表 | 证据链接 |

---

## 参考来源

- [OpenAI — Follow a goal](https://developers.openai.com/codex/use-cases/follow-a-goal)
- [OpenAI Cookbook — Using Goals in Codex](https://cookbook.openai.com/articles/using_goals_in_codex)
- [OpenAI — Codex CLI slash commands](https://developers.openai.com/codex/cli/slash-commands)
- [OpenAI — Prompting Codex / Goal mode](https://developers.openai.com/codex/prompting)
- [OpenAI — Automate bug triage](https://developers.openai.com/codex/use-cases/automation-bug-triage)
- [OpenAI — Iterate on difficult problems](https://developers.openai.com/codex/use-cases/iterate-on-difficult-problems)
- [OpenAI — Analyze datasets and ship reports](https://developers.openai.com/codex/use-cases/datasets-and-reports)
- [Claire Vo on Lenny's Podcast](https://lennyspodcast.com/how-to-use-openais-codex-agent-claire-vo-openai/)
- [Chris Hayduk — Goal Mode beyond long-running agents](https://www.linkedin.com/pulse/why-codex-goal-mode-more-than-long-running-agent-its-chris-hayduk-vg52c)
- [J.D. Hodges — Codex Goal Mode guide](https://www.jd-hodges.com/blog/how-to-use-codex-goal-mode/)
- [Simon Willison — Codex CLI 0.128.0](https://simonwillison.net/2026/Apr/30/codex-cli-01280/)

---

## License

MIT © 2026
