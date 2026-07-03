# Feature Development Agents

Four specialized sub-agents that implement Clean Architecture layers for a single feature. They run during Phase 4 (Implementation) of `create-feature`; the agent set is selected by the feature's **Platform Profile** tag (classified in Phase 2).

## Overview

| Agent | Layer | Color |
|-------|-------|-------|
| [[Data-Layer]] | Models, Resources, DataSource, Repository | blue |
| [[Platform]] | Platform capability: `commonMain` DataSource + per-platform actuals + `platformModule` (Rule 14) | orange |
| [[UI-Layer]] | UiModel (single container), ViewModel, Screen + ScreenRoot, Navigation (+ native-view `expect @Composable`) | purple |
| [[Integrator]] | DI module + 4(+1) integration points + spec.md | green |

All agents import `agents/_base/common.md` for shared base instructions (build validation, error patterns, context-variable contract).

## Agent Set by Platform Profile

| Platform Profile | Agents that run |
|------------------|-----------------|
| `network` (default) | data-layer + ui-layer + integrator |
| `platform-capability` | platform + ui-layer + integrator |
| `native-view` | platform¹ + ui-layer + integrator |
| `mixed` | data-layer + platform + ui-layer + integrator |

¹ A pure display view with no device data may need no provider — then `platform` is skipped and `ui-layer` writes only the `expect/actual` composable.

**Module-scaffold owner:** `feature/{featurename}/build.gradle.kts` is normally created by `data-layer`. When `data-layer` is skipped (pure platform features), the first agent in the set scaffolds the module instead.

## Feature Module Structure (What Gets Generated)

```
feature/{featurename}/
├── build.gradle.kts                         ← scaffold owner (data-layer, or platform)
├── src/commonMain/
│   ├── kotlin/{pkg}/{featurename}/
│   │   ├── data/
│   │   │   ├── model/        DTOs with @Serializable
│   │   │   ├── remote/       Ktor Resources
│   │   │   ├── datasource/   Interface + Impl (+ platform actuals per source set)
│   │   │   └── repository/   Interface + Impl
│   │   ├── presentation/
│   │   │   ├── {Feature}ViewModel.kt        ← top-level, not nested
│   │   │   ├── {Feature}UiModel.kt
│   │   │   ├── ui/
│   │   │   │   ├── {Feature}Screen.kt       Screen + ScreenRoot (XScreen, Rule 13)
│   │   │   │   └── components/              one file per @Composable
│   │   │   └── navigation/                  Route + NavGraphBuilder extension
│   │   └── di/
│   │       └── {Feature}Modules.kt          top-level val {featurename}Module
│   └── composeResources/
│       └── values/strings.xml               Rule 12 — feature strings
└── src/{androidMain,iosMain,desktopMain}/   platform actuals (Rule 14 features only)
```

### UI organization rule

`{Feature}Screen.kt` follows a **strict 3-name allowlist** — the only top-level composables allowed are `{Feature}Screen`, `{Feature}ScreenRoot`, and the optional `EmptyContent` (present only when the design specifies a dedicated empty screen).

- **Loading/Failed are shared UI** — `ScreenRoot` routes them to `AppLoadingState`/`AppErrorState` from `designsystem.app`; a private `LoadingContent`/`FailedContent` is a violation.
- **Everything else** — including `{Feature}Content` and every sub-component — lives one file per composable under `components/{Name}.kt`.
- **Non-`@Composable` helpers** go in `{Feature}Utils.kt`, never under `components/`.
- **`@Preview`** composables are co-located (private) with what they preview and are exempt from the allowlist.

See [[Project-Requirements]] → UI File Organization.

## Execution Pattern

```
   ┌────────────────┐   ┌────────────────┐   ┌────────────────┐
   │ data-layer     │   │ platform       │   │ ui-layer       │
   │ (network/mixed)│   │ (Rule 14 only) │   │ (always)       │
   └────────────────┘   └────────────────┘   └────────────────┘
              │                  │                  │
              └──────────────────┼──────────────────┘
                                 ▼        (parallel — disjoint files)
                        ┌──────────────────┐
                        │ integrator       │
                        │ (last)           │
                        └──────────────────┘
                                 ▼
                        ./gradlew assembleDebug
                        ./gradlew ktlintFormat
```

## Context Variables

The orchestrator passes a subset of these to each agent (see `agents/_base/common.md`):

| Variable | Data | Platform | UI | Integration |
|----------|:--:|:--:|:--:|:--:|
| `{featurename}` | ✅ | ✅ | ✅ | ✅ |
| `{PKG_PREFIX}` | ✅ | ✅ | ✅ | ✅ |
| `{PKG_PATH}` | ✅ | ✅ | ✅ | ✅ |
| `{CORE_COMMON_PKG}` | ✅ | ✅ | ✅ | ✅ |
| `{CORE_DATA_PKG}` | ✅ | — | — | ✅ |
| `{CORE_DESIGNSYSTEM_PKG}` | ✅ | — | ✅ | ✅ |
| `{CORE_MODULES}` | ✅ | ✅ | — | ✅ |
| `{INIT_KOIN_PATH}` | — | — | — | ✅ |
| `{NAV_HOST_PATH}` | — | — | — | ✅ |

## Agent Pages

- [[Data-Layer]]
- [[Platform]]
- [[UI-Layer]]
- [[Integrator]]

---

Back to [[Agents]]
