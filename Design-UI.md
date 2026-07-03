# Design UI Skill

Design UI screens in **Google Stitch** and produce a **Compose Implementation Blueprint** plus persisted HTML + token inventories. `design-ui` is a *design-only* skill — it never writes Compose code or invokes another skill.

**Invocation:**
```bash
/design-ui                # one-time project init
/design-ui myfeature      # design (or resume) a feature
```

**One feature per invocation** — `/design-ui {featurename}` designs the feature's primary screen **plus any tightly-related secondary screens** (an overlay surface like a bottom sheet/dialog, or a full sibling screen like an edit screen), all in the same pass.

**Requires:**
- The **Stitch MCP server**. If it's not configured the skill runs a guided setup and stops — you must configure it and restart Claude Code before continuing.
- **Python 3** on `PATH`. A tooling preflight (`python3 --version`) runs before any other work; the skill extracts design tokens via `extract_tokens.py` and generates the icons/images manifests via `download_assets.py`. If Python 3 is missing the skill stops with install instructions.

## What It Produces

| Artifact | Path |
|----------|------|
| Shared project config | `.claude/docs/_project/stitch-project.json` |
| Per-state screenshots (selected states only) | `.claude/docs/{featurename}/designs/{featurename}_{state}.png` |
| Design spec | `.claude/docs/{featurename}/designs/{featurename}.md` |
| **Compose Implementation Blueprint** | `.claude/docs/{featurename}/designs/{featurename}_blueprint.md` |
| Raw HTML per state | `.claude/docs/{featurename}/designs/extracted/stitch_{state}.html` |
| Token inventories per state | `.claude/docs/{featurename}/designs/extracted/tokens_{state}.md` |
| Icons manifest | `.claude/docs/{featurename}/designs/extracted/icons.json` |
| Images manifest | `.claude/docs/{featurename}/designs/extracted/images.json` |
| Fonts manifest (typeface detection) | `.claude/docs/{featurename}/designs/extracted/fonts.json` |

The blueprint references project-wide rules (`patterns.md`, `m3-colors.md`, `X_COMPONENTS_CATALOG.md`) rather than restating them. Besides tokens and the Component Tree it also captures **typography** (detected typeface → the blueprint's *Typography Updates Required*, driving a one-time global font swap when needed) and **motion** (a `## Motion` table of captured animation rows — interaction/hover feedback is dropped; the 4 non-interaction families are kept).

## Workflow

```
[USER INVOKES]
   │
   ├─ Tooling Preflight (python3 --version) — must pass first
   │
   ├─ Project Init (auto-runs if stitch-project.json missing or initState.completedAt null)
   │     └ Creates shared Stitch project + design system. Does NOT create shared screens.
   │
   ├─ Phase 0: Preflight
   │     └ Verify MCP, resolve feature context, register or resume the feature in the shared project
   │
   ├─ Phase 1: Design
   │     └ Confirm screen grouping (primary + secondaries) → generate / iterate screens →
   │       export approved designs as screenshots → extract HTML + tokens →
   │       generate icons/images/fonts manifests → write blueprint
   │
   └ [USER APPROVES DESIGN] → blueprint saved → DONE
```

## Project Init (one-time per repo)

Runs automatically when `.claude/docs/_project/stitch-project.json` doesn't exist or `initState.completedAt` is null — Phase 0 preflight bootstraps it. You may also run `/design-ui` **without a feature name** to trigger it explicitly. It creates:

- The shared Stitch project
- The shared design system (Tailwind config) discovered from the project's `XTheme.kt` color/typography roles

**It does NOT create the shared Loading/Failed screens.** Those are designed **lazily** by the first feature that opts into them (Phase 1), then reused by every later feature. See [[Design-Pipeline]] → Optional States.

## Critical Rules

1. **User confirmation required** after Phase 1 (design approval).
2. **All design changes go through Stitch** — never edit designs outside the Stitch MCP tools.
3. **Screenshots live at** `.claude/docs/{featurename}/designs/` (committed, visible to user).
4. **Single config architecture** — all Stitch state lives in `stitch-project.json` (projectId, shared screen IDs, per-feature screen metadata, state selections, `blueprintConsumed`). There are no per-feature `stitch.json` files.
5. **Stitch MCP is mandatory** — stop and ask the user to configure it if missing.
6. **Blueprint is the handoff artifact** — contains Pre-Implementation Contract + Post-Implementation Checklist. Consumed via `blueprintConsumed` flag.
7. **`blueprintConsumed` lifecycle** — `design-ui` sets `false` when saving; implementation skills set `true` after consuming.
8. **M3 Color Roles Only** — every color must map to an M3 role defined in `XTheme.kt`'s `XLightColors`/`XDarkColors`. The Color Audit identifies missing roles and lists them in the blueprint's Pre-Implementation Contract. Feature code uses `MaterialTheme.colorScheme.*` exclusively — never hardcoded `Color()`.
9. **Project Init auto-runs when needed** — Phase 0 checks for `stitch-project.json`; if absent or `initState.completedAt` is null, Init runs automatically, then Phase 0 resumes. You can also invoke it explicitly with no feature-name argument.
10. **Cross-Screen Chrome Consistency** — shared chrome (top app bar style, bottom nav, screen background) is captured from existing approved features and injected as a "Shared Conventions" block unless you explicitly ask for different chrome.
11. **Optional states — user-selected, lazily designed** — only **success** is mandatory. Loading/Failed are opt-in and **shared** (designed lazily by the first opter-in, reused thereafter). Empty is opt-in and offered only for list-based features. Selections are stored at `features[featurename].states`; skipped states get no screenshot, no token inventory, and a "Skipped" marker in the blueprint.
12. **One feature per invocation — primary + secondary screens** — a feature is its primary success screen plus zero or more tightly-related secondary screens, each either an **overlay surface** (`kind: surface` — bottom sheet, dialog, modal, drawer, panel) or a **full sibling screen** (`kind: screen` — e.g. profile → edit-profile). Detected screens are classified and the grouping is **confirmed with the user** before generating; genuinely separate features still split. Each secondary goes through the full pipeline (generate → approve → HTML/token extract → blueprint section) and is persisted under `features[{featurename}].secondaryScreens[]` with its `kind`.

## Error Handling

| Error | Action |
|-------|--------|
| Stitch MCP not available | Run the guided setup, then stop — the user must configure the MCP server and restart Claude Code before the skill can continue |
| MCP shows Connected but tools return "No such tool available" | HTTP transport timed out mid-session. Open the `/mcp` dialog → reconnect Stitch; if tools are still absent, restart Claude Code |
| Stitch generation times out / connection reset | **Do NOT retry** — the generation often succeeded server-side and a retry creates a duplicate. Open `https://stitch.withgoogle.com/projects/{projectId}` in the browser to trigger sync, then `list_screens` finds the new screen |
| Generation fails with non-timeout error | Retry with refined prompt, max 3 attempts |
| Stitch project not found | Auto-create |
| `stitch-project.json` not found | Run Project Init first (no feature name argument) |

## Completion Report

```
## UI Designer Complete: {FeatureName}

Stitch Project ID: {projectId} (shared)
Design System ID: {designSystemAssetId}
Project config: .claude/docs/_project/stitch-project.json

# One row per SELECTED state only — Success always; others only if states.{state} == true.
# Plus one row per secondary screen in secondaryScreens[] (label + role + kind).
| State   | Screenshot |
|---------|------------|
| Success | designs/{featurename}.png |
| Loading | .claude/docs/_shared/designs/loading.png (shared) |  ← only if states.loading
| Failed  | .claude/docs/_shared/designs/failed.png (shared)  |  ← only if states.failed
| Empty   | designs/{featurename}_empty.png                    |  ← only if states.empty

States selected: success[, loading][, failed][, empty]
States skipped (no design reference): {list, or "none"}

Design spec: designs/{featurename}.md
Blueprint:   designs/{featurename}_blueprint.md
blueprintConsumed: false
```

The report ends with a routed next step: run `/clear` first (the blueprint + `stitch-project.json` are durable artifacts — the implementation skill re-reads them fresh, so clearing frees the large Stitch/HTML context), then:

- **Feature doesn't exist yet** (no Kotlin source) → `/create-feature {featurename}`
- **Feature exists** (Kotlin source present) → `/modify-feature {featurename}`
- After implementation → `/verify-ui {featurename}`

## See Also

- [[Design-Pipeline]] — full design → implement → verify flow
- [[Verify-UI]] — what the audit checks
- [[Create-Feature]] — design-aware Design Artifact Detection
- [[Modify-Feature]] — design-aware Design Artifact Detection

Back to [[Skills]]
