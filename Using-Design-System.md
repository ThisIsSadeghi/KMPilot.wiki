# Using Design System Skill

Ensures feature UI code uses **X-components** from `:core:designsystem` instead of Material3. Auto-activates whenever Claude is editing a `Composable` in a feature module or the user mentions UI/screens/components.

**Not user-invocable** — it can't be triggered with a slash command. It enables itself based on context. The metadata declares `user-invocable: false`.

**Architecture reference:** `.claude/skills/_shared/patterns.md`

## Core Rule

**X-components ONLY in features. NO Material3 components.**

## Common Replacements

| Material3 | X-component |
|-----------|-------------|
| `Button` | `XButton` (plus variants: `XOutlinedButton`, `XIconButton`, `XTextButton`, `XTextIconButton`, `XOutlinedIconButton`, …) |
| `TextField` | `XTextField` |
| `Text` | `XText` |
| `Scaffold` (feature screen) | `XScreen` (Rule 13 — `XScaffold` is app-shell only) |
| `CircularProgressIndicator` | `XCircularProgressIndicator` |
| `coil3.compose.AsyncImage` | `AsyncImage` from `:core:designsystem` |

Full mappings live at `.claude/skills/using-design-system/references/component-mappings.md` and usage examples at `references/usage-examples.md`.

## Key Rules

1. **Imports** — `import {CORE_DESIGNSYSTEM_PKG}.*`; avoid Material3 in features.
2. **4-State UI pattern** — Uninitialized → Loading → Success → Failed (mandatory); Loading/Failed via the shared `AppLoadingState`/`AppErrorState`.
3. **Theme** — never wrap screens in `XTheme` (app-level only). Feature screens use `XScreen` (Rule 13) — never a `Scaffold`/`XScaffold`, which would nest a second Scaffold and double the insets.
4. **Navigation** — use `XNavHost` (pre-configured animations).
5. **ScreenRoot Pattern** — `{Feature}Screen` + `{Feature}ScreenRoot` pair required.
6. **Strings (Rule 12)** — `XText`/`XIcon` text args take `stringResource(Res.string.*)`, never literals. Shared strings via `DesignSystemResources`; ViewModel-origin strings via `UiText`.
7. **Typography** — text picks an M3 type-scale role (`style = MaterialTheme.typography.{role}` or an `XTextDefaults` preset), never raw `fontSize`/`fontWeight`/`fontFamily` except a blueprint-recorded override. The font family is global (wired in `XTheme.kt`), never set per-screen.

## Allowed Exceptions

Material3 is allowed only in:

- `:core:designsystem` module (for building wrappers)
- `MaterialTheme.colorScheme` / `MaterialTheme.typography` (accessing theme values — `XTheme` wraps `MaterialTheme`)
- Compose Foundation primitives (`Row`, `Column`, `Box`, `Spacer`)
- **Animation APIs** (`androidx.compose.animation.*`, `animation.core.*`, `foundation.interaction.*`) — not Material3, required for motion. Not a violation.

## Motion

Animation is **captured from the Stitch design**, implemented in dedicated `motion/` files — never inline in `Screen.kt`/components. Generic primitives ship in `:core:designsystem` `motion/` (`Modifier.shimmer()`, `PulseDot`, `AmbientMeshBackground`, `BokehCanvas`, `Modifier.pulseGlow()`, `RevealOnAppear`, `rememberReducedMotion()`); reuse them and write only feature-specific one-offs in `feature/.../presentation/ui/motion/{Feature}Motion.kt`. Press/hover feedback is dropped (android+ios targets). Full policy: `.claude/skills/_shared/motion.md`.

## Design-Aware Mode

When a Stitch design blueprint exists for the feature (`.claude/docs/{featurename}/designs/{featurename}_blueprint.md` with `blueprintConsumed == false` in `stitch-project.json`), the implementation skill (`/create-feature` or `/modify-feature`) uses the blueprint's Component Tree as the source of truth. This skill's component-mapping reference is loaded when needed for translation. See [[Design-Pipeline]].

## ScreenRoot Pattern

Every screen comes in a pair:

```kotlin
// Screen — ViewModel wrapper (NOT tested directly)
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
    XScreen(topBar = { XTopAppBar(/* … */) }) {
        // X-components only
    }
}
```

UI tests target `ScreenRoot`, not `Screen`. See [[Test-UI]].

## Validation Checklist

- [ ] No Material3 component imports in feature files
- [ ] All buttons use `XButton` variants
- [ ] All text uses `XText`
- [ ] Text uses `MaterialTheme.typography.{role}` / `XTextDefaults` — no raw `fontSize`/`fontWeight`/`fontFamily` except recorded overrides
- [ ] No hardcoded display strings — `stringResource`/`UiText` only (Rule 12)
- [ ] Screen uses `XScreen` (NOT `XScaffold`/`Scaffold`, NOT `XTheme`) — Rule 13
- [ ] `XTopAppBar` from `{CORE_DESIGNSYSTEM_PKG}.toolbar`
- [ ] `AsyncImage` uses `url` parameter (not `model`)
- [ ] 4-state pattern implemented
- [ ] ScreenRoot pattern: `Screen` + `ScreenRoot` pair exists

## See Also

- [[UI-Layer]] — uses this skill's mappings during generation
- [[Verify-UI]] — audits the result, including X-components compliance
- [[Project-Requirements]] — full architecture rules

---

Back to [[Skills]]
