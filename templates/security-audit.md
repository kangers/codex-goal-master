# 安全审计模板

```text
/goal Audit [repo/package] for exposure to [advisory/CVE/package incident] and produce a read-only risk report.
Do not modify code, dependencies, tickets, or production systems unless I explicitly approve later.
Inputs: [advisory link], [lockfile paths], [deployment/service inventory].
Output: `security_audit_report.md` with:
- affected packages and versions;
- reachable usage paths;
- severity and exploitability assessment;
- recommended remediation;
- evidence links and commands used;
- unknowns or blocked checks.
Pause if private registry access or production inventory is required.
```
