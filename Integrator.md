# Integrator Agent

Completes the 4 integration points (plus the optional 5th) and generates the living specification. Invoked by the `create-feature` skill in Phase 4 (Implementation), after the data/platform/UI agents finish.

**Model:** `sonnet` · **Color:** green · **Allowed tools:** Read, Write, Edit, Glob, Grep, `./gradlew`

## The 4 Integration Points (all required)

| # | Point | File | Pattern |
|---|-------|------|---------|
| 1 | Gradle Include | `settings.gradle.kts` | `include(":feature:{featurename}")` |
| 2 | Gradle Dependency | `{APP_MODULE}/build.gradle.kts` | `implementation(project(":feature:{featurename}"))` |
| 3 | DI Init | `{INIT_KOIN_PATH}` | add `{featurename}Module` to `startKoin { modules(...) }` |
| 4 | Navigation | `{NAV_HOST_PATH}` | `{featurename}(onBackClick = {...})` |
| 5 *(optional)* | Bottom-bar tab | `App.kt` + `navigation/TopLevelDestination.kt` | `TopLevelDestination` enum entry + `XNavigationBar` — **only** if the feature is a top-level tab |

## Workflow

1. Create the DI module (`di/{Feature}Modules.kt` exposing `val {featurename}Module`).
2. Integration Point 1 — Gradle Include.
3. Integration Point 2 — Gradle Dependency.
4. Integration Point 3 — DI registration in `startKoin`.
5. Integration Point 4 — Navigation (reads Screen for callback signatures; if the Welcome scaffold is present, performs the first-feature handoff — see below).
6. Integration Point 5 (conditional) — bottom-bar tab, only if the PRD/spec marks this feature a top-level tab.
7. Validate: `./gradlew assembleDebug && ./gradlew ktlintFormat`.
8. Generate `spec.md` from `_shared/spec-template.md`.

## DI Module Pattern (Rule 8)

A feature exposes one top-level `val {featurename}Module` — idiomatic Koin. No base class, no registry, no `initialize()`.

```kotlin
package {PKG_PREFIX}.{featurename}.di

import org.koin.core.module.Module
import org.koin.core.module.dsl.singleOf
import org.koin.core.module.dsl.viewModelOf
import org.koin.dsl.bind
import org.koin.dsl.module
// (datasource + repository + viewmodel imports)

val dashboardModule: Module =
    module {
        // Data layer
        singleOf(::DashboardRemoteDataSourceImpl).bind<DashboardRemoteDataSource>()
        singleOf(::DashboardRepositoryImpl).bind<DashboardRepository>()

        // Presentation layer
        viewModelOf(::DashboardViewModel)
    }
```

**Platform features (Rule 14):** when the `platform` agent produced a `platformModule`, the integrator pulls it into the feature module with `includes()` — the leaf stays `internal`, only `{featurename}Module` is public:

```kotlin
val featureModule = module {
    includes(platformModule)               // expect/actual — platform DataSource binding
    singleOf(::RepositoryImpl).bind<Repository>()
    viewModelOf(::FeatureViewModel)
}
```

## Adopted projects — the Koin bootstrap

Only when `.kmpilot.json` says `"installMode": "adopt"`. In a template-mode project `initKoin.kt` already exists and already lists KMPilot's core modules, so there is nothing to do.

`install.sh --adopt` never edits the host project's Kotlin: a regex cannot safely parse the shapes a real `startKoin` takes (`modules(a, b)`, `modules(listOf(...))`, multi-line, split across helpers, several call sites, or Compose's `KoinApplication { }` instead), and a wrong guess breaks a build in a repo the installer was trusted with. The integrator reads the file as a model, and is already editing that block for Point 3 — so the bootstrap is wired there, at the first moment it is actually needed.

Read `koinBootstrap` from `.kmpilot.json`:

| Value | What it means | What to do |
|---|---|---|
| `host` | the project starts Koin itself | ensure `kmpilotModules` is in the same `modules(...)` call you are adding `{featurename}Module` to — idempotent, skip if present |
| `supplied` | adopt wrote an `InitKmpilotKoin.kt` that **nothing calls** | add `{featurename}Module` to it, wire the call at the Android `Application` and the iOS entry point, then flip the field to `host` |

This is the one place you edit code the project owns rather than code KMPilot wrote. Report it explicitly in the completion summary — never leave it as a silent edit.

---

## Integration Point 3 — DI Init

`initKoin.kt` lists every module in `startKoin { modules(...) }`. The agent appends the new feature module:

```kotlin
fun initKoin(appDeclaration: KoinAppDeclaration = {}): KoinApplication =
    startKoin {
        appDeclaration()
        modules(
            appModule,
            commonModule,
            dataModule,
            dashboardModule,   // ← added by the integrator
        )
    }
```

## Integration Point 4 — Navigation

The feature's nav extension is **invoked** by `BaseAppNavHost.kt`. The host never writes a `composable<Route> { ... }` block for the feature.

```kotlin
// composeApp/.../BaseAppNavHost.kt
@Composable
fun BaseAppNavHost(modifier: Modifier) {
    val navController = rememberNavController()
    XNavHost(
        modifier = modifier,
        navController = navController,
        startDestination = DashboardRoute,
    ) {
        dashboard(
            onActionClick = { actionId ->
                if (actionId == "send") navController.navigate(SendRoute)
                if (actionId == "receive") navController.navigate(ReceiveRoute)
            },
            onBackToDashboard = {
                navController.popBackStack(DashboardRoute, inclusive = false)
            },
        )
        send(onBackClick = { navController.popBackStack() })
        receive(onBackClick = { navController.popBackStack() })
    }
}
```

## First-Feature Welcome Handoff

Fresh KMPilot projects (cloned via `install.sh`) ship with a `WelcomeScreen.kt` placeholder next to the nav host, and the nav host starts at `WelcomeRoute`. The **first feature must replace it** — the build still compiles with a leftover Welcome, so skipping it silently leaves the app launching to the placeholder. The agent checks both markers:

1. `composeApp/src/commonMain/kotlin/**/WelcomeScreen.kt` exists
2. `{NAV_HOST_PATH}` contains `startDestination = WelcomeRoute`

When both hold, it replaces `startDestination = WelcomeRoute` with `startDestination = {Feature}Route` and deletes `WelcomeScreen.kt`.

## Integration Point 5 — Bottom-Bar Tab (optional)

Only for top-level (bottom-bar) destinations, marked in the PRD/spec Navigation section. Registers a `TopLevelDestination` enum entry and an `XNavigationBar` in `App.kt`, and switches the shell's Scaffold to capture `innerPadding` so scroll content doesn't bleed under the bar. Most features skip this. See [[Project-Requirements]] → "4 Integration Points (+ optional 5th)".

## Spec Generation

**Critical**: copy `WHY` content from the PRD before Phase 5 deletes it:

- Goals
- Non-Goals
- Background & Rationale
- Design Decisions

Template lives at `.claude/skills/_shared/spec-template.md`.

## Output Report

```
## Integration Complete: {featurename}

### Files Created/Modified
- di/{Feature}Modules.kt (created — val {featurename}Module)
- settings.gradle.kts (modified)
- composeApp/build.gradle.kts (modified)
- {INIT_KOIN_PATH} (modified)
- {NAV_HOST_PATH} (modified)

### Integration Points
✅ 1. Gradle Include
✅ 2. Gradle Dependency
✅ 3. DI Registration ({featurename}Module in modules(...))
✅ 4. Navigation Wiring
{✅ 5. Bottom-bar tab — only if top-level}
{✅ Welcome handoff — only for the first feature}

### Validation
✅ ./gradlew assembleDebug
✅ ./gradlew ktlintFormat

### Spec Generated
✅ .claude/docs/{featurename}/spec.md

Next: navController.navigate({Feature}Route)
```

---

Back to [[Feature-Development-Agents]] | [[Agents]]
