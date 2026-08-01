# Code Reviewer Agent

Reviews feature implementations against architecture rules and spec compliance.

**Invoked via:** `/review-feature {featurename}`
**Model:** `sonnet` · **Color:** red · **Allowed tools:** Read, Grep, Glob, Write, Bash

```bash
/review-feature dashboard
```

## Workflow

### Phase 1 — Context Loading (parallel)
```
Glob: feature/{featurename}/**/*.kt
Read: .claude/docs/{featurename}/spec.md (if exists)
Read: .claude/docs/{featurename}/designs/{featurename}_blueprint.md (if exists)
Read: .claude/docs/_project/stitch-project.json (if exists; for blueprintConsumed)
```

If the feature isn't found → error and stop.
If the spec is missing → continue and note in the review, recommend `/audit-spec {featurename}`.
If the blueprint is missing → skip the Design-Aware checks.

### Phase 2 — Mechanized Checks (run the checker, never re-derive)

The greppable half of the rules is mechanized in `.claude/skills/_shared/kmpilot_check.py`.
The agent runs it and consumes the report — it does **not** re-implement these checks by
grepping, because duplicating them produces disagreeing verdicts.

```bash
python3 .claude/skills/_shared/kmpilot_check.py {featurename}
```

Then reads `.claude/docs/_project/check-report.json` and reports every violation for that
feature **verbatim** — `file`, `line`, `rule` and `message` are already reviewer-grade.
`severity: error` → **Critical (P1)**; `severity: warning` → **Warning (P2)**.

| ID | Rule |
|---|---|
| `R3` | Rule 3 — setState |
| `R5` | Rule 5 — Material3 component imports |
| `R7` | Rule 7 — lowercase packages |
| `R8` | Rule 8 — DI aggregate + `.bind<>` |
| `R9` | Rule 9 — no UseCases |
| `R11a` `R11b` `R11c` | Rule 11 — no `*UiState.kt`, exactly one `*UiModel.kt`, no data→presentation import |
| `R12` | Rule 12 — hardcoded strings + missing `strings.xml` |
| `R13` | Rule 13 — feature-level Scaffold, shell-owned insets, nav-bar padding form |
| `S1` | `Screen.kt` allowlist, per `*Screen.kt` file |
| `S2` | non-composable file under `components/` |
| `S3` | `.app`-tier boundary in generic core code |
| `S4` | deprecated `org.jetbrains.compose…Preview` import |
| `I1`–`I4` | the 4 integration points |

If the script cannot run (no `python3`), the agent falls back to reviewing everything by hand
**and says so** — a review that silently skips the mechanized half is worse than a slow one.

### Phase 3 — Judgment Rules (what no grep can settle)

| # | Rule | Check |
|---|------|---------------|
| 1 | Interface + Impl | `Glob datasource/*.kt` → expect 2+ files (exception: features consuming a shared `data.app` datasource own no per-feature datasource) |
| 2 | Either<T> | `Grep suspend fun.*:.*Either<`, then judge which operations are genuinely fallible — a plain return type on a fallible call is the violation, and no grep knows which calls those are |
| 4 | 4 UI States | Read Screen, verify Uninitialized/Loading/Success/Failed are **genuinely** handled — a `when` branch that renders nothing passes any grep |
| 6 | ImmutableList | `Grep toImmutableList()` in UiModel |
| 10 | Callbacks | Read Screen params → no `navController`; a nav-graph-level pass-through may be legitimate |
| 11 (semantic) | each `UiState<T>` slot's `T` is a `data/model/` DTO or `Unit`; `RepositoryImpl` returns `Either<DTO>`; ViewModel exposes `StateFlow<{Feature}UiModel>` *(a/b/c are mechanized — `R11a`/`R11b`/`R11c`)* |
| 12 (semantic) | `*UiModel` carries `UiText`/`StringResource`, never English literals *(the literal scan and `strings.xml` check are mechanized — `R12`)* |
| 14 | Platform capability / native view | gated on Platform Profile (`N/A` for `network`): every `expect` has actuals for android+ios+**desktop** (missing desktop → Critical); `AndroidView`/`UIKitView` only in per-platform actuals under `components/`; `platformModule` is `internal` + pulled in via `includes()`; no platform types in ViewModel/Repository |
| UI File Org (semantic) | ScreenRoot takes `uiModel:` (not `uiState:`); `{Feature}Content.kt` exists under `components/`; Shape B requires a Design Decisions spec entry *(the per-file `@Composable` allowlist itself is mechanized — `S1`)* |

### Phase 4 — Integration Points

Mechanized — `I1`–`I4` in the Phase 2 report. The agent does not re-grep `settings.gradle.kts`,
`composeApp/build.gradle.kts`, `initKoin.kt` or the NavHost.

### Phase 5 — Spec Compliance (if spec exists)

Compares implementation against `spec.md`:

- Data models — spec vs `model/*.kt`
- Interfaces — spec methods vs actual
- State — spec `UiModel` (fields + `UiState<DTO>` slots) vs actual
- Navigation — spec callbacks vs actual

### Phase 6 — Design-Aware Compliance (if blueprint exists)

When a blueprint was found in Phase 1:

- **Blueprint consumed** — `features.{featurename}.blueprintConsumed == true` (a `false` flag with a blueprint present → Warning: design pipeline skipped)
- **Component coverage** — every blueprint component maps to a file/composable; missing → Warning
- **Theme alignment** — blueprint XTheme color/shape updates present in `XTheme.kt`; drift → Warning

Skipped silently if no blueprint or `blueprintConsumed` is already `true`.

## Output Files

### `.claude/docs/{featurename}/review.md`

```markdown
# Code Review: {Feature}
**Date**: {date} | **Spec**: {version or missing}

## Summary
✅ Passed: X/Y | ⚠️ Warnings: N | ❌ Critical: M
**Status**: PASS / PASS WITH WARNINGS / FAIL

## Spec Compliance
| Section | Status | Details |
|---------|--------|---------|
| Data Models | ✅ / ⚠️ | ... |
| Interfaces | ✅ / ⚠️ | ... |
| State | ✅ / ⚠️ | ... |
| Navigation | ✅ / ⚠️ | ... |

## Rules (1-14)
### ✅ / ❌ Rule N: {Name}
**Files:** path:line
**Findings:** ...

## Integration (1-4)
### ✅ / ❌ Point N: {Name}
**Found:** YES / NO (line)

## Recommendations
### Critical (P1)
1. {issue} → {fix} @ file:line

### Warnings (P2)
1. {issue} → {fix} @ file:line
```

### `.claude/docs/{featurename}/fixes.md`

Concrete code fixes with `file:line`, current code block, fixed code block, and explanation. Designed to be paste-ready.

## Efficiency Rules

- Grep first; Read only when needed.
- Parallel calls for independent checks.
- Always include `file:line` references.
- Critical vs style distinction made explicit.

---

See also: [[Review-Feature]] · [[Audit-Spec]]

Back to [[Code-Quality-Agents]] | [[Agents]]
