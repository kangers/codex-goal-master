# Codex Goal Master

*Unlock the full power of OpenAI Codex `/goal` mode — turn vague tasks into auditable completion contracts.*

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Claude Code Skill](https://img.shields.io/badge/Claude%20Code-Skill-blue)](https://claude.ai/code)
[![Codex](https://img.shields.io/badge/OpenAI-Codex-green)](https://developers.openai.com/codex)

[中文版](README_CN.md) | English

---

## What is /goal?

`/goal` is Codex's goal mode. A regular prompt is one-and-done. `/goal` binds the current thread to a **persistent objective** — Codex plans, executes, checks, and corrects itself across multiple turns until **evidence proves completion**, or it gets blocked, paused, or hits budget limits.

At its core, `/goal` transforms a task into a **completion contract**:

- What outcome must be achieved
- What evidence proves it's done
- What must NOT change
- Where it can and cannot act
- When to stop trying and ask for help
- How to record and resume across turns

---

## Quick Start

### The Minimal Viable Goal

```text
/goal [Outcome].
Verification: [commands/artifacts].
Constraints: [what must NOT change].
Boundaries: [allowed writes / forbidden paths].
Iteration: [one change at a time, rerun checks, log progress].
Stop when: [evidence proves completion].
Pause if: [blocked / human decisions / budget cap].
```

### The 3-Step Rewrite

| Step | From | To |
|---|---|---|
| Verb → State | "optimize checkout" | "checkout p95 < 120ms" |
| Feeling → Evidence | "noticeably faster" | "`npm run bench` median < 120ms" |
| Freedom → Boundary | "change whatever" | "only `packages/checkout/**` + tests" |

### Bad → Good

```text
# ❌ Bad — no destination, no evidence, no stop condition
/goal Clean up the repo.

# ✅ Good — outcome, verification, constraints, boundaries, iteration, stop
/goal Remove unused code from `packages/legacy-ui` only.
Verification:
- `pnpm test --filter legacy-ui` passes
- `pnpm build --filter legacy-ui` passes
Constraints: do not change public exports; do not edit generated files
Iteration: identify → remove in small batches → rerun tests
Pause if usage cannot be determined statically.
```

---

## The Six-Element Framework

| # | Element | Question It Answers |
|---|---|---|
| 1 | **Outcome** | What end state must exist? (not what action to take) |
| 2 | **Verification surface** | What runnable/readable proof confirms it? |
| 3 | **Constraints** | What must NOT be broken or changed? |
| 4 | **Boundaries** | Where can it write? Where is forbidden? |
| 5 | **Iteration policy** | How does each round work? One hypothesis? Log everything? |
| 6 | **Stop conditions** | When to pause, when to declare complete? |

### 1. Outcome

```text
❌ "/goal Look into performance."     ← action, not state
✅ "/goal Reduce checkout p95 < 120ms." ← desired end state
```

### 2. Verification Surface

Must be runnable or readable — tests, benchmarks, CSV data, screenshots, report files. If no verification surface exists, have Codex create one before touching production code.

```text
npm test / npm run bench:checkout / pytest tests/ / cargo test
python scripts/evaluate.py --json
coverage/lcov-report/index.html
```

### 3. Constraints

**A goal without constraints invites corner-cutting.** Common constraints: don't change public API, don't lower test coverage, don't skip tests, don't introduce new dependencies, don't touch production systems, don't send external messages.

### 4. Boundaries

```text
Allowed: `packages/checkout/**`, `tests/checkout/**`, `scripts/bench/**`
Forbidden: contracts, DB migrations, generated clients, deployment configs
```

### 5. Iteration Policy

```text
One hypothesis per round → smallest relevant test → full suite if needed
Revert immediately if worse
Log: hypothesis → changes → commands → results → next step
Never repeat a failed approach
```

### 6. Stop Conditions

**Pause** (not failure — a handoff):
```text
- 5 attempts with no measurable improvement
- Missing credentials or blocked by external services
- Requires a business decision or production operation
- Would need to delete files, close tickets, send messages, or deploy
```

**Complete**: all verification commands pass + `GOAL_CHECKLIST.md` fully audited + final report delivered.

---

## /goal vs Regular Prompt

| Dimension | Regular Prompt | `/goal` |
|---|---|---|
| **Duration** | Usually one turn | Persists across turns |
| **Stops when** | Answer is given | Evidence proves completion, blocked, paused, or budget-limited |
| **Best for** | Explanations, single edits, reviews | Migrations, multi-file changes, experiment loops, bug hunts |
| **User provides** | Question or task | Outcome + verification + constraints + boundaries + iteration + stop |
| **Risk** | May miss context | May consume budget on vague goals |

**One-question litmus test:**

> Does this task require Codex to autonomously pick next steps across multiple turns, with testable, auditable, stoppable completion criteria?

Yes → `/goal`. No → regular prompt or `/plan`.

---

## Lifecycle & Commands

```bash
/goal <objective>   # set or replace goal
/goal               # view current goal status
/goal pause         # pause (takes effect after current turn)
/goal resume        # resume paused goal
/goal clear         # clear goal
```

| State | Meaning | Needs human? |
|---|---|---|
| `active` | Running or ready to continue | No |
| `paused` | User paused | Yes (resume) |
| `complete` | Evidence confirms done | No (human review recommended) |
| `blocked` | Missing permission/info/service/decision | Yes (provide or approve) |
| `budget_limited` | Token budget reached | Yes (review handoff report) |
| `cleared` | Goal removed | — |
| `interrupted` | Thread/tool/network interruption | Yes (restart/resume) |

**Critical**: `budget_limited` ≠ failure. The handoff should include: what's done, what remains, current evidence, next steps, risks, and blockers.

**Goals are thread-local state**, not global memory. For cross-thread reuse, persist to files: `GOAL.md`, `PLAN.md`, `EXPERIMENTS.md`. When a goal graduates to team practice, codify it into `AGENTS.md`, README, test scripts, or CI config.

---

## 14 Domain Templates

Full templates at [`templates/`](templates/).

1. **Performance** — p95 threshold + baseline + benchmark command
2. **TypeScript Strict Migration** — tsconfig + typecheck + small-batch fixes
3. **Flaky Test Fix** — N consecutive passes + no skip/weaken
4. **Sentry Error Burndown** — issue clustering + root cause + safety policy
5. **Coverage** — threshold + meaningful behavior tests
6. **Dependency Upgrade** — version bump + lockfile + breaking change notes
7. **Security Audit** — CVE/advisory → read-only risk report
8. **Doc Sync** — API/code → docs with runnable examples
9. **Research Reproduction** — claims checklist + minimal experiments + blocked notes
10. **Data Analysis Report** — business question → reproducible scripts + caveats
11. **Email Triage** — classify-only + draft replies + no send
12. **Backlog Cleanup** — read-only classification + no close/delete/assign
13. **Product Evidence Brief** — customer feedback consolidation + no PM decisions
14. **PR Prep** — code + tests + description + no push/review

---

## Pre-Flight Checklist

1. **Update & enable**: `codex --version` (≥ 0.128.0) → `codex features enable goals`
2. **Clean git**: `git checkout -b codex-goal/<task-name>` — never run long goals on a dirty repo
3. **Define verification commands**: specify exact commands and expected outputs
4. **Set write boundaries**: `Allowed: ...` / `Forbidden: ...`
5. **Prepare log files**: `GOAL_PROGRESS.md`, `PLAN.md`, `EXPERIMENTS.md`, `DECISIONS.md`, `BLOCKERS.md`
6. **Sandbox defaults**: local workspace writable, network/dangerous ops restricted, approve incrementally

---

## Mid-Flight Supervision

Monitor these boundaries, not every step:

> ✅ On-track toward goal? Correct commands? Files in scope? No repeated failures? Errors not hidden? Progress logged? Pausing for permissions/decisions?

### Intervention Prompts

```text
Pause after current command and summarize progress against the original goal.

Do not make further edits until you update GOAL_PROGRESS.md.

You are touching files outside allowed scope. Re-evaluate or revert.

Before continuing, create a checklist mapping each requirement to evidence.

This approach is repeating. Try a different hypothesis or pause after one more attempt.

Do not mark complete yet. Run full verification suite and include exact outputs.
```

---

## Post-Flight Audit

`complete` ≠ merge-ready. Always:

1. `git diff` full review
2. Read `GOAL_PROGRESS.md`
3. Re-run key commands
4. Human review high-risk code
5. Check for new deps, permissions, network calls
6. Verify no files outside boundaries were touched
7. Generate PR description + test plan
8. CI one more time before merge

---

## Pro Techniques

1. **`/plan` first**: `/plan Help me turn this vague task into a strong Codex goal. Interview me for the six elements. Then draft the final /goal command.`
2. **Checklist to file**: `GOAL_CHECKLIST.md` survives context compression
3. **Minimal feedback loop**: single test during iteration, full suite before completion
4. **One hypothesis per round**: never bundle unrelated changes
5. **Track best version**: `artifacts/best/` vs `artifacts/latest/`
6. **Behavioral budget**: "Pause after 5 attempts without measurable improvement"
7. **"Don't execute" louder than "do this"**: `Read-only unless approved. Draft-only.`
8. **Evidence matrix**: `Requirement → Evidence → Command → Status → Notes` table
9. **Decompose**: one goal > one prompt, < one open backlog
10. **Worktree isolation**: one worktree per goal, never overlap modules
11. **Out-of-sample guard**: Train (recent) + OOS (older) windows for quant/ML tasks
12. **Meta-Review every 5 rounds**: audit trend, overfitting, parameter drift, dimension coverage

---

## Failure Patterns

| Symptom | Cause | Fix |
|---|---|---|
| Infinite loop | No stop condition | Add "pause after N attempts" |
| Premature completion | No evidence requirement | Require command output + checklist audit |
| Scope creep | No boundaries | Add Allowed/Forbidden paths |
| Tests weakened | No constraints | "Do not skip/delete/weaken tests" |
| Context lost | Progress in chat only | Persist to GOAL_PROGRESS.md, etc. |
| Metric improved, behavior broken | No constraints | "Preserve public behavior" |
| Too many variables | No iteration policy | "One change per round" |

---

## Team Governance

### AGENTS.md Template

```markdown
# Agent Rules
## Verification
- Run `npm run lint`, `npm run typecheck`, `npm test` before claiming completion.
## Safety
- Do not deploy, merge, push, delete data, rotate secrets, or change production config.
- Do not skip or weaken tests without explicit approval.
## Scope
- Prefer small focused changes.
- Keep progress notes in GOAL_PROGRESS.md.
## Dangerous operations
- Ask for explicit confirmation before deleting, destructive migrations, or modifying external systems.
```

### Permission Tiers

| Tier | Allowed | Autonomous /goal? |
|---|---|---|
| Low | Read local files, run tests, generate reports | ✅ |
| Medium | Modify code, install dev deps, draft PRs | ✅ (review required) |
| High | Write external systems, close issues, send email, deploy | ❌ |
| Critical | Delete prod data, change permissions, payments/refunds | ❌ Never |

---

## Verification Surface Design

| Task | Verification | Supplement |
|---|---|---|
| Performance | Benchmark command | Baseline vs final |
| Test fix | Unit + integration tests | Consecutive pass count |
| Migration | Typecheck + build + test | Migration notes |
| Refactor | Test + lint + API snapshot | Diff summary |
| Coverage | Coverage report | New behavior list |
| Security audit | Lockfile scan | Reachability analysis |
| Data analysis | Reproducible script | Data quality notes |
| Doc sync | Docs build + link check | Change summary |
| Email triage | Inbox count | Retention reasons |
| Backlog cleanup | Issue classification table | Evidence links |

---

## References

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
