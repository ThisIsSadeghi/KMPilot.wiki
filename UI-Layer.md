# UI Layer Agent

Implements the UI/presentation layer for KMP features. Invoked by the `create-feature` skill in Phase 4 (Implementation).

**Model:** `sonnet` · **Color:** purple · **Allowed tools:** Read, Write, Edit, Glob, Grep, `./gradlew`

## Generates

- `{Feature}UiModel.kt` — the **single** state container: plain UI fields + one `UiState<DTO>` slot per async op (DTO from `data/model/`; `UiState<Unit>` for void ops). **No `*UiState.kt`** (Rule 11)
- `{Feature}ViewModel.kt` — uses `setState { copy() }`, exposes `val uiModel: StateFlow<{Feature}UiModel>`
- `presentation/ui/{Feature}Screen.kt` — 3-name allowlist only (Screen, ScreenRoot, optional EmptyContent); `ScreenRoot` renders `XScreen(topBar = …, bottomBar = …)` (Rule 13)
- `presentation/ui/components/` — one file per `@Composable`, including `{Feature}Content.kt`, each with a co-located `private @Preview`
- `presentation/ui/{Feature}Utils.kt` — optional, non-`@Composable` helpers
- `presentation/navigation/` — `@Serializable` Route + `NavGraphBuilder.{featurename}(…)` extension
- `composeResources/values/strings.xml` — all display text via `stringResource(Res.string.*)` (Rule 12)
- **Rule-14 features**: the native-view `expect @Composable PlatformX` + `AndroidView`/`UIKitView`/desktop-fallback actuals under `components/` (the platform *provider* is the [[Platform]] agent's job)
- **Design-aware motion**: feature-specific motion rows in `presentation/ui/motion/{Feature}Motion.kt`, gated by `rememberReducedMotion()` — never inline in `Screen.kt`

## Workflow

1. Follow the UI implementation workflow from `_shared/patterns.md`.
2. Load architecture and design-system references on demand.
3. Implement the single `{Feature}UiModel` (plain fields + `UiState<DTO>` slots) — **never** a separate `{Feature}UiState.kt` or a presentation-layer DTO mirror.
4. Implement ViewModel with `setState { copy() }`, exposing `val uiModel`.
5. Implement Screen + ScreenRoot (**both** required); `ScreenRoot` takes `uiModel: {Feature}UiModel` and uses `XScreen`.
6. Handle all 4 UI states per async slot — Loading → `AppLoadingState()`, Failed → `AppErrorState(…)` (shared, from `designsystem.app`), Success → `{Feature}Content`, Empty per-feature if the design calls for it.
7. Create `composeResources/values/strings.xml`; no hardcoded display literals (Rule 12).
8. Implement Navigation with callbacks (no `navController` in screens).
9. Self-check (Rule 11): zero `import …presentation…` under `data/`; no `*UiState.kt` file.
10. Validate: `./gradlew :feature:{featurename}:assembleAndroidMain`.

## ScreenRoot Pattern (Required)

```kotlin
// Screen — ViewModel wrapper (NOT tested)
@Composable
fun FeatureScreen(viewModel: FeatureViewModel, onBackClick: () -> Unit) {
    val uiModel by viewModel.uiModel.collectAsStateWithLifecycle()
    FeatureScreenRoot(
        uiModel = uiModel,
        onBackClick = onBackClick,
        onRetry = viewModel::retry,
    )
}

// ScreenRoot — ViewModel-independent (TESTABLE) — XScreen, never a Scaffold (Rule 13)
@Composable
fun FeatureScreenRoot(
    uiModel: FeatureUiModel,
    onBackClick: () -> Unit,
    onRetry: () -> Unit,
) {
    XScreen(
        topBar = { XTopAppBar(/* title, back */) },
        bottomBar = { /* optional sticky CTA */ },
    ) {
        // route on uiModel.{slot}State:
        // Loading → AppLoadingState() · Failed → AppErrorState(title, message, onRetry)
        // Success → FeatureContent(...)
    }
}
```

## Navigation Pattern

Routes contain only data. The `NavGraphBuilder` extension wires the callbacks:

```kotlin
@Serializable
data object DashboardRoute

fun NavGraphBuilder.dashboard(
    onActionClick: (String) -> Unit,
    onBackToDashboard: () -> Unit,
) {
    composable<DashboardRoute> {
        DashboardScreen(
            viewModel = koinViewModel(),
            onActionClick = onActionClick,
            onBackToDashboard = onBackToDashboard,
        )
    }
}
```

`BaseAppNavHost.kt` then simply calls `dashboard(...)` — never `composable<Route> { … }` directly. This is what makes integration point #4 a one-liner. A `kind: screen` secondary adds its `composable<{Feature}{Role}Route>` inside the **same** extension.

## UI File Organization (Strict Allowlist)

`{Feature}Screen.kt` accepts **only** these top-level `@Composable fun` declarations — nothing else:

| # | Name | Visibility | When |
|---|------|------------|------|
| 1 | `{Feature}Screen` | public | Always |
| 2 | `{Feature}ScreenRoot` | public | Always |
| 3 | `EmptyContent` | private | Only if the design specifies a dedicated empty/uninitialized screen |

**Loading/Failed are NOT per-feature shells** — `ScreenRoot` routes them to the shared `AppLoadingState`/`AppErrorState` (`designsystem.app`); a private `LoadingContent`/`FailedContent` is a violation.

Everything else — including `{Feature}Content` and **every** sub-component — lives one file per composable under `presentation/ui/components/`. `{Feature}Content` is **never** inlined into `Screen.kt`. A component's private helpers stay in its own file.

Non-`@Composable` helpers (formatters, validators, mappers) go in `presentation/ui/{Feature}Utils.kt`, never under `components/`.

## Previews (`@Preview`)

Generate a co-located `private @Preview` for every component under `components/`, wrapped in `XTheme`:

```kotlin
import androidx.compose.ui.tooling.preview.Preview   // CMP 1.11.0+ — NOT org.jetbrains.compose…

@Preview
@Composable
private fun BalanceCardPreview() {
    XTheme { BalanceCard(balance = "1,250.00") }
}
```

Requires in the feature `build.gradle.kts`: `implementation(libs.compose.ui.tooling.preview)` (commonMain) + `androidRuntimeClasspath(libs.compose.ui.tooling)`. Use `@PreviewParameter` for multi-variant previews.

## Design System Source

Uses X-components from `:core:designsystem`. The component-mapping reference (`using-design-system/references/component-mappings.md`) is loaded on demand. **No Material3 components** in feature files. Text picks an M3 type-scale role (`style = MaterialTheme.typography.{role}`) — never raw `fontSize`/`fontWeight`/`fontFamily`.

## Design-Aware Mode

When invoked from a design-aware orchestrator the agent reads the blueprint's Component Tree from `.claude/docs/{featurename}/designs/{featurename}_blueprint.md` and:

1. Applies the **X-Component Constraint Check** for every component the blueprint uses.
2. Uses `MaterialTheme.colorScheme.{role}` exclusively — never raw `Color()` hex.
3. Uses the blueprint's String Inventory keys for `strings.xml` (Rule 12).
4. Implements the blueprint's `## Motion` rows in dedicated motion files, reusing DS `motion/` primitives.
5. Implements secondary screens per `kind` (`surface` → host X-component from ScreenRoot; `screen` → own `{Feature}{Role}Screen.kt` + child route).
6. Walks the blueprint's Post-Implementation Checklist before declaring done.

See [[Design-Pipeline]].

## Output Report

```
## UI Layer Complete: {featurename}

### Files Created
- presentation/{Feature}UiModel.kt
- presentation/{Feature}ViewModel.kt
- presentation/ui/{Feature}Screen.kt
- presentation/ui/{Feature}Utils.kt (if needed)
- presentation/ui/components/{Feature}Content.kt + *.kt (one per component, each with @Preview)
- presentation/navigation/{Feature}Navigation.kt
- composeResources/values/strings.xml

### ScreenRoot Pattern
✅ {Feature}Screen     — ViewModel wrapper (collects viewModel.uiModel)
✅ {Feature}ScreenRoot — ViewModel-independent (takes uiModel; XScreen, Rule 13)

### Rules Followed
✅ _uiModel.setState {} used
✅ All 4 UI states handled per async slot (shared AppLoadingState/AppErrorState)
✅ X-components only; XScreen — no Scaffold (Rule 13)
✅ ImmutableList for collections
✅ Callback parameters
✅ Single {Feature}UiModel.kt — no {Feature}UiState.kt (Rule 11)
✅ UiState<> slots wrap DTOs from data/model/ — no presentation mirrors (Rule 11)
✅ No hardcoded display strings (Rule 12)
✅ Build successful
```

---

Back to [[Feature-Development-Agents]] | [[Agents]]
