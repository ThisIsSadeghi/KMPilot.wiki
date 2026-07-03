# Design Pipeline

KMPilot pairs UI design and implementation through a three-skill pipeline that communicates through a single artifact — the **Compose Implementation Blueprint** — and a single config file.

```
┌────────────────┐    ┌────────────────────┐    ┌─────────────┐
│  /design-ui  │ ─▶ │ /create-feature or   │ ─▶ │ /verify-ui  │
│                │    │ /modify-feature     │    │             │
│ Stitch design  │    │ (design-aware     │    │ HTML ↔ Code │
│ → blueprint    │    │ mode)             │    │ token audit │
└────────────────┘    └────────────────────┘    └─────────────┘
       │                       │                       │
       ▼                       ▼                       ▼
  stitch-project.json   blueprintConsumed=true   features[*].verification
```

Each skill is independently invocable — **no skill calls another skill**. You drive the pipeline.

## The Blueprint Contract

| File | Owner | Role |
|------|-------|------|
| `.claude/docs/_project/stitch-project.json` | `design-ui` (init), all three skills (update) | Single source of truth for Stitch projectId, shared state-screen IDs, per-feature screen IDs, design-system ID, `blueprintConsumed` flag, and verification record. |
| `.claude/docs/{featurename}/designs/{featurename}_blueprint.md` | `design-ui` writes, implementation skills read | The Compose Implementation Blueprint: Pre-Implementation Contract (Color Audit + Component Overrides + Typography Updates Required) + Component Tree (incl. Secondary Screens) + `## Motion` table + Post-Implementation Checklist. |
| `.claude/docs/{featurename}/designs/extracted/stitch_{state}.html` | `design-ui` downloads, `verify-ui` reuses | Raw Stitch HTML for success / loading / failed / empty states. Stitch URLs are single-use, so files are persisted. |
| `.claude/docs/{featurename}/designs/extracted/tokens_{state}.md` | `design-ui` extracts, `verify-ui` reuses | Token inventory produced by `extract_tokens.py` (Tailwind class → dp/sp/color/% conversion). |
| `.claude/docs/{featurename}/designs/extracted/icons.json` | `design-ui` generates (manifest), implementation materializes XMLs, `verify-ui` audits | Icons manifest produced by `download_assets.py --type icons`. Drives icon-XML materialization in design-aware mode and the Icons Manifest Audit in `verify-ui`. |
| `.claude/docs/{featurename}/designs/extracted/images.json` | `design-ui` generates (manifest), implementation materializes assets, `verify-ui` audits | Images manifest produced by `download_assets.py --type images`. Drives raster-asset materialization and the Images Manifest Audit. |
| `.claude/docs/{featurename}/designs/extracted/fonts.json` | `design-ui` detects, implementation materializes via `download_font.py`, `verify-ui` audits | Detected design typeface. A typeface differing from the theme triggers a **one-time global font swap** (`XFontFamily()` in `XTheme.kt`) — never a per-feature font. |
| `.claude/docs/{featurename}/designs/{featurename}_audit.md` | `verify-ui` | Audit report (mismatch blocks only, no OK rows). |

### `blueprintConsumed` lifecycle

1. `design-ui` writes a new blueprint → sets `features[featurename].blueprintConsumed = false`.
2. Implementation skill (`/create-feature` or `/modify-feature`) detects the unconsumed blueprint, enters **design-aware mode**, implements the design, and finally sets `blueprintConsumed = true`.
3. `verify-ui` does **not** read the blueprint's token data — by the time it runs, the blueprint has done its job; the audit's design ground truth is the HTML. The **one** blueprint section verify-ui consults is the `Component Overrides` table in `Pre-Implementation Contract`.

## Design-Aware Mode

When an implementation skill (`/create-feature` or `/modify-feature`) starts, it runs a **Design Artifact Detection** step:

| Blueprint file? | `blueprintConsumed` | Mode |
|-----------------|---------------------|------|
| Yes | `false` | **Design-aware** — blueprint drives UI layer |
| Yes | `true` | Normal mode |
| No | N/A | Normal mode |

In design-aware mode the implementation skill:

1. **Updates `XTheme.kt`** — adds every missing M3 color role from the blueprint's Color Audit to **both** `XLightColors` and `XDarkColors`.
2. **X-Component Constraint Check** — for every X-component the blueprint uses, reads the full source file of the matching `X*.kt`, catalogs defaultMinSize, hardcoded padding, default colors, and decides each override resolution **before writing code**.
3. **Implements** the blueprint's Component Tree using `MaterialTheme.colorScheme.*` (never raw `Color()` hex).
4. **Walks the Post-Implementation Checklist** in the blueprint before declaring done.
5. Marks `blueprintConsumed: true` in `stitch-project.json`.

## Optional States & Shared State Screens

Only the **success** state is mandatory per feature. Loading / Failed / Empty are **user-selected** at design time:

- **Loading / Failed** — opt-in, and **shared** across the whole project. Project Init does **not** generate them; they're designed **lazily** by the first feature that opts in, then every later feature reuses the same IDs (`stitch-project.json.sharedStateScreens.{loading,failed}.screenId`).
- **Empty** — opt-in **and** only offered for list-based features; designed per-feature.
- **Skipped states** get no design reference: no screenshot, no token inventory. The blueprint marks them "Skipped". Implementation still handles all four UI states (Rule 4) — just without a design to match.

The selected states are recorded at `stitch-project.json.features[featurename].states = { loading, failed, empty }`. `verify-ui` audits only the states that are `true`.

## Secondary Screens

`/design-ui {featurename}` designs a whole **feature**, not a single screen: the primary success screen plus any tightly-related secondary screens, each tagged with a `kind` in `stitch-project.json.features[{featurename}].secondaryScreens[]`:

- **`kind: surface`** — an overlay (bottom sheet, dialog, modal, drawer, panel), implemented via the role's host X-component from `ScreenRoot`, visibility on `*UiModel`; not a nav destination.
- **`kind: screen`** — a full sibling screen (e.g. profile → edit-profile), implemented as a child route inside the same `NavGraphBuilder.{featurename}()` extension.

Each secondary goes through the full pipeline: designed + approved in `design-ui`, implemented per `kind` by the implementation skill, then audited with the full token machinery in `verify-ui` (Step 5.5b).

## Cross-Screen Chrome Consistency

When designing a new feature, `design-ui` snapshots the existing approved features' chrome (top app bar, bottom nav, screen background) and injects a "Shared Conventions" block into the Stitch generation prompt. The chrome only changes if the user explicitly asks for it.

## End-to-End Example

```bash
# 1. Design
/design-ui myfeature
# user approves designs in Stitch
# → .claude/docs/myfeature/designs/myfeature_blueprint.md
# → stitch-project.json: features.myfeature.blueprintConsumed = false

# 2. Implement
/create-feature
# Design Artifact Detection finds the blueprint
# Implementation runs design-aware
# → stitch-project.json: features.myfeature.blueprintConsumed = true

# 3. Verify
/verify-ui myfeature
# HTML ↔ Code token audit + X-components compliance
# → .claude/docs/myfeature/designs/myfeature_audit.md
# → stitch-project.json: features.myfeature.verification = { verified: true, ... }
```

## Why It's Decoupled

Each skill is a self-contained tool with a clear contract on the shared artifacts. You can:

- Skip `design-ui` for features without a custom design.
- Re-run `create-feature` later against the same blueprint (re-set `blueprintConsumed: false`).
- Run `verify-ui` after every modification without re-running design.
- Mix and match — the design pipeline is opt-in.

## See Also

- [[Design-UI]] — Phase-by-phase Stitch workflow
- [[Verify-UI]] — Token audit + X-components compliance details
- [[Create-Feature]] — Design-aware Design Artifact Detection (Phase 1)
- [[Modify-Feature]] — Design-aware Design Artifact Detection

Back to [[Home]]
