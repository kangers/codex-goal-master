# 研究复现模板

```text
/goal Reproduce the key claims in [paper/report] as far as this workspace allows.
Create `CLAIMS.md` with headline claims, supporting claims, required data/code/metric, and status.
For each claim:
- identify the closest runnable experiment;
- implement the smallest reproduction;
- run it;
- save commands, parameters, outputs, and artifacts;
- compare against the source claim.
Output `reproduction_report.md` distinguishing reproduced, approximate, contradicted, and blocked claims.
Constraints:
- do not overstate results;
- do not treat missing data as success;
- record compute limits and random seeds.
Pause if required data or compute is unavailable.
```
