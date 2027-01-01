# AGENTS.md — `src`

VS Code extension source for the JSL language client, and its TypeScript compile options.

| File | Purpose |
| --- | --- |
| `extension.ts` | `activate` starts a `LanguageClient` with the `jsl-standalone` launcher (`.bat` on Windows) and `Trace.Verbose` tracing. Debug runs get `JAVA_OPTS` (JDWP port 8000) from `createDebugEnv`, but an environment `JAVA_OPTS` overrides it. The client is not pushed to `context.subscriptions`; `deactivate` calls `lc.stop()` without a guard. |
| `tsconfig.json` | TypeScript options: `target` and `lib` are `es6`, `module` is commonjs, `declaration` is true, `sourceMap` is false, `outDir` is `../out`. |
