# Writing Codex /goal Prompts — 终极指南

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Claude Code Skill](https://img.shields.io/badge/Claude%20Code-Skill-blue)](https://claude.ai/code)
[![Codex](https://img.shields.io/badge/OpenAI-Codex-green)](https://developers.openai.com/codex)

> 让 OpenAI Codex 的 `/goal` 模式发挥最大威力——把模糊任务转成可审计的"完成契约"。

## 目录

- [什么是 /goal](#什么是-goal)
- [快速开始](#快速开始)
- [/goal vs 普通 prompt](#goal-vs-普通-prompt)
- [六要素框架](#六要素框架)
- [何时用何时不用](#何时用何时不用)
- [生命周期与命令](#生命周期与命令)
- [14 个领域模板](#14-个领域模板)
- [启动前准备](#启动前准备)
- [运行中监督](#运行中监督)
- [完成后审计](#完成后审计)
- [进阶技巧](#进阶技巧)
- [失败模式与排障](#失败模式与排障)
- [产品经理落地指南](#产品经理落地指南)
- [团队治理](#团队治理)
- [速查清单](#速查清单)
- [参考来源](#参考来源)

---

## 什么是 /goal

`/goal` 是 Codex 的"目标模式"。普通 prompt 通常一轮就结束了；`/goal` 把当前线程绑定到一个**持久目标**上，Codex 会围绕这个目标持续规划、执行、检查、修正，直到**证据证明完成**或被阻塞/暂停/预算耗尽。

**官方定义**: 当任务需要跨多轮执行、直到达到可验证的停止条件时使用 `/goal`。

```text
典型任务: 迁移、重构、部署重试循环、实验、性能优化、研究复现、报告产出
```

`/goal` 的核心不是"让 Codex 多跑一会儿"，而是把任务改写成一份**完成契约**:

- 要达成什么结果
- 用什么证据证明结果已达成
- 不能改变什么
- 能在哪些范围内行动
- 失败/卡住/需要人工决定时如何停止
- 每轮尝试后如何记录、回顾、继续

---

## 快速开始

### 好 Goal 最小模板

```text
/goal [Outcome].
Verification: [commands/artifacts].
Constraints: [what must NOT change].
Boundaries: [allowed writes / forbidden paths].
Iteration: [one change at a time, rerun checks, log progress].
Stop when: [evidence proves completion].
Pause if: [blocked / human decisions / budget cap].
```

### 三步改写任何任务

| 步骤 | 从 | 到 |
|---|---|---|
| 动词→状态 | "优化 checkout" | "checkout p95 < 120ms" |
| 感觉→证据 | "明显更快" | "`npm run bench` 三次中位数 < 120ms" |
| 自由→边界 | "随便改" | "只改 `packages/checkout/**` 和测试" |

### 从差到好示例

```text
# ❌ 差
/goal Clean up the repo.

# ⚠️ 中
/goal Clean up unused code and make tests pass.

# ✅ 好
/goal Remove unused code from `packages/legacy-ui` only.
Verification:
- `pnpm test --filter legacy-ui` passes
- `pnpm build --filter legacy-ui` passes
- `git diff --name-only` shows changes only under `packages/legacy-ui/**`
Constraints:
- do not change public exports
- do not delete files unless static search + tests show unused
- do not edit generated files
Iteration: identify candidates → remove in small batches → rerun tests
Pause if usage cannot be determined statically.
```

---

## /goal vs 普通 prompt

| 维度 | 普通 prompt | `/goal` |
|---|---|---|
| **持续性** | 通常只当前回合 | 目标持久在线程状态中 |
| **停止依据** | 回答完就停 | 根据完成/暂停/清除/阻塞/预算等状态停止 |
| **适合任务** | 简短解释、局部编辑、一次性问答 | 长任务、多轮调试、多文件修改、实验循环 |
| **用户需提供** | 问题或任务 | 目标、验证面、约束、边界、迭代策略、阻塞条件 |
| **风险** | 可能遗漏上下文 | 可能消耗较多预算或在模糊目标上循环 |

---

## 六要素框架

### 1. Outcome — 最终世界状态

Outcome 是"结果状态"，不是"做事动作"。

```text
❌ "/goal Look into performance."     （探索动作）
✅ "/goal Reduce checkout p95 < 120ms."（目标状态）
```

### 2. Verification surface — 如何证明完成

验证面是"如何证明完成"。必须可运行或可读取。最好满足三点: Codex 能运行/读取、输出明确、人能复核。

常见验证面:
```text
npm test / npm run typecheck / npm run bench:checkout
pytest tests/payments / cargo test / go test ./...
python scripts/evaluate.py --json
coverage/lcov-report/index.html
reports/analysis.md
```

如果验证面不存在，先让 Codex 创建验证脚本:
```text
Before changing code, create `scripts/evaluate.py` that computes precision, 
recall, and coverage on `fixtures/eval.csv`.
Use that script as the stopping rule for subsequent iterations.
```

### 3. Constraints — 不能破坏什么

**没有约束的 goal 会诱导"投机取巧"。**

常见约束:
- 不改变公开 API / 数据库 schema / 安全校验
- 不降低测试覆盖率 / 不禁用失败测试
- 不引入新依赖 / 不修改生成文件
- 不访问生产系统 / 不发邮件或外部消息
- 不关闭真实 issue / 不进行 destructive operation

### 4. Boundaries — 可以动哪里

```text
Allowed writes:
- `packages/checkout/**`
- `tests/checkout/**`
- `scripts/bench/**`

Do not edit:
- `packages/payments/contracts/**`
- database migrations
- generated API clients
- deployment configs
```

### 5. Iteration policy — 每轮怎么做

```text
每轮改一个假设 → 跑最小验证 → 需要时跑全量
恶化立即回滚
每轮记录 GOAL_PROGRESS.md（假设→变更→命令→结果→下一步）
不重复相同失败路线
```

最小反馈循环原则: 先跑单测试→全量; 先 1% sample→全量; 先 local benchmark→CI benchmark。

### 6. Stop conditions — 何时停下

**Pause（暂停，不是失败）：**
```text
- 5 次尝试无改善
- credentials 缺失
- 需要业务判断
- 外部服务不可用 / 需要生产操作
- 需要删除文件/关闭 ticket/发消息/部署
```

**Complete（完成）：**
```text
所有验证命令通过 + GOAL_CHECKLIST.md 全部 pass + 最终报告完成
```

---

## 何时用何时不用

### ✅ 适合 /goal

1. **终点明确但路径未知** — "把 checkout p95 降到 120ms"
2. **需要多轮工具调用** — "修复所有 CI 失败并开 PR"
3. **需要自己发现工作清单** — "把项目迁到 TypeScript strict"
4. **有可机读验证面** — 测试/lint/benchmark/CSV/报告脚本
5. **需要长时间但仍可审计** — 迁移、研究复现、长期实验

### ❌ 不适合 /goal

- 一行修改、简单解释
- 完成条件模糊("让代码更优雅")
- 主要依赖审美或商业判断
- 高风险生产操作(删数据/改权限/发邮件/部署)

### 一句话判断法

> 这个任务是否需要 Codex 在多轮中自主选择下一步，且有可测试、可审计、可停止的完成条件？

是 → `/goal`。否 → 普通 prompt 或 `/plan`。

---

## 生命周期与命令

### 入口

- **Codex CLI**: `/goal <objective>`
- **Codex App**: composer 输入 `/goal` 或 UI "Set as goal"
- **IDE 扩展**: 也支持，适合"人在编辑器旁监督"的场景

### 生命周期命令

```bash
/goal <objective>   # 设置或替换目标
/goal               # 查看当前 goal 状态
/goal pause         # 暂停（等当前 turn 完成才生效）
/goal resume        # 恢复暂停的目标
/goal clear         # 清除目标
```

### 状态机

| 状态 | 含义 | 需人工介入？ |
|---|---|---|
| **active** | 正在执行或可继续 | 否 |
| **paused** | 用户暂停 | 是（resume） |
| **complete** | 证据证明完成 | 否（人工 review） |
| **blocked** | 缺权限/信息/外部服务/确认 | 是（提供信息或批准） |
| **budget_limited** | 达到 token 预算 | 是（查看交接报告） |
| **usage_limited** | 达到硬性配额 | 是 |
| **cleared** | 被清除 | — |
| **interrupted** | 线程/工具/网络中断 | 是（重启/resume） |

**重要**: `budget_limited` ≠ 失败 ≠ 完成。正确产物应包括: 已完成什么、还差什么、当前证据、下一步建议、风险和阻塞项。

### Goal 是线程状态，非全局记忆

- 不要指望另一个线程知道当前 goal
- 跨线程复用时写入文件: `GOAL.md`、`PLAN.md`、`EXPERIMENTS.md`
- 完成后如要转成团队规范，写成 `AGENTS.md`、README、测试脚本或 CI 配置

### Continuation 是事件驱动

Goal continuation 从安全 idle 线程边界继续。如果某轮无工具调用，下轮自动 continuation 被抑制。`/plan` 不触发 continuation。这不是无限后台进程，是**带目标状态的 agent loop**。

---

## 14 个领域模板

### 1. 性能优化

```text
/goal Reduce [service/page] p95 latency from current baseline to < [target] 
using [benchmark command].
Before changing code, run benchmark once and record baseline in GOAL_PROGRESS.md.
Allowed writes: [paths]. Do not change public API, DB schema, auth behavior.
Make one focused change at a time. Rerun smallest test then benchmark.
Stop when: benchmark p95 < target for 3+ runs; npm test + typecheck pass;
GOAL_PROGRESS.md records baseline, attempts, final evidence, risks.
Pause if 5 focused attempts fail or production credentials needed.
```

### 2. TypeScript Strict 迁移

```text
/goal Migrate [package] to TypeScript strict mode.
Outcome: tsconfig has "strict": true, `npm run typecheck -- [scope]` passes.
Allowed writes: [src], [tests], tsconfig, minimal type declarations.
Do not change runtime behavior, public API, generated clients, DB migrations.
Process: run typecheck → list error categories → fix in small batches → 
rerun typecheck → run unit tests → update migration_notes.md.
Pause if type errors reveal ambiguous business semantics.
```

### 3. Flaky Test 修复

```text
/goal Fix flaky tests in [suite] so `[command]` passes [N] consecutive runs.
Do not skip, delete, weaken, or mark tests flaky without explicit justification.
For each flaky test, record: failure signature → root cause → fix → verification.
Stop after [N] consecutive passes and flaky_test_report.md summary.
Pause if failure depends on external services not available locally.
```

### 4. Sentry 错误清零

```text
/goal Burn down high-volume Sentry issues for [project] without changing production config.
Inputs: [Sentry project/link], [repo], [time window].
Outcome: every issue fixed with evidence, deduped, or marked blocked with reason.
Verification: tests pass; each fix has code ref + test output + Sentry link;
sentry_burndown_report.md lists before/after.
Constraints: do not deploy, close, ignore, or resolve Sentry issues without approval.
Pause if production credentials, deployment, or business judgment required.
```

### 5. 覆盖率提升

```text
/goal Increase test coverage for [module] to ≥ [threshold]% with meaningful tests.
Verification: `[coverage command]` shows threshold%+; all tests pass.
Allowed writes: tests under [paths], fixtures, minimal util tests.
Do not change production behavior just to improve coverage.
Prioritize: happy path → error path → boundary cases → auth cases → regression.
Stop when coverage report + test output prove completion.
```

### 6. 依赖升级

```text
/goal Upgrade [dependency] from [vX] to [vY] in [repo].
Outcome: dependency updated, lockfile consistent, build/test/typecheck pass, 
migration notes written.
Allowed writes: package manifests, lockfiles, code for breaking changes, 
tests, upgrade_notes.md. Do not upgrade unrelated dependencies.
Process: inspect changelog → update dep → install → fix in batches → record.
Pause if upgrade requires product/API decisions or external credentials.
```

### 7. 安全审计

```text
/goal Audit [repo] for exposure to [CVE/advisory] — read-only risk report.
Do not modify code, deps, tickets, or production unless I approve.
Output security_audit_report.md with: affected packages/versions, reachable paths,
severity/exploitability, remediation, evidence links, unknowns/blocked.
Pause if private registry access or production inventory is needed.
```

### 8. 文档同步

```text
/goal Bring docs for [feature/API] up to date with current implementation.
Inputs: [source paths], [docs paths], [OpenAPI/schema].
Outcome: README/docs match behavior; examples compile/pass; links unbroken;
docs_update_summary.md lists changed sections + verification.
Constraints: do not change runtime code unless sample has obvious typo;
do not invent behavior not in code.
Verification: [docs build cmd], [example test cmd], link checker.
```

### 9. 研究复现

```text
/goal Reproduce key claims in [paper] as far as workspace allows.
Create CLAIMS.md with headline claims, supporting claims, data/code/metric needed.
For each claim: identify closest runnable experiment → implement → run → 
save cmds/params/outputs → compare against source.
Output reproduction_report.md distinguishing reproduced / approximate / 
contradicted / blocked claims.
Constraints: do not overstate; missing data ≠ success; record compute limits + seeds.
```

### 10. 数据分析报告

```text
/goal Produce reproducible analysis answering: [business question].
Inputs: [CSV/warehouse export/notebook].
Outcome: analysis/run.py (reproducible), analysis/report.md (exec summary + 
methods + charts + caveats), analysis/figures/, data quality notes.
Constraints: do not invent missing values/keys; separate evidence from causation;
prefer saved scripts over one-off notebook state.
Verification: rerun from clean state, confirm outputs regenerated.
```

### 11. 邮件清理

```text
/goal Triage inbox for [scope/time window] to only messages needing human action.
Action policy: label/archive only if allowed; DO NOT send emails; draft replies only.
Classification: needs reply / waiting on others / FYI-archive / promo-archive / unclear.
Outcome: inbox count reduced to [target] or report why not;
inbox_triage_report.md lists retained messages with reasons.
Pause before deleting, unsubscribing, sending, or irreversible changes.
```

### 12. Backlog 清理

```text
/goal Triage [Linear/Jira] backlog for [team] → reviewable cleanup plan.
Do not close, delete, assign, or change status without approval.
Classify each issue: keep+clarify / duplicate / obsolete-recommend close / 
needs PM / needs estimate / already solved.
Output: prioritized future-relevant issues, proposed closures with evidence,
duplicates grouped under canonical issue, draft comments for unclear items.
Pause if product strategy or customer commitment is unclear.
```

### 13. 产品证据简报

```text
/goal Consolidate customer feedback about [theme] from [sources] → product evidence brief.
Read-only unless I approve writes.
Output product_evidence_brief.md with: top themes, representative quotes,
affected segments, frequency/severity, linked evidence, open questions,
suggested product decisions.
Do not merge unrelated requests; no spurious statistical significance claims.
Pause if source access missing or privacy-sensitive data needs special handling.
```

### 14. PR 准备

```text
/goal Prepare reviewable PR for [task] on fresh branch.
Outcome: code satisfies requirements; tests/lint/typecheck pass;
PR_DESCRIPTION.md with summary, test plan, risks, screenshots;
no unrelated files changed.
Allowed writes: [paths]. Do not push, open PR, or request reviews without approval.
Pause if requirements conflict or destructive migration needed.
```

---

## 启动前准备

### 1. 更新 Codex + 启用 Goal

```bash
codex --version          # 至少 v0.128.0+
codex features list
codex features enable goals
```

或在 `~/.codex/config.toml` 中:
```toml
[features]
goals = true
```

### 2. 清理 Git 状态

```bash
git status
git checkout -b codex-goal/<task-name>
# 或用 worktree: git worktree add ../repo-goal -b codex-goal/<task-name>
```

**不要在 dirty repo 上跑长目标。**

### 3. 明确验证命令

```text
Verification:
- npm run lint
- npm run typecheck
- npm test
- npm run bench:checkout

# 慢命令分两层: 迭代用小验证，完成前跑全量
```

### 4. 设定写入边界

```text
Allowed writes: `src/checkout/**`, `tests/checkout/**`, `scripts/bench/**`, GOAL_PROGRESS.md
Do not edit: contracts, DB migrations, generated clients, deployment configs
```

### 5. 准备持久日志文件

长任务不要只依赖聊天上下文。要求 Codex 创建:
- `GOAL_PROGRESS.md` — 目标、baseline、尝试、结果、最终证据
- `PLAN.md` — 阶段计划
- `EXPERIMENTS.md` — 实验参数、指标、产物路径
- `DECISIONS.md` — 需人类确认或已做的选择
- `BLOCKERS.md` — 阻塞原因和解法

### 6. 设定权限与 Sandbox

安全默认值: 本地工作区可写、网络和危险操作受限、必要时逐步批准。
不要为省事开最大权限。

---

## 运行中监督

你的工作不是每一步都插手，而是监督关键边界:

- ✅ 是否按目标推进
- ✅ 是否跑了正确命令
- ✅ 是否开始改不该改的文件
- ✅ 是否重复失败路线
- ✅ 是否把错误隐藏掉
- ✅ 是否保留了进度记录
- ✅ 是否在遇到权限/业务判断时暂停

### 监督提示（直接插入对话）

```text
Pause after current command and summarize progress against the original goal.

Do not make further edits until you update GOAL_PROGRESS.md.

You are touching files outside allowed scope. Re-evaluate or revert.

Before continuing, create a checklist mapping each requirement to evidence.

This approach is repeating. Try a different hypothesis or pause after one more attempt.

Do not mark complete yet. Run full verification suite and include exact outputs.

This requires a product decision. Stop and list decision options instead of choosing.
```

---

## 完成后审计

Codex 标记 complete 不代表应该无审查合并。

1. `git diff` 全量审查
2. 查看 `GOAL_PROGRESS.md` 或报告
3. 重新运行关键命令
4. 高风险代码人工 review
5. 检查是否引入新依赖/权限/网络调用
6. 检查不在边界内的文件是否被修改
7. 要求 Codex 生成 PR 描述和测试计划
8. 合并前 CI 再跑一次

---

## 进阶技巧

### 1. 先 /plan 再 /goal

```text
/plan Help me turn this vague task into a strong Codex goal.
Interview me for missing success criteria, verification commands,
constraints, boundaries, iteration policy, and blocked stop conditions.
Then draft a final /goal command.
```

### 2. Checklist 写入文件

```text
Create GOAL_CHECKLIST.md before implementation.
Every requirement maps to one or more evidence items.
Before marking complete, audit checklist: pass/fail/blocked with evidence.
```

### 3. 最小反馈循环

```text
Use smallest fast verification during iteration.
Only run full suite before claiming completion.
```
例: 先跑单 test file→全量; 1% sample→全量; local benchmark→CI benchmark; mock event replay→真实告警。

### 4. 每轮只改一个假设

```text
Make one focused change per iteration. Do not bundle unrelated hypotheses.
If a change worsens metric, revert it or explain why it must stay.
```

### 5. 保留最佳版本

```text
Track best result in EXPERIMENTS.md.
If new attempt worsens score, do not overwrite best artifact.
Keep best under artifacts/best/ and latest under artifacts/latest/.
```

### 6. 行为预算阈值

```text
After 5 focused attempts without measurable improvement, pause and report.
Do not start a new broad refactor if previous two attempts did not 
improve the target metric.
```

### 7. "不得执行"比"要做什么"更清楚

```text
Read-only unless explicitly approved.
Do not send, post, close, resolve, merge, deploy, delete, unsubscribe,
or change permissions.
Draft proposed actions and wait.
```

### 8. 证据矩阵

```text
| Requirement | Evidence | Command/Link | Status | Notes |
|---|---|---|---|---|
```

### 9. 分解多个 Goal

一个 goal 应该大于一个 prompt，小于一个开放 backlog。差: `/goal Rewrite whole app, improve perf, add tests, update docs, fix bugs`。好: 5 个独立 goal 各司其职。

### 10. Worktree 并行

每 goal 一个 worktree/branch，明确边界。不要让两个 goal 修改同一模块。

---

## 失败模式与排障

### /goal 不显示
```bash
codex --version; codex features list; codex features enable goals
```
检查 `[features] goals = true`。如仍不显示，重启，确认配置路径。Cil 入口更稳定。

### Goal 总是失败
用最短 goal 测试功能可用性；不要第一次就粘贴超长目标；避免大段附件作 objective；重启/清除后重设；尝试 CLI。

### 无限循环
原因: 无停止条件、验证命令不稳定、外部服务一直失败、Compact 错误导致重复。
预防: `Pause after 5 attempts without improvement. If a command fails for same infrastructure reason twice, stop.`

### 过早宣布完成
预防: `Do not mark complete until every GOAL_CHECKLIST.md item is pass or blocked. Before completion, run full verification and include exact command outputs. Treat uncertainty as not complete.`

### 为通过测试而破坏行为
预防: `Do not skip, delete, weaken, or silence tests. Do not swallow errors merely to pass. Preserve public behavior. If a test appears wrong, pause and explain instead of changing unilaterally.`

### 修改范围失控
用 `git diff --name-only` 检查。预防: goal 中必须写 Allowed writes + Forbidden paths。

### 权限与 Sandbox 问题
不要立刻放宽全权限。先判断: 是否真的必要？能否用 fixture/mock/export 替代？是否只需读权限？能否在临时环境运行？

### Goal 太大
如果超过一天不收敛 → 拆分: 先修验证命令 → 最小失败集 → 一个 package → 全仓库 → 文档和 PR。

### 数据/知识工作误操作
默认: `Draft-only. Read-only. No external writes.` 即使工具支持写入，也不让 goal 自动发送/关闭/删除/合并/部署。

---

## 产品经理落地指南

PM 使用 `/goal` 的关键是把"模糊的产品愿望"转成"可验证的工作闭环"。

### 从需求到 Goal

```text
# ❌ 模糊
帮我整理用户反馈，看看要不要做导出功能。

# ✅ 可验证
/goal Consolidate feedback about export from [sources] → export_feature_evidence.md.
Read-only. Do not send messages or edit tickets.
Classify by: user segment, use case, pain severity, workaround, revenue signal, evidence.
Group duplicates, separate user evidence from internal guesses.
Output: top 5 use cases, evidence table, opportunity sizing caveats,
product decision options, questions requiring PM judgment.
```

### PM 的 /goal 不应"替你做决策"

```text
Do not decide roadmap priority.
Do not close customer commitments.
Do not message customers.
Do not change public docs or pricing.
Prepare recommendations and evidence for human review.
```

### PM 验收清单

- 证据链接是否真实？
- 是否混淆事实和推测？
- 是否遗漏关键用户群？
- 是否把少数声音夸大成趋势？
- 是否有不可验证的因果判断？
- 是否有隐私/权限问题？
- 是否列出需要人工决策的点？

---

## 团队治理

### AGENTS.md 模板

```markdown
# Agent Rules

## Verification
- Run `npm run lint`, `npm run typecheck`, and `npm test` before claiming completion.
- For checkout performance, run `npm run bench:checkout`.

## Safety
- Do not deploy, merge, push, delete data, rotate secrets, or change production config.
- Do not skip or weaken tests without explicit approval.

## Scope
- Prefer small focused changes.
- Keep progress notes in GOAL_PROGRESS.md for long-running tasks.

## Dangerous operations
- Ask for explicit confirmation before deleting, destructive migrations, 
  or modifying external systems.
```

### 权限分层

| 风险层级 | 允许 | /goal 自主执行？ |
|---|---|---|
| 低 | 本地读文件、运行测试、生成报告 | ✅ |
| 中 | 修改代码、安装 dev 依赖、生成 PR 草稿 | ✅ (需 review) |
| 高 | 写外部系统、关闭 issue、发邮件、部署 | ❌ 默认不自主 |
| 极高 | 删除生产数据、改权限、支付/退款 | ❌ 绝不应自动 |

### CI 集成

每个长 goal PR 附带: 原始 goal、GOAL_PROGRESS.md、测试命令和输出、风险说明、未完成/blocked 项、人工 review checklist。

---

## 速查清单

### 启动前 10 问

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

### 好 Goal 模板

```text
/goal [Outcome].
Verification: [commands/artifacts].
Constraints: [what must NOT change].
Boundaries: [allowed writes / forbidden paths].
Iteration: [one change at a time, rerun checks, log progress].
Stop when: [evidence proves completion].
Pause if: [blocked / human decisions / budget cap].
```

### 绝对不要这样写

```text
/goal Make the app better.
/goal Fix all bugs.
/goal Refactor everything.
/goal Clean up my work stuff.
```

### 验证面设计速查

| 任务 | 推荐验证面 | 补充证据 |
|---|---|---|
| 性能优化 | benchmark 命令 | baseline/final 对比 |
| 测试修复 | 单测+集成测试 | 连续通过次数 |
| 迁移 | typecheck+build+test | migration notes |
| 重构 | test+lint+API snapshot | diff summary |
| 覆盖率 | coverage report | 新增测试行为列表 |
| 安全审计 | lockfile scan | 可达性分析 |
| 数据分析 | 可复现脚本 | data quality notes |
| 文档同步 | docs build+link check | 更新摘要 |
| 邮件清理 | inbox count | 保留原因 |
| Backlog 清理 | issue 分类表 | 证据链接 |

---

## 参考来源

- [OpenAI Developers — Follow a goal](https://developers.openai.com/codex/use-cases/follow-a-goal)
- [OpenAI Cookbook — Using Goals in Codex](https://cookbook.openai.com/articles/using_goals_in_codex)
- [OpenAI Developers — Codex CLI slash commands](https://developers.openai.com/codex/cli/slash-commands)
- [OpenAI Developers — Prompting Codex / Goal mode](https://developers.openai.com/codex/prompting)
- [OpenAI Developers — Automate bug triage](https://developers.openai.com/codex/use-cases/automation-bug-triage)
- [OpenAI Developers — Iterate on difficult problems](https://developers.openai.com/codex/use-cases/iterate-on-difficult-problems)
- [OpenAI Developers — Analyze datasets and ship reports](https://developers.openai.com/codex/use-cases/datasets-and-reports)
- [Claire Vo on Lenny's Podcast — How to use OpenAI's Codex agent](https://lennyspodcast.com/how-to-use-openais-codex-agent-claire-vo-openai/)
- [Chris Hayduk — Why Codex Goal Mode is more than a long-running agent](https://www.linkedin.com/pulse/why-codex-goal-mode-more-than-long-running-agent-its-chris-hayduk-vg52c)
- [J.D. Hodges — How to use Codex Goal Mode](https://www.jd-hodges.com/blog/how-to-use-codex-goal-mode/)
- [Simon Willison — Codex CLI 0.128.0](https://simonwillison.net/2026/Apr/30/codex-cli-01280/)

---

## License

MIT © 2026
