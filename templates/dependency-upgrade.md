# 依赖升级模板

```text
/goal Upgrade [dependency] from [current version] to [target version] in [repo/package].
Outcome: dependency is updated, lockfile is consistent, build/test/typecheck pass, and migration notes are written.
Allowed writes: package manifests, lockfiles, code required by documented breaking changes, tests, and `upgrade_notes.md`.
Do not upgrade unrelated dependencies.
Process:
1. inspect release notes/changelog if available;
2. update dependency;
3. run install;
4. fix compilation/test failures in focused batches;
5. record breaking changes and code changes.
Pause if the upgrade requires product/API decisions or external service credentials.
```
