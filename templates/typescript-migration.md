# TypeScript Strict 迁移模板

```text
/goal Migrate [package/app] to TypeScript strict mode.
Outcome: `tsconfig.json` has `"strict": true` for [scope], and `npm run typecheck -- [scope]` passes.
Allowed writes: [src paths], [test paths], tsconfig files, and minimal type declarations.
Do not change runtime behavior, public API contracts, generated clients, or database migrations.
Process:
1. run current typecheck and list error categories;
2. fix errors in small batches;
3. after each batch, rerun typecheck;
4. run unit tests before completion;
5. update `migration_notes.md` with major decisions.
Pause if a type error reveals ambiguous business semantics requiring human decision.
```

## 注意事项

- 强制小批量
- 每轮运行最相关命令
- 不要同时重构业务逻辑
- 对公开 API 和数据结构设边界
- 要求生成 migration notes
