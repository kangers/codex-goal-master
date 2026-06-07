# Sentry 错误清零模板

```text
/goal Burn down the current high-volume Sentry issues for [project/service] without changing production configuration.
Inputs: [Sentry project/link/export], [repo path], [time window].
Outcome: every issue in the selected list is either fixed with evidence, deduplicated under a fixed root cause, or marked blocked with reason.
Verification:
- relevant tests pass;
- each fixed issue has code reference, test/command output, and Sentry issue link or event example;
- `sentry_burndown_report.md` lists before/after status.
Constraints:
- do not deploy, close, ignore, or resolve Sentry issues without explicit approval;
- do not silence errors by swallowing exceptions unless behavior is documented and tested.
Pause if production credentials, deployment, or business judgment is required.
```

## 注意事项

- 先拉取 issue 列表，按根因聚类
- 从最高频/最高影响开始修
- 每个 issue: fixed with evidence / deduped / blocked
- 不得部署或关闭 issue 未批准
