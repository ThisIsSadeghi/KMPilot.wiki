# Skills

Skills are reusable, multi-phase workflows shipped with the project under `.claude/skills/`. They auto-activate on intent (e.g. "create a feature") or can be invoked explicitly with a slash command.

**New to skills?** See [[Getting-Started]] for an introduction.

## Invocation

| Method | Example |
|--------|---------|
| Auto-activate | "create a login feature" → `create-feature` activates |
| Manual invoke | `/create-feature` |
| Argument-aware | `/design-ui myfeature`, `/verify-ui myfeature` |

## Available Skills

### Implementation

| Skill | Purpose | Detail |
|-------|---------|--------|
| `create-feature` | Build a new feature end-to-end (PRD → tasks → data/platform/UI/integration → spec) | [[Create-Feature]] |
| `modify-feature` | Modify an existing feature using a spec-first review gate | [[Modify-Feature]] |

Both skills auto-detect a Stitch design **blueprint** for the target feature and enter **design-aware mode** when one is present and unconsumed.

### Design

| Skill | Purpose | Detail |
|-------|---------|--------|
| `design-ui` | Design screens in Google Stitch, produce a Compose Implementation Blueprint + token inventories | [[Design-UI]] |
| `verify-ui` | Verify a feature's UI implementation against the Stitch design (HTML ↔ Code, plus X-components compliance) | [[Verify-UI]] |
| `using-design-system` | Auto-activates to enforce X-components instead of Material3 when editing feature UI code | [[Using-Design-System]] |

### Platform

| Skill | Purpose | Detail |
|-------|---------|--------|
| `bridge-swift` | Bridge Swift to KMP via Interface Injection (iOS SDKs, biometrics, payments, camera, etc.) | [[Bridge-Swift]] |

Platform capabilities and native views themselves are handled **inside** `create-feature`/`modify-feature` (Rule 14 — no separate command); `bridge-swift` is only the iOS-Swift leg those skills route you to when an iOS `actual` needs Swift.

## How They Fit Together

```
design-ui  ─▶  create-feature   ─▶  verify-ui
                    or                          
                 modify-feature   ─▶  verify-ui
```

Each skill is **independently invocable** — no skill calls another skill. You control the pipeline. The design pipeline is glued together via a single `stitch-project.json` and a `blueprintConsumed` flag per feature. See [[Design-Pipeline]] for the full flow.

## Quick Links

- [[Skills]] — this page
- [[Agents]] — sub-agents spawned by skills
- [[Commands]] — direct slash commands
- [[Design-Pipeline]] — Stitch → Compose → verify
- [[Hooks-and-Guardrails]] — what guards your feature/ files
- [[Workflows]] — end-to-end examples
