# Code Reviewer Agent

Reviews feature implementations against architecture rules and spec compliance.

**Invoked via:** `/review-feature {featurename}`
**Model:** `sonnet` · **Color:** red · **Allowed tools:** Read, Grep, Glob, Write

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

### Phase 2 — Rule 11 Guardrail (grep gate, runs first)

Two cheap greps catch the most common architectural mistake; both must return empty:

```bash
grep -rEn 'import\s+\S+\.presentation\.' feature/{featurename}/src/commonMain/kotlin/**/data/   # data → presentation import
find feature/{featurename}/src/commonMain/kotlin -name '*UiState.kt'                             # forbidden *UiState.kt file
```

Either match → **Critical (P1)** under Rule 11. The rest of the review still completes.

### Phase 3 — Architecture Rules (grep-first)

| # | Rule | Check pattern |
|---|------|---------------|
| 1 | Interface + Impl | `Glob datasource/*.kt` → expect 2+ files (exception: features consuming a shared `data.app` datasource own no per-feature datasource) |
| 2 | Either<T> | `Grep suspend fun.*:.*Either<` |
| 3 | setState | `Grep _uiModel\.value\s*=` → 0; `Grep setState\s*\{` → 1+ |
| 4 | 4 UI States | Read Screen, verify Uninitialized/Loading/Success/Failed |
| 5 | X-Components | `Grep` Material3 **component** imports → 0 (`MaterialTheme` accessor allowed) |
| 6 | ImmutableList | `Grep toImmutableList()` in UiModel |
| 7 | Lowercase packages | `Grep package.*{featurename}` all lowercase |
| 8 | DI Binding | `Grep singleOf.*bind<` in Modules.kt (top-level `val {featurename}Module`) |
| 9 | No UseCases | `Grep UseCase` → 0 |
| 10 | Callbacks | Read Screen params → no `navController` |
| 11 | Single UiModel + DTO-wrapped UiState | exactly one `*UiModel.kt`, zero `*UiState.kt`; each `UiState<T>` slot's `T` is a `data/model/` DTO or `Unit`; repo returns `Either<DTO>` |
| 12 | No hardcoded strings | `strings.xml` exists if the feature renders text; grep display-text literals in `presentation/ui/**` → Critical unless preview fixture / control sentinel / single glyph / repository data; `*UiModel` carries `UiText`, not English literals |
| 13 | Single app-shell Scaffold | `Grep XScaffold\|Scaffold\b` in `presentation/ui/**` → 0 (use `XScreen`); `Grep contentWindowInsets\|safeDrawing\|statusBarsPadding\|imePadding` → 0; only allowed inset = bottom nav-bar on the feature's own bottom bar / scroll list (`navigationBars.exclude(ime)` form preferred for sticky CTAs) |
| 14 | Platform capability / native view | gated on Platform Profile (`N/A` for `network`): every `expect` has actuals for android+ios+**desktop** (missing desktop → Critical); `AndroidView`/`UIKitView` only in per-platform actuals under `components/`; `platformModule` is `internal` + pulled in via `includes()`; no platform types in ViewModel/Repository |
| UI File Org | `Screen.kt` **3-name allowlist** (`Screen`, `ScreenRoot`, optional `EmptyContent`; `@Preview` exempt) — checked **per `*Screen.kt` file** (secondary `kind: screen` screens carry their own allowlist); a private `LoadingContent`/`FailedContent` is a violation (use shared `AppLoadingState`/`AppErrorState`); `{Feature}Content` + sub-components one-per-file under `components/` |
| Utility placement | non-`@Composable` helpers in `{Feature}Utils.kt`, never under `components/` |
| Preview import | flag `org.jetbrains.compose.ui.tooling.preview.Preview`; require `androidx.compose.ui.tooling.preview.Preview` |

### Phase 4 — Integration Points (parallel grep)

| # | File | Pattern |
|---|------|---------|
| 1 | `settings.gradle.kts` | `include.*:feature:{featurename}` |
| 2 | `composeApp/build.gradle.kts` | `implementation.*:feature:{featurename}` |
| 3 | `initKoin.kt` | `{featurename}Module` listed in `modules(...)` |
| 4 | `BaseAppNavHost.kt` | `{featurename}(` |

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
