# Flaky Test 修复模板

```text
/goal Identify and fix flaky tests in [suite] so that `[command]` passes [N] consecutive runs locally.
Do not skip, delete, weaken, or mark tests flaky unless explicitly justified and approved.
Allowed writes: tests, test helpers, deterministic seeding/time mocks, and code directly responsible for nondeterminism.
First reproduce the failure by running `[command]` repeatedly or using the provided CI logs.
For each suspected flaky test, record:
- failure signature;
- root cause hypothesis;
- fix;
- verification command and output.
Stop only after [N] consecutive successful runs and a summary in `flaky_test_report.md`.
Pause if the failure depends on external services or credentials not available locally.
```

## 注意事项

- 先复现再修复
- 不得降低断言强度或 skip 测试
- 保留 failure signature 日志
