# Create Feature Skill

End-to-end orchestration for building a brand new feature: PRD → tasks → parallel data/platform/UI/integration → living spec → cleanup.

**Invocation:**
```bash
/create-feature
```
**Auto-activates when** the user says "create a feature", "new module", "add feature", etc.

**Architecture reference:** `.claude/skills/_shared/patterns.md`

## Workflow

```
Phase 0  →  Phase 1  →  Phase 2  →  [USER CONFIRMS]
                                        │
                                        ▼
                                   Phase 3  →  [USER CONFIRMS]
                                        │
                                        ▼
                              Activate hook marker
                                        │
                                        ▼
                                   Phase 4  →  Phase 5  →  Remove marker  →  Done
```

### Phase 0 — Context Discovery (auto)

Detects, from the existing codebase:

- `PKG_PREFIX` (e.g. `thisissadeghi`)
- `INIT_KOIN_PATH` — file containing `startKoin`
- `NAV_HOST_PATH` — file containing the NavHost
- Core module packages (`CORE_COMMON_PKG`, `CORE_DATA_PKG`, `CORE_DESIGNSYSTEM_PKG`)

No user input required.

### Phase 1 — Design Artifact Detection

Looks for a Stitch design blueprint:

1. Does `.claude/docs/{featurename}/designs/{featurename}_blueprint.md` exist?
2. Read `.claude/docs/_project/stitch-project.json` → `features[featurename].blueprintConsumed`.

| Blueprint exists? | `blueprintConsumed` | Mode |
|-------------------|---------------------|------|
| Yes | `false` | **Design-aware** — blueprint drives UI layer |
| Yes | `true` | Normal — already consumed |
| No | N/A | Normal |

In design-aware mode, the blueprint's Pre-Implementation Contract auto-populates the UI section of the PRD in Phase 2.

### Phase 2 — PRD Generation

Analyses the request, picks the simple or complex template (`templates/prd-simple.md` or `prd-complex.md`), writes `.claude/docs/{featurename}/prd.md`, and **waits for user approval**.

### Phase 3 — Task Generation

Breaks the PRD into agent-assigned tasks using `templates/task-template.md`, writes `tasks.md` plus individual `task-*.md` files, and **waits for user approval**.

### Phase 4 — Implementation

Up to four agents execute the work; **parallel is the recommended pattern**. The agent set is selected by the feature's **Platform Profile** tag (classified in Phase 2 — `network` / `platform-capability` / `native-view` / `mixed`):

| Agent | Layer | Runs |
|-------|-------|------|
| `data-layer` | Models, Resources, DataSource, Repository, build.gradle.kts | First or parallel — `network`/`mixed` only |
| `platform` | Platform capability: `commonMain` DataSource + per-platform actuals + `platformModule` (Rule 14) | First or parallel — `platform-capability`/`native-view`/`mixed` only |
| `ui-layer` | UiModel (single container), ViewModel, Screen + ScreenRoot, components (1/file + @Preview), navigation, strings.xml (+ native-view `expect @Composable` for Rule 14) | First or parallel |
| `integrator` | DI module + 4(+1) integration points + first-feature Welcome handoff + `spec.md` | Last |

A plain `network` feature runs the original three (no `platform`). See [[Feature-Development-Agents]].

Before any feature edit the skill activates the hook marker:

```bash
touch /tmp/.claude-kmpilot-skill-active
```

### Phase 5 — Cleanup

1. Verify `spec.md` exists.
2. Remove `prd.md` + `tasks.md` + `task-*.md` (they're ephemeral; `spec.md` is permanent).
3. If design-aware: set `features[featurename].blueprintConsumed = true` in `stitch-project.json`.
4. Remove the hook marker:

   ```bash
   rm -f /tmp/.claude-kmpilot-skill-active
   ```

## Critical Rules

1. **User approval required** after Phase 2 (PRD) and Phase 3 (tasks). Never skip.
2. **Documentation lives at** `.claude/docs/{featurename}/`. PRD/tasks are ephemeral, `spec.md` is permanent.
3. **Validate build after each layer**:
   ```bash
   ./gradlew :feature:{featurename}:assembleAndroidMain
   ```

## Error Handling

On build failure, layer-specific troubleshooting docs are loaded on demand:

- Data layer → `troubleshooting/data.md`
- UI layer → `troubleshooting/ui.md`
- Integration → `troubleshooting/integration.md`

## Completion Report

```
## Feature Complete: {FeatureName}
- Data layer implemented
- UI layer implemented
- Integration complete (4 points)
- Build passing + ktlint formatted
- @Preview composables present in UI files
- Living spec: .claude/docs/{featurename}/spec.md
- Ephemeral artifacts cleaned
{Design-aware: "- blueprintConsumed set to true in stitch-project.json"}

Next: navController.navigate({FeatureName}Route)
```

## Examples

### Simple feature (UI only)
```
> Create settings feature with toggle switches for notifications and dark mode
```
Generates: ViewModel, Screen, Navigation, DI module — no DataSource/Repository.

### Feature with API
```
> Create product catalog with list, search, and detail screens
> GET /api/products → { id, name, price, imageUrl }
```
Generates: Models, Ktor Resources, DataSource, Repository, UiModel, ViewModels, Screens, Navigation, DI module.

### Design-aware
```
> /design-ui mywidget    # produces blueprint
> /create-feature    # Phase 1 detects the blueprint and implements design-aware
```
See [[Design-Pipeline]] for the full design → implement → verify flow.

## See Also

- [[Modify-Feature]] — change an existing feature
- [[Design-Pipeline]] — design-aware mode and blueprint contract
- [[Feature-Development-Agents]] — what each agent does
- [[Hooks-and-Guardrails]] — the marker contract that enables feature edits
- [[Project-Requirements]] — architecture rules every generated feature follows

---

Back to [[Skills]]
