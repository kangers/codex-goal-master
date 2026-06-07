# 性能优化模板

```text
/goal Reduce [service/page/job] p95 latency from the current baseline to below [target] using [benchmark command].
Before changing code, run the benchmark once and record the baseline in `GOAL_PROGRESS.md`.
Allowed writes: [paths].
Do not change public API contracts, database schema, auth behavior, or user-visible semantics.
Make one focused change at a time. After each meaningful change, rerun the smallest relevant test and then the benchmark.
Stop only when:
1. benchmark output shows p95 < [target] for [N] runs or a stable median;
2. `npm test` and `npm run typecheck` pass;
3. `GOAL_PROGRESS.md` records baseline, attempts, final evidence, and risks.
Pause if 5 focused attempts fail to improve p95 or if production-only credentials are required.
```

## 注意事项

- 明确 baseline
- 固定测试数据，避免只看一次 benchmark
- 防止通过删除功能"优化"（列 Constraints）
- 如波动大，要求多次运行取中位数
