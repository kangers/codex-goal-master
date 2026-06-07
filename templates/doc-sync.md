# 文档同步模板

```text
/goal Bring docs for [feature/API] up to date with the current implementation.
Inputs: [source paths], [docs paths], [OpenAPI/schema paths].
Outcome:
- README/docs describe the current behavior;
- examples compile or pass documented smoke checks;
- broken links are fixed;
- `docs_update_summary.md` lists changed sections and verification.
Constraints:
- do not change runtime code unless a doc example cannot work due to an obvious typo in sample code;
- do not invent behavior not present in code.
Verification: run [docs build command], [example test command], and link checker if available.
Pause if product behavior is ambiguous or undocumented.
```
