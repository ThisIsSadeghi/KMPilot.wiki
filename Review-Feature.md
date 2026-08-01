# Review Feature

Reviews a feature module against Clean Architecture, the 14 critical rules, the 4 integration points, the UI file-organization allowlist, and spec compliance (if a spec exists).

**Usage:**
```bash
/review-feature login
/review-feature dashboard
/review-feature productcatalog
```

Rules split in two: the greppable half is **mechanized** in
`.claude/skills/_shared/kmpilot_check.py` and settled by a script, and this command consumes
its report rather than re-deriving it. The same checks run in CI as `./gradlew archTest`,
which fails the build on any error — so a review and a CI run cannot disagree.

## What Gets Checked

### Mechanized — 19 deterministic checks from `check-report.json`

| ID | Rule |
|---|---|
| `R3` `R5` `R7` `R8` `R9` | setState · Material3 components · lowercase packages · DI aggregate + `.bind<>` · no UseCases |
| `R11a` `R11b` `R11c` | no `*UiState.kt` · exactly one `presentation/*UiModel.kt` · no `presentation` import under `data/` |
| `R12` | hardcoded strings in `presentation/ui`, and `strings.xml` exists. Allowlisted: `@Preview` fixtures, control sentinels, single-glyph symbols, interpolated repository data, Compose animation `label =` tags |
| `R13` | no `Scaffold`/`XScaffold` and no shell-owned insets in feature UI; plain `navigationBarsPadding()` on a sticky bottom bar warns |
| `S1` `S2` `S3` `S4` | `Screen.kt` allowlist (per file, `@Preview` exempt) · no non-composable under `components/` · `.app`-tier boundary · preview import |
| `I1`–`I4` | the 4 integration points |

`severity: error` → Critical (P1) · `severity: warning` → Warning (P2).

### Judgment — reviewed by the agent

Rules **1, 2, 4, 6, 10, 14** plus the semantic halves of 11 and 12. These need reading the
code and the spec: whether an operation is genuinely fallible, whether a `when` branch
actually renders anything, whether `UiState<T>`'s `T` is a real DTO.

### Architecture rules (14) — the full set for reference

| # | Rule | Check |
|---|------|-------|
| 1 | Interface + Impl | DataSource and Repository have both interface and Impl |
| 2 | Either<T> | All fallible operations return `Either<T>` |
| 3 | setState | ViewModel uses `_uiModel.setState { copy() }`, never direct assignment |
| 4 | 4 UI States | Screen handles Uninitialized / Loading / Success / Failed (generic `UiState<DTO>`) |
| 5 | X-Components | Uses X-components from `:core:designsystem`, not Material3 |
| 6 | ImmutableList | Collections use `.toImmutableList()` |
| 7 | Lowercase packages | Package names lowercase, no hyphens / camelCase / underscores |
| 8 | DI Pattern | top-level `val {featurename}Module` with `singleOf(::Impl).bind<Interface>()` (no BaseFeature/registry) |
| 9 | No UseCases | ViewModels invoke repositories directly |
| 10 | Callback params | Screens take callbacks, not `navController` |
| 11 | Single UiModel + DTO-wrapped UiState | No `*UiState.kt`; `UiState<T>` wraps DTOs from `data/model/`; `data/` has no `presentation` imports |
| 12 | No hardcoded strings | Display text via `stringResource(Res.string.*)` / `DesignSystemResources`; `*UiModel` carries `UiText`, never English literals |
| 13 | Single app-shell Scaffold | Feature screens use `XScreen`, never a `Scaffold`/`XScaffold`; no `contentWindowInsets`/`safeDrawing`/`statusBarsPadding`/`imePadding` in feature UI; the only inset a feature touches is the bottom nav-bar inset on its own bottom bar / scroll list |
| 14 | Platform capability / native view | Only when Platform Profile is `platform-capability`/`native-view`/`mixed`: capability behind a `commonMain` DataSource → `Either<DTO>` with actuals for **all** targets incl. desktop; native view via `expect @Composable` under `components/`; `platformModule` pulled in via `includes(platformModule)`; no platform types in ViewModel/Repository |

### UI file organization

- `{Feature}Screen.kt` allowlist: `Screen`, `ScreenRoot`, optional `EmptyContent` — nothing else (any other top-level `@Composable fun` is a Warning, `@Preview` exempt; checked per `*Screen.kt` file, so `kind: screen` secondaries carry their own allowlist)
- A private `LoadingContent`/`FailedContent` is itself a violation — Loading/Failed route to the shared `AppLoadingState`/`AppErrorState` from `designsystem.app`
- `{Feature}Content` and all sub-components live one-per-file under `presentation/ui/components/`
- Non-composable helpers go in `presentation/ui/{Feature}Utils.kt`, never under `components/`
- Preview import must be `androidx.compose.ui.tooling.preview.Preview` (CMP 1.11.0+)

### Integration points (4)

| Point | File | Pattern |
|-------|------|---------|
| 1 | `settings.gradle.kts` | `include(":feature:{featurename}")` |
| 2 | `composeApp/build.gradle.kts` | `implementation(project(":feature:{featurename}"))` |
| 3 | `initKoin.kt` | `{featurename}Module` listed in `modules(...)` |
| 4 | `BaseAppNavHost.kt` | `{featurename}(onBackClick = …)` |

### Spec compliance (if `spec.md` exists)

| Section | Validation |
|---------|------------|
| Data Models | Spec vs `model/*.kt` |
| Interfaces | Spec method signatures vs actual |
| State Management | Spec `UiModel` (fields + `UiState<DTO>` slots) vs actual |
| Navigation | Spec callbacks vs actual |

## How It Works

1. Validates `feature/{name}/` exists.
2. Runs `python3 .claude/skills/_shared/kmpilot_check.py {featurename}` and reads
   `.claude/docs/_project/check-report.json` — the mechanized rules and all 4 integration
   points are settled here, deterministically.
3. Spawns the [[Code-Reviewer]] agent for the judgment rules.
4. Agent globs feature files and reads `spec.md` if present.
5. Compares against the spec.
6. Writes `review.md` and `fixes.md` — the review cites the report's `generatedAt` and does
   not restate its findings by hand.

## Output Files

| File | Content |
|------|---------|
| `.claude/docs/{featurename}/review.md` | Pass/Warning/Fail summary, spec-compliance table, per-rule findings, ranked recommendations |
| `.claude/docs/{featurename}/fixes.md` | Concrete `file:line` fixes — current vs fixed code blocks, paste-ready |

## Outcome Statuses

| Status | Meaning |
|--------|---------|
| **PASS** | All rules and integrations valid |
| **PASS WITH WARNINGS** | Minor issues, non-blocking |
| **FAIL** | Critical violations found |

## After Review

```bash
cat .claude/docs/{featurename}/review.md
cat .claude/docs/{featurename}/fixes.md

# Re-review after applying fixes
/review-feature {featurename}

# Detect spec drift
/audit-spec {featurename} --compare
```

The command ends with a **"Next step"** footer: on PASS, `/clear` then `/test-feature {featurename}`; on findings, `/clear` then `/modify-feature {featurename} apply fixes from @.claude/docs/{featurename}/fixes.md`.

---

Back to [[Commands]]
