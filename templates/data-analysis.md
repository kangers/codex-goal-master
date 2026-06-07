# 数据分析报告模板

```text
/goal Produce a reproducible analysis answering: [business question].
Inputs: [CSV/warehouse export/notebook paths].
Outcome:
- `analysis/run.py` or notebook with reproducible steps;
- `analysis/report.md` with executive summary, methods, charts, caveats, and recommendations;
- chart files under `analysis/figures/`;
- data quality notes.
Constraints:
- do not invent missing values or join keys;
- separate observed evidence from causal claims;
- prefer saved scripts/artifacts over one-off notebook state.
Verification: rerun the analysis from a clean state and confirm outputs are regenerated.
Pause if key columns, definitions, or business rules are ambiguous.
```
