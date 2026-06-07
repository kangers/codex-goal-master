# 覆盖率提升模板

```text
/goal Increase test coverage for [module] to at least [threshold]% while adding meaningful behavior tests.
Verification: `[coverage command]` shows [threshold]%+ for [module], and all existing tests pass.
Allowed writes: tests under [paths], test fixtures, and minimal test utilities.
Do not change production behavior merely to improve coverage.
Prioritize tests for:
1. successful path;
2. error path;
3. boundary cases;
4. permission/auth cases;
5. regression cases from recent bugs.
Stop only when coverage report and test output prove completion.
Pause if coverage tooling is broken or if required behavior is ambiguous.
```

## 注意事项

- 强调行为覆盖而非凑行数
- 防止写无意义测试刷指标
- 不得修改生产代码迎合测试
