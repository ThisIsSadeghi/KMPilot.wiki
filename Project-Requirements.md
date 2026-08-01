# Project Requirements

The architectural rules every feature in KMPilot must follow. This is the **enforceable** layer — the `code-reviewer` agent (and the `reinject-on-compact.sh` hook) check these.

**New to KMPilot?** Start with [[Getting-Started]].

## Directory Structure

```
KMPilot/
├── composeApp/
│   └── src/commonMain/kotlin/{pkg}/kmpilot/
│       ├── App.kt               # the ONE Scaffold (app shell, Rule 13) + ProvideAppLocale glue
│       ├── initKoin.kt          # startKoin { modules(appModule, commonModule, dataModule, {feature}Module, …) }
│       └── BaseAppNavHost.kt    # the NavHost + calls to NavGraphBuilder extensions
├── core/
│   ├── common/                  # Primitives only: Either, UiState, UiText, setState, ErrorModel (+ common.app tier)
│   ├── data/                    # ApiClient/network infra + persisted app-state (theme/locale/token) (+ data.app tier)
│   └── designsystem/            # X-components (XTheme, XScreen, XButton, …) + LocalAppLocale (+ designsystem.app tier)
└── feature/
    └── {featurename}/           # lowercase, no hyphens/underscores
        ├── build.gradle.kts
        └── src/commonMain/
            ├── kotlin/{pkg}/{featurename}/
            │   ├── data/
            │   │   ├── model/
            │   │   ├── remote/
            │   │   ├── datasource/
            │   │   └── repository/
            │   ├── presentation/
            │   │   ├── {Feature}ViewModel.kt    # flat — no viewmodel/ subdir
            │   │   ├── {Feature}UiModel.kt
            │   │   ├── ui/
            │   │   │   ├── {Feature}Screen.kt   # 3-name allowlist only (see UI File Organization)
            │   │   │   ├── {Feature}Utils.kt    # optional — non-@Composable helpers
            │   │   │   ├── components/          # one file per @Composable (incl. {Feature}Content.kt)
            │   │   │   └── motion/              # optional — feature-specific motion wiring
            │   │   └── navigation/
            │   └── di/
            │       └── {Feature}Modules.kt      # top-level val {featurename}Module
            └── composeResources/
                ├── values/strings.xml           # Rule 12 — feature strings (default)
                ├── values-{lang}/strings.xml    # translations (same keys)
                └── drawable/                    # feature-local icons/images
```

## 14 Critical Rules

**The mechanized half of these rules is enforced by a failing build, not a prompt.**
`./gradlew archTest` (a thin wrapper over `.claude/skills/_shared/kmpilot_check.py`) runs 19
deterministic checks — Rules 3, 5, 7, 8, 9, 11, 12, 13, plus the `Screen.kt` allowlist,
`components/` placement, the `.app`-tier boundary, the preview import, and the 4 integration
points. It writes `.claude/docs/_project/check-report.json` and exits non-zero on any error.
[[Review-Feature]] consumes that report instead of re-deriving it, so a review and a CI run
cannot disagree.

Rules 1, 2, 4, 10 and 14 stay judgment calls — no grep can settle whether an operation is
genuinely fallible or whether a `when` branch actually renders anything.

```bash
./gradlew archTest                                                  # every feature
python3 .claude/skills/_shared/kmpilot_check.py {featurename}        # one feature
python3 .claude/skills/_shared/kmpilot_check.py --all --baseline     # pre-adoption tier
```

Two strictness tiers, one rule set: a KMPilot project is held to every rule as an `error`;
`--baseline` reports errors as warnings and always exits 0, for measuring how far a codebase
that has **not** adopted KMPilot yet sits from the rules. `--root <path>` scans another repo
without installing anything into it.

### 1. Interface + Impl

```kotlin
// ✅
interface ProductRemoteDataSource {
    suspend fun getProducts(): Either<List<Product>>
}
class ProductRemoteDataSourceImpl(...) : ProductRemoteDataSource { ... }

// ❌
class ProductRemoteDataSource(...) { ... }
```

### 2. `Either<T>` for fallible operations — never throw

```kotlin
// ✅
suspend fun login(req: LoginRequest): Either<LoginResponse>

// ❌
suspend fun login(req: LoginRequest): LoginResponse
suspend fun login(req: LoginRequest): Result<LoginResponse>
```

### 3. `setState { copy() }`

```kotlin
// ✅
_uiModel.setState { copy(isLoading = true) }

// ❌
_uiModel.value = _uiModel.value.copy(isLoading = true)
```

### 4. 4 UI States — Uninitialized / Loading / Success / Failed

The four states come from the **generic** `UiState<T>` in `:core:common` — there is no per-feature `*UiState.kt` (see Rule 11). Each async operation gets one `UiState<DTO>` slot on the `*UiModel`, and the ViewModel must handle all four cases:

```kotlin
// In core/common — provided, not regenerated per feature:
sealed interface UiState<out T> {
    data object Uninitialized : UiState<Nothing>
    data object Loading       : UiState<Nothing>
    data class  Success<T>(val data: T) : UiState<T>
    data class  Failed(val error: ErrorModel) : UiState<Nothing>
}

// In the feature — DTO-typed slot on the single UiModel:
val loginState: UiState<LoginResponse> = UiState.Uninitialized
```

Loading and Failed **UI** is shared: `{Feature}ScreenRoot` routes `UiState.Loading` → `AppLoadingState()` and `UiState.Failed` → `AppErrorState(title, message, onRetry, …)` from `{pkg}.designsystem.app` — never a private `LoadingContent`/`FailedContent`. Empty/Uninitialized stays per-feature.

### 5. X-components only in features (no Material3)

```kotlin
// ✅ — XScreen, never a Scaffold (Rule 13)
XScreen(topBar = { XTopAppBar(/* title, back */) }) {
    XTextField(value = "", onValueChange = {})
    XButton(onClick = {}, text = "Login")
}

// ❌
Scaffold(topBar = { TopAppBar(title = { Text("Login") }) }) {
    TextField(...); Button(...) { Text(...) }
}
```

`MaterialTheme.colorScheme` and `MaterialTheme.typography` are allowed (XTheme wraps MaterialTheme). Only **component** imports are forbidden. Animation imports (`androidx.compose.animation.*`, `animation.core.*`, `foundation.interaction.*`) are **not** Material3 and are allowed for motion.

### 6. `ImmutableList` for collections

```kotlin
// ✅
data class ProductListUiModel(val products: ImmutableList<Product> = persistentListOf())
setState { copy(products = products.toImmutableList()) }
```

### 7. Lowercase package names

```kotlin
// ✅
package thisissadeghi.productdetail

// ❌  thisissadeghi.product-detail
// ❌  thisissadeghi.productDetail
// ❌  thisissadeghi.product_detail
```

### 8. DI Pattern — top-level `val {featurename}Module`

Idiomatic Koin: no base class, no registry, no `initialize()`.

```kotlin
// feature/{featurename}/di/{Feature}Modules.kt
val dashboardModule: Module =
    module {
        singleOf(::DashboardRemoteDataSourceImpl).bind<DashboardRemoteDataSource>()
        singleOf(::DashboardRepositoryImpl).bind<DashboardRepository>()
        viewModelOf(::DashboardViewModel)
    }
```

Registration in `initKoin.kt` — the single DI integration point:

```kotlin
startKoin {
    appDeclaration()
    modules(
        appModule,
        commonModule,
        dataModule,
        dashboardModule,   // ← add the new feature module here
    )
}
```

A module that aggregates sub-modules (or a `platformModule`, Rule 14) composes them with `includes()`:

```kotlin
val featureModule = module {
    includes(platformModule)               // internal leaf (Rule 14)
    singleOf(::RepositoryImpl).bind<Repository>()
    viewModelOf(::FeatureViewModel)
}
```

**Visibility convention:** only the aggregate (`{featurename}Module`, `commonModule`, `dataModule`) is public. Leaf modules pulled in via `includes()` (a `platformModule`, `:core` leaves) are `internal`.

### 9. No UseCases

ViewModels invoke repositories directly. No `UseCase` / `Interactor` layer.

### 10. Callback parameters in Screens (not `navController`)

```kotlin
// ✅
@Composable
fun DashboardScreen(
    viewModel: DashboardViewModel = koinViewModel(),
    onActionClick: (String) -> Unit,
    onBackToDashboard: () -> Unit,
) { ... }

// ❌
@Composable
fun DashboardScreen(navController: NavController) { ... }
```

### 11. Single UiModel + DTO-wrapped UiState

`*UiModel` is the **only** presentation state container — there is no `*UiState.kt` file. It holds plain UI fields plus one `UiState<DTO>` slot per async operation, where the DTO is the data-layer model (use `UiState<Unit>` for void ops). The repository returns `Either<DTO>` directly; the data layer never imports from `presentation`. UI-derived display values are sibling fields on `*UiModel`, never mirror DTO types.

```kotlin
// ✅ one container, DTOs inside UiState
data class DashboardUiModel(
    val searchQuery: String = "",                                     // plain UI field
    val dataState: UiState<DashboardResponse> = UiState.Uninitialized, // UiState<DTO> from data/model/
    val submitState: UiState<Unit> = UiState.Uninitialized,           // UiState<Unit> for void ops
)

// ❌ separate *UiState.kt file, or presentation-layer mirror of a DTO
```

### 12. No hardcoded user-facing strings

Every display string (text, labels, content descriptions, placeholders) comes from a string resource: `stringResource(Res.string.*)` for feature-local strings, `DesignSystemResources` for shared ones (Yes/No/Retry/Cancel). Feature strings live in `composeResources/values/strings.xml`; translations in `values-{lang}/strings.xml` (same keys).

Strings that originate in a ViewModel (validation messages) are carried as `UiText` on the `*UiModel` and resolved in the composable with `.asString()` — never English literals.

**Not strings** (leave as literals): control sentinels parsed in logic, single-glyph symbols (`$`, `₿`, `✓`, `%`), and repository-supplied data (merchant names, dates, tickers).

Key naming: `{area}_{purpose}` snake_case — `send_title`, `cd_back`, `balance_amount_template`, `section_portfolio`, `status_overdue`.

### 13. Single app-shell Scaffold — feature screens use `XScreen`

There is exactly **one** `Scaffold` in the whole app, in `App.kt` (with `contentWindowInsets = WindowInsets(0,0,0,0)`; the shell pads the NavHost with the top + horizontal safe area plus `imePadding()`). Feature screens **never** nest a `Scaffold`/`XScaffold` — they use:

```kotlin
XScreen(
    topBar = { XTopAppBar(/* title, back */) },
    bottomBar = { /* optional sticky CTA */ },
) { /* content */ }
```

`XScreen` and `XTopAppBar` add **no** insets of their own. The bottom (nav-bar) inset is owned by whatever sits at the bottom of each screen: a bottom action bar pads its content with `windowInsetsPadding(WindowInsets.navigationBars.exclude(WindowInsets.ime))`; a full-bleed scroll screen uses `navigationBarsPadding()` on the list. Nesting a second Scaffold reintroduces double safe-area/nav-bar padding. `XScaffold` still exists but is **app-shell only**.

### 14. Platform capability = a DataSource; native view = expect/actual composable

A device/native API (GPS, camera, BLE, biometrics, sensors) hides behind a `commonMain` interface returning `Either<T>`, implemented per-platform; ViewModel/Repository/`*UiModel` never see platform types (Rule 11 still holds):

```kotlin
interface LocationDataSource { suspend fun current(): Either<LatLng> }   // commonMain
```

A native view (map, camera preview, WebView) embeds via an `expect @Composable` whose actuals use `AndroidView` (androidMain) / `UIKitView` (iosMain) / a graceful fallback (desktopMain). Every `expect` needs an `actual` for **all** targets — android, ios **and desktop** — or the build breaks.

DI: platform `actual` classes are bound in a per-target `internal actual val platformModule`, pulled into `{featurename}Module` via `includes(platformModule)`.

Sourcing precedence: multiplatform lib > `expect/actual` in the feature > iOS-Swift bridge ([[Bridge-Swift]], the iOS leg only). See [[Platform]] for the agent that builds this layer.

## 4 Integration Points (+ optional 5th)

Every new feature wires through exactly these 4:

```kotlin
// 1. settings.gradle.kts
include(":feature:dashboard")

// 2. composeApp/build.gradle.kts
dependencies {
    implementation(project(":feature:dashboard"))
}

// 3. initKoin.kt — add the module to startKoin
modules(
    appModule, commonModule, dataModule,
    dashboardModule,           // ← the new feature
)

// 4. BaseAppNavHost.kt
XNavHost(navController = navController, startDestination = DashboardRoute) {
    dashboard(
        onActionClick = { id -> /* ... */ },
        onBackToDashboard = { navController.popBackStack(DashboardRoute, false) },
    )
}
```

**Optional 5th point — Bottom-Bar Tab.** Only for features that are top-level (bottom-bar) destinations: a `TopLevelDestination` enum entry in the app module + an `XNavigationBar` in `App.kt`. Most features skip it. Adding the nav bar changes the shell's bottom-inset wiring (the Scaffold content lambda captures `innerPadding` and pads the NavHost bottom). See `patterns.md` → "Single App-Shell Scaffold" for both wiring cases.

## Navigation Pattern (Type-Safe + Callbacks)

Routes contain only data; callbacks live in the `NavGraphBuilder.{featurename}()` extension:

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

`BaseAppNavHost.kt` just calls `dashboard(...)` — never `composable<Route> { ... }` directly.

## Module Dependencies & Roles

| A feature depends on | When |
|----------------------|------|
| `:core:common` | Always (Either, UiState, UiText, setState, ErrorModel) |
| `:core:designsystem` | Always (X-components) |
| `:core:data` | Only if using `ApiClient` |

**Features NEVER depend on other features.**

| Module | Role |
|--------|------|
| `:core:common` | Primitives only — no state holders or platform stores |
| `:core:designsystem` | UI primitives + app-global UI runtime context (`XTheme`, `LocalAppLocale`) |
| `:core:data` | All persisted state — per-concern `Repository` + `LocalDataSource` (theme/locale/token generic; project state in `data.app`) |
| `composeApp` | App-shell glue (theme mapping, `ProvideAppLocale`) |

### Core module tiers (generic vs `.app`)

Every core module splits into a **generic tier** (publish-clean, ships to every downstream project) and a project **`.app` tier** (stripped/neutralized by `install.sh`): `designsystem.app` (App* state screens + project composites/brand drawables), `data.app` (project persisted state + shared cross-feature remote), `common.app` (project value types). **Boundary rule:** generic code never imports its module's `.app` tier. A remote endpoint used by ≥2 features lives once in `data.app` (shared datasource), never duplicated per feature.

## Ktor Resources (Type-Safe API Routes)

```kotlin
// ✅
@Resource("/products")
class ProductResource {
    @Resource("{id}") data class Id(val parent: ProductResource, val id: String)
}
val list   = client.get(ProductResource())
val single = client.get(ProductResource.Id(ProductResource(), "123"))

// ❌
client.get("/products")
client.get("/products/123")
```

## ScreenRoot Pattern

```kotlin
// Screen — ViewModel wrapper (NOT tested)
@Composable
fun FeatureScreen(viewModel: FeatureViewModel, onBackClick: () -> Unit) {
    val uiModel by viewModel.uiModel.collectAsStateWithLifecycle()
    FeatureScreenRoot(uiModel, onBackClick, viewModel::retry)
}

// ScreenRoot — ViewModel-independent (TESTABLE) — uses XScreen, never a Scaffold (Rule 13)
@Composable
fun FeatureScreenRoot(uiModel: FeatureUiModel, onBackClick: () -> Unit, onRetry: () -> Unit) {
    XScreen(topBar = { XTopAppBar(/* … */) }) {
        // route on uiModel.{slot}State: Loading → AppLoadingState(), Failed → AppErrorState(…)
    }
}
```

UI tests target `ScreenRoot`. See [[Test-UI]].

## UI File Organization (Strict Allowlist)

`{Feature}Screen.kt` has a **fixed allowlist** of top-level `@Composable fun` declarations — nothing else is permitted at file scope (a lint-checked structural rule, not a judgment call):

| # | Name | Visibility | Required? |
|---|------|------------|-----------|
| 1 | `{Feature}Screen` | public | Always — ViewModel wrapper |
| 2 | `{Feature}ScreenRoot` | public | Always — owns state routing; renders `XScreen(topBar = …, bottomBar = …)` |
| 3 | `EmptyContent` | private | Optional — only if the design specifies a dedicated empty/uninitialized screen |

**Loading and Failed are NOT per-feature shells.** `ScreenRoot` routes them to the shared `AppLoadingState`/`AppErrorState` from `designsystem.app` (feature copy passed as params). A private `LoadingContent`/`FailedContent` is itself a violation.

Everything else lives **one file per composable** under `presentation/ui/components/` — including `{Feature}Content.kt` (the success-state / form composable), which is **never** inlined into `Screen.kt`.

- **Non-`@Composable` helpers** (formatters, validators, mappers) go in `presentation/ui/{Feature}Utils.kt`, never under `components/`.
- **`@Preview` composables** live in the same file as the composable they preview (marked `private`, wrapped in `XTheme`) and are exempt from the allowlist. Use `androidx.compose.ui.tooling.preview.Preview` (CMP 1.11.0+, `commonMain`) — the older `org.jetbrains.compose.ui.tooling.preview.Preview` is deprecated.
- **Native-view interop (Rule 14)**: the `expect @Composable PlatformX` and its android/ios/desktop actuals each live one-concept-per-file under `components/` in their source sets.
- **Fragment-composable rule**: a component emitting ≥2 top-level siblings must own its enclosing `Column`/`Row` — never rely on the caller's layout (a `Box` caller z-stacks all children).

## Secondary Screens within a Feature

A feature may own secondary screens besides its primary, designed together in one `/design-ui` invocation and tagged with a `kind`:

- **`kind: surface`** — an overlay (bottom sheet, dialog, drawer, panel). Rendered from `ScreenRoot` via the host X-component (`XModalBottomSheet`, `XDialog`, …); visibility is a plain field on `*UiModel`; **not** a navigation destination.
- **`kind: screen`** — a full sibling/child screen (e.g. profile → edit-profile). Its own `{Feature}{Role}Screen.kt` (own 3-name allowlist), own `{Feature}{Role}Route`, registered inside the **same** `NavGraphBuilder.{featurename}()` extension. A child route of this feature — not a separate feature, not integration point 5.

## Strings, Typography & Motion (quick pointers)

- **Strings (Rule 12)**: per-module `composeResources/values/strings.xml`; `UiText` for ViewModel-origin strings; locale mechanism spans `:core:designsystem` (`LocalAppLocale`), `:core:data` (`LanguageRepository`), `composeApp` (`ProvideAppLocale`).
- **Typography**: app-global type scale — one `FontFamily` + one M3 `Typography` in `XTheme.kt`. Feature text picks a role (`style = MaterialTheme.typography.titleLarge`), never raw `fontSize`/`fontWeight`/`fontFamily`. A design with a new typeface triggers a one-time global font swap driven by the design pipeline.
- **Motion**: captured from the Stitch design, never invented. Press/hover feedback dropped; the 4 non-interaction families (Ambient, Loading loop, Entrance, Value-driven) implemented in dedicated `motion/` files with `XMotion` tokens and a `rememberReducedMotion()` gate. See `.claude/skills/_shared/motion.md`.

## Where to Find the Source of Truth

The single canonical file is `.claude/skills/_shared/patterns.md`. Every skill and agent imports it. This wiki page mirrors that file in a friendlier format — when in doubt, the patterns.md file wins.

---

Back to [[Home]]
