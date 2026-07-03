# Platform Agent

Implements the **capability/provider half** of a platform feature (Rule 14): a device/native API — GPS, camera, BLE, biometrics, sensors — hidden behind a `commonMain` DataSource interface returning `Either<T>`, with one `actual` per target and DI via `expect/actual val platformModule`. Invoked by the `create-feature` skill in Phase 4 when the feature's **Platform Profile** is `platform-capability`, `native-view`, or `mixed`.

**Model:** `sonnet` · **Color:** orange · **Allowed tools:** Read, Write, Edit, Glob, Grep, `./gradlew`

**Provider-only:** this agent writes the DataSource interface + per-platform actuals + `platformModule`. It writes **no** `@Composable` — the native-view `expect/actual` composable (Pattern C) is the [[UI-Layer]] agent's job.

## The Three Patterns (Rule 14)

1. **Capability as a DataSource** — `commonMain` interface returning `Either<DTO>`, one `actual` class per target. The Repository delegates and returns `Either<DTO>` unchanged (Rule 11); the ViewModel can't tell GPS from HTTP.

   ```kotlin
   interface LocationDataSource { suspend fun current(): Either<LatLng> }   // commonMain
   ```

2. **DI via `internal expect/actual val platformModule`** — platform `actual` classes can't be bound in the common Koin module; they're bound per-target and pulled into the feature module with `includes(platformModule)`. Only `{featurename}Module` is public.

3. **Native view via `expect @Composable`** — `PlatformX()` in `commonMain` with `AndroidView` / `UIKitView` / desktop-fallback actuals under `components/`. Written by [[UI-Layer]], not this agent.

## Sourcing Precedence

The one judgment call, confirmed with the user during PRD (Phase 2):

| Option | When |
|--------|------|
| 1. Multiplatform lib | A maintained KMP library covers the capability — single `commonMain` dep behind a thin DataSource |
| 2. `expect/actual` in the feature | No good lib — hand-write the per-target actuals |
| 3. iOS-Swift bridge | The iOS `actual` needs a Swift-only SDK — Kotlin side finished here, then the user runs [[Bridge-Swift]] |

Permissions are their own capability, not buried inside the map/camera one.

## Workflow

0. **Module scaffold (conditional)** — for a pure `platform-capability`/`native-view` feature, `data-layer` doesn't run, so this agent creates `feature/{featurename}/build.gradle.kts` from the gradle template (+ source-set dirs) first.
1. Confirm the sourcing option from the PRD's Platform Profile & Capabilities section.
2. **Option 1** → add the `commonMain` dependency; expose it through a thin DataSource interface so Repository/ViewModel stay lib-agnostic.
3. **Option 2** → `commonMain` interface `{Capability}DataSource` (`suspend fun(): Either<DTO>`) + `actual` class per target: **androidMain + iosMain + desktopMain**. Desktop = graceful `Either.Failure` fallback. A missing target `actual` breaks the build.
4. **DI** → `internal expect val platformModule: Module` (commonMain) + an `internal actual` per target binding the impl with `singleOf(::Impl).bind<Interface>()`.
5. **Option 3 / iOS needs Swift** → write the `iosMain` interface + provider stub, do **not** write Swift, flag a `/bridge-swift` follow-up in the report.
6. Self-check (Rule 11): `grep import .*\.presentation\.` in its files → zero.
7. Validate: `./gradlew :feature:{featurename}:assembleAndroidMain`.

## Hands Off To

- **[[UI-Layer]]** — gets the DataSource interface name + DTO so the ViewModel/Repository wiring and any `expect @Composable` native view line up.
- **[[Integrator]]** — pulls `platformModule` into `{featurename}Module` via `includes(platformModule)` and (Android) provides any `androidContext()` the actual needs.

## Output Report

```
## Platform Layer Complete: {featurename}

### Sourcing option
{1 multiplatform lib | 2 expect/actual | 3 iOS-Swift bridge}

### Files Created
- data/datasource/{Capability}DataSource.kt            (commonMain — interface, Either<DTO>)
- data/datasource/{Capability}DataSourceAndroid.kt     (androidMain — actual)
- data/datasource/{Capability}DataSourceIos.kt         (iosMain — actual)
- data/datasource/{Capability}DataSourceDesktop.kt     (desktopMain — fallback)
- di/PlatformModule.kt + .android/.ios/.desktop        (internal expect/actual val platformModule)

### Targets covered
✅ android  ✅ ios  ✅ desktop (fallback)

### Rules Followed
✅ Capability behind commonMain interface → Either<DTO> (Rule 14, Rule 2)
✅ Interface + Impl pairs (Rule 1)
✅ No presentation imports (Rule 11 self-check passed)
✅ DI via expect/actual platformModule
✅ Build passing

### Follow-ups
{- iOS actual needs Swift → run /bridge-swift | none}
```

## See Also

- [[Feature-Development-Agents]] — the 4-agent set and Platform Profile routing
- [[Bridge-Swift]] — the iOS-Swift leg when an actual needs Swift
- [[Project-Requirements]] → Rule 14

---

Back to [[Feature-Development-Agents]] | [[Agents]]
