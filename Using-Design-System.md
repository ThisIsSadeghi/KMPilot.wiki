# Using Design System Skill

Ensures feature UI code uses **X-components** from `:core:designsystem` instead of Material3. Auto-activates whenever Claude is editing a `Composable` in a feature module or the user mentions UI/screens/components.

**Not user-invocable** — it can't be triggered with a slash command. It enables itself based on context. The metadata declares `user-invocable: false`.

**Architecture reference:** `.claude/skills/_shared/patterns.md`

## Core Rule

**X-components ONLY in features. NO Material3 components.**

## Common Replacements

| Material3 | X-component |
|-----------|-------------|
| `Button` | `XButton` (plus 7 variants: `XOutlinedButton`, `XIconButton`, `XTextButton`, `XTextIconButton`, `XOutlinedIconButton`, …) |
| `TextField` | `XTextField` |
| `Text` | `XText` |
| `Scaffold` | `XScaffold` |
| `CircularProgressIndicator` | `XCircularProgressIndicator` |
| `coil3.compose.AsyncImage` | `AsyncImage` from `:core:designsystem` |

Full mappings live at `.claude/skills/using-design-system/references/component-mappings.md` and usage examples at `references/usage-examples.md`.

## Key Rules

1. **Imports** — `import {CORE_DESIGNSYSTEM_PKG}.*`; avoid Material3 in features.
2. **4-State UI pattern** — Uninitialized → Loading → Success → Failed (mandatory).
3. **Theme** — never wrap screens in `XTheme` (app-level only); use `XScaffold`.
4. **Navigation** — use `XNavHost` (pre-configured animations).
5. **ScreenRoot Pattern** — `{Feature}Screen` + `{Feature}ScreenRoot` pair required.

## Allowed Exceptions

Material3 is allowed only in:

- `:core:designsystem` module (for building wrappers)
- `MaterialTheme.colorScheme` / `MaterialTheme.typography` (accessing theme values — `XTheme` wraps `MaterialTheme`)
- Compose Foundation primitives (`Row`, `Column`, `Box`, `Spacer`)

## Design-Aware Mode

When a Stitch design blueprint exists for the feature (`.claude/docs/{featurename}/designs/{featurename}_blueprint.md` with `blueprintConsumed == false` in `stitch-project.json`), the implementation skill (`/creating-kmp-feature` or `/modifying-kmp-feature`) uses the blueprint's Component Tree as the source of truth. This skill's component-mapping reference is loaded when needed for translation. See [[Design-Pipeline]].

## ScreenRoot Pattern

Every screen comes in a pair:

```kotlin
// Screen — ViewModel wrapper (NOT tested directly)
@Composable
fun FeatureScreen(viewModel: FeatureViewModel, onBackClick: () -> Unit) {
    val uiState by viewModel.uiState.collectAsStateWithLifecycle()
    FeatureScreenRoot(
        uiState = uiState,
        onBackClick = onBackClick,
        onRetry = viewModel::retry,
    )
}

// ScreenRoot — ViewModel-independent (TESTABLE)
@Composable
fun FeatureScreenRoot(
    uiState: FeatureUiModel,
    onBackClick: () -> Unit,
    onRetry: () -> Unit,
) {
    // All UI implementation here, X-components only
}
```

UI tests target `ScreenRoot`, not `Screen`. See [[Test-UI]].

## Validation Checklist

- [ ] No Material3 component imports in feature files
- [ ] All buttons use `XButton` variants
- [ ] All text uses `XText`
- [ ] Screen wrapped in `XScaffold` (NOT `XTheme`)
- [ ] `XTopAppBar` from `{CORE_DESIGNSYSTEM_PKG}.toolbar`
- [ ] `AsyncImage` uses `url` parameter (not `model`)
- [ ] 4-state pattern implemented
- [ ] ScreenRoot pattern: `Screen` + `ScreenRoot` pair exists

## See Also

- [[UI-Layer-Agent]] — uses this skill's mappings during generation
- [[Verify-UI]] — audits the result, including X-components compliance
- [[Project-Requirements]] — full architecture rules

---

Back to [[Skills]]
