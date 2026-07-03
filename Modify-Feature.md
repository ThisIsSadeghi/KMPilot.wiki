# Modify Feature Skill

Apply changes to an existing feature using a **spec-first** workflow with a mandatory user-approval gate on the proposed spec diff before any code change.

**Invocation:**
```bash
/modify-feature
```
**Auto-activates when** the user says "change", "modify", "update", "fix", "add to" a feature.

**Architecture reference:** `.claude/skills/_shared/patterns.md`

## Workflow

```
Parse → Spec Check → Design Artifact Detection → Understand → Plan →
Draft Spec → [USER APPROVES] → Activate marker → Implement → Validate →
Update Spec → Remove marker → Done
```

### 1. Parse feature name

Extracted from the request: "add sorting to productlist" → `productlist`. Validated against `feature/{featurename}/src/commonMain/kotlin/`.

### 2. Spec check

Loads `.claude/docs/{featurename}/spec.md`.

If the spec is **missing**, the skill **stops** and tells you:

```
No spec found for '{featurename}'. Please run /audit-spec {featurename} first
to generate one, then re-invoke /modify-feature.
```

The skill does **not** auto-invoke `/audit-spec` — you control the pipeline.

### 3. Design Artifact Detection

Same logic as `/create-feature`'s Design Artifact Detection phase. If a blueprint exists and `blueprintConsumed == false`, enters **design-aware mode**. See [[Design-Pipeline]].

### 4. Understand

Reads the spec's Requirements, Architecture, State Management, and Navigation sections.

### 5. Plan

Determines which layers are affected (data, UI, integration). Loads layer-specific architecture references on demand. In design-aware mode, plans XTheme updates first (from the blueprint's Color Audit) and reads the blueprint's Component Tree.

### 6. Draft spec changes

Proposes updates in **diff format**:

```markdown
## Proposed Spec Changes: {featurename}
**Current Version:** X.Y.Z → **Proposed:** X.Y+1.Z

### Section N: {Name}
```diff
  existing content
+ added content
- removed content
```
### Rationale
{why these changes are needed}
```

### 7. Review Gate (REQUIRED)

The user **must** choose one of:

- **Approve** — proceed with implementation
- **Modify** — request changes to the proposed spec
- **Reject** — abort

This step is never skipped. Approving the spec *before* code change means:

- No scope creep — the user sees exactly what will change.
- Spec authority is maintained — the spec is updated intentionally, not as an afterthought.
- Failed implementations don't leave a partially-updated spec behind.

### 8. Implement

The skill activates the hook marker (`touch /tmp/.claude-kmpilot-skill-active`) and applies the changes following the patterns in `_shared/patterns.md`. For UI changes, the component-mapping reference from `using-design-system` is loaded.

**UI file layout (strict allowlist).** When adding or moving composables: `{Feature}Screen.kt` accepts only the 3 allowlist names (`Screen`, `ScreenRoot`, and optionally `EmptyContent`); Loading/Failed route to the shared `AppLoadingState`/`AppErrorState` from `designsystem.app` — a private `LoadingContent`/`FailedContent` is a violation; every other composable — including `{Feature}Content` — lives one-per-file under `presentation/ui/components/`; non-composable helpers go in `presentation/ui/{Feature}Utils.kt`; `ScreenRoot` uses `XScreen`, never a `Scaffold`/`XScaffold` (Rule 13). See [[Project-Requirements]] → UI File Organization.

**Previews (mandatory for new components).** When the modification adds a new component, the skill also (1) ensures the feature `build.gradle.kts` has `libs.compose.ui.tooling.preview` + `androidRuntimeClasspath(libs.compose.ui.tooling)`, and (2) generates a co-located `private` `@Preview` wrapped in `XTheme`, using the import `androidx.compose.ui.tooling.preview.Preview` (never the deprecated `org.jetbrains.compose…`).

**Design-aware branch.** Implements in this order:

1. **XTheme update** — adds every missing M3 role from the blueprint's Pre-Implementation Contract to **both** `XLightColors` and `XDarkColors` in `XTheme.kt`. Verifies `./gradlew :core:designsystem:assembleAndroidMain`.
2. **X-Component Constraint Check** — collects the unique set of design system source files the blueprint needs (one file may define many composables: e.g. `XButton.kt` defines `XButton`, `XOutlinedButton`, `XIconButton`, `XTextIconButton`, `XOutlinedIconButton`). Reads each file in full and catalogs **every composable** defined in it. For each composable extracts:
   - `defaultMinSize` constraints
   - Default parameter values that differ from blueprint intent (e.g. `XIconButton` defaults to a visible `surface` background)
   - Hardcoded internal padding that overrides `contentPadding`
   - Internal `Modifier.then(...)` calls the caller cannot override

   Decides each conflict's resolution **before writing code**: override via modifier, override via parameter, or accept as architectural limitation.

3. **Component implementation** — implements UI from the blueprint's Component Tree using design screenshots only as visual cross-reference.
4. **Post-Implementation Checklist** — walks every item in the blueprint's Post-Implementation Checklist before declaring done.

### 9. Validate build

```bash
./gradlew :feature:{featurename}:assembleAndroidMain
./gradlew :feature:{featurename}:ktlintFormat
```

### 10. Update specification

Apply the **approved** spec changes (don't regenerate from scratch). Add a changelog entry:

```markdown
## Last Updated
- {YYYY-MM-DD} - {brief description}
```

Version bump: **patch** (X.Y.Z+1) for fixes, **minor** (X.Y+1.0) for new functionality.

In design-aware mode also:

- Add a UI Design section to the spec referencing the blueprint and screenshots
- Set `features[featurename].blueprintConsumed = true` in `stitch-project.json`

Remove the hook marker:

```bash
rm -f /tmp/.claude-kmpilot-skill-active
```

## Completion Checklist

- [ ] Spec changes drafted and USER APPROVED
- [ ] Build passes
- [ ] Code formatted (ktlint)
- [ ] Spec updated with approved changes
- [ ] Changelog entry added
- [ ] Version bumped
- [ ] (Design-aware) `blueprintConsumed` set to `true` in `stitch-project.json`

## Examples

```bash
> Add pagination to the product list feature
> Refactor the login screen to use a stepper for multi-step authentication
> Fix the loading state not showing in the profile feature
> Add a forgot password screen to the login feature
```

Each goes through the same spec-first gate before any code changes.

## See Also

- [[Create-Feature]] — for new features
- [[Audit-Spec]] — generate a spec for a feature that doesn't have one yet
- [[Design-Pipeline]] — design-aware branch and blueprint contract
- [[Hooks-and-Guardrails]] — why direct `feature/` edits are blocked

---

Back to [[Skills]]
