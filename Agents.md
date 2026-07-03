# Agents

Specialized sub-agents spawned by skills or commands to handle focused tasks. Each agent has its own context, allowed-tools list, and prompt — they don't pollute the orchestrator's context.

**New to agents?** See [[Getting-Started]] for an introduction.

## Quick Reference

| Agent | Purpose | Invoked By |
|-------|---------|------------|
| `data-layer` | Data layer (models, Ktor Resources, DataSource, Repository) | `create-feature` |
| `platform` | Platform-capability layer (device APIs behind a `commonMain` DataSource + per-platform actuals + `platformModule`, Rule 14) | `create-feature` |
| `ui-layer` | UI layer (single UiModel, ViewModel, Screen + ScreenRoot, navigation, native-view interop) | `create-feature` |
| `integrator` | DI module + 4(+1) integration points + spec.md generation | `create-feature` |
| `test-fixtures` | Domain + UI fixtures (`{Feature}Fixtures` and `{Feature}UiFixtures`) | `/test-feature` |
| `test-datasource` | MockEngine DataSource tests | `/test-feature` |
| `test-repository` | Mokkery Repository tests | `/test-feature` |
| `test-viewmodel` | Turbine ViewModel tests | `/test-feature` |
| `test-ui` | Compose UI tests (targets `ScreenRoot`) | `/test-feature` |
| `test-integration` | E2E MockEngine → ViewModel tests | `/test-feature` |
| `code-reviewer` | Architecture compliance + spec compliance review | `/review-feature` |

All agents share base instructions in `.claude/agents/_base/common.md` (build validation, error-handling patterns, context-variable contract).

## Feature Development Agents

Four agents implement Clean Architecture layers during Phase 4 (Implementation) of `create-feature`. The agent set is selected by the feature's **Platform Profile** tag — a plain `network` feature runs three (no `platform`); see [[Feature-Development-Agents]].

### `data-layer`

Builds the (remote) data layer.

**Generates:**
- `@Serializable` models in `data/model/`
- Ktor Resources in `data/remote/`
- `{Entity}RemoteDataSource` interface + `…Impl` in `data/datasource/`
- `{Entity}Repository` interface + `…Impl` in `data/repository/`
- `Either<T>` for all fallible operations
- `feature/{featurename}/build.gradle.kts` (from the gradle template)

See: [[Data-Layer]]

### `platform`

Builds the platform-capability layer (Rule 14) — provider-only, no composables.

**Generates:**
- `commonMain` `{Capability}DataSource` interface returning `Either<DTO>`
- One `actual` per target: androidMain + iosMain + **desktopMain** (graceful fallback)
- `internal expect/actual val platformModule` for DI
- Flags a `/bridge-swift` follow-up when the iOS actual needs Swift

See: [[Platform]]

### `ui-layer`

Builds the presentation layer.

**Generates:**
- `{Feature}UiModel.kt` — the single state container (plain fields + `UiState<DTO>` slots; no `*UiState.kt`, Rule 11)
- `{Feature}ViewModel.kt` using `setState { copy() }`, exposing `val uiModel: StateFlow<…>`
- `presentation/ui/{Feature}Screen.kt` — 3-name allowlist only (Screen, ScreenRoot, optional EmptyContent); `ScreenRoot` uses `XScreen` (Rule 13)
- `presentation/ui/components/` — one file per `@Composable`, including `{Feature}Content.kt`, each with a co-located `@Preview`
- `presentation/ui/{Feature}Utils.kt` — optional non-`@Composable` helpers
- `presentation/navigation/` — `@Serializable` Route + `NavGraphBuilder.{featurename}(…)` extension
- `composeResources/values/strings.xml` — all display text via string resources (Rule 12)
- Native-view `expect @Composable` + actuals for Rule-14 features

See: [[UI-Layer]]

### `integrator`

Wires the feature into the app and writes the living specification.

**Completes the Integration Points:**
1. `settings.gradle.kts` → `include(":feature:{featurename}")`
2. `composeApp/build.gradle.kts` → `implementation(project(":feature:{featurename}"))`
3. `initKoin.kt` → add `{featurename}Module` to `startKoin { modules(...) }`
4. `BaseAppNavHost.kt` → call `{featurename}(onBackClick = { … })` (+ first-feature Welcome handoff)
5. *(optional)* bottom-bar tab (`TopLevelDestination` + `XNavigationBar`) — only for top-level tabs

**Also:**
- Creates `di/{Feature}Modules.kt` exposing the top-level `val {featurename}Module` (idiomatic Koin — no base class, no registry); pulls in `platformModule` via `includes()` for Rule-14 features
- Generates `.claude/docs/{featurename}/spec.md` from the spec template, preserving WHY content from the PRD

See: [[Integrator]]

## Testing Agents

Spawned by [[Test-Feature]] (`/test-feature {featurename}`). The command pre-computes a YAML context once and hands a focused slice to each agent — workers do **not** re-read source files.

See: [[Testing-Agents]] | [[Test-Feature]]

## Code Quality Agents

### `code-reviewer`

Reviews a feature against the 14 critical rules, 4(+1) integration points, the UI file-organization allowlist, and the feature's spec (if one exists). Produces `.claude/docs/{featurename}/review.md` and `fixes.md`.

See: [[Code-Reviewer]] | [[Review-Feature]]

---

Back to [[Home]]
