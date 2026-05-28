# Getting Started with KMPilot

**Build complete features by describing them.** This guide shows you how to talk to Claude Code in KMPilot, what gets generated, and how the design pipeline and guardrails fit together.

---

## Table of Contents

- [What You'll Learn](#what-youll-learn)
- [Features in KMPilot](#features-in-kmpilot)
- [Claude Code: AI-Powered Development](#claude-code-ai-powered-development)
- [Four Tools You Need to Know](#four-tools-you-need-to-know)
  - [Skills → workflows](#1-skills--workflows)
  - [Sub-Agents → specialists](#2-sub-agents--specialists)
  - [Commands → direct utilities](#3-commands--direct-utilities)
  - [Hooks → silent guardrails](#4-hooks--silent-guardrails)
- [The Design Pipeline](#the-design-pipeline)
- [See It In Action](#see-it-in-action)
- [Your First 5 Minutes](#your-first-5-minutes)
- [Write Requests That Work](#write-requests-that-work)
- [When Things Break](#when-things-break)
- [Why This Works](#why-this-works)
- [What's Next?](#whats-next)

---

## What You'll Learn

In about 15 minutes you'll understand:

- How to ask Claude Code for a feature and get one that compiles
- The 4 things to know in this project: **skills**, **sub-agents**, **commands**, **hooks**
- How design, implementation, and verification stay in sync via the **blueprint contract**
- Why direct edits to `feature/` files are blocked — and how to do them properly

---

## Features in KMPilot

A **feature** is a self-contained, isolated module with its own data, presentation, and DI layers. The example feature in the repo today is `dashboard`. Other features (`receive`, `send`) ship in the project for reference.

```
feature/{featurename}/
├── data/                    # Data layer
│   ├── model/              # @Serializable DTOs
│   ├── remote/             # Ktor Resources
│   ├── datasource/         # Interface + Impl
│   └── repository/         # Interface + Impl
├── presentation/           # UI layer
│   ├── {Feature}UiModel.kt
│   ├── {Feature}ViewModel.kt
│   ├── ui/
│   │   ├── {Feature}Screen.kt    # Screen + ScreenRoot + state routing
│   │   └── components/           # self-contained UI units
│   └── navigation/
└── di/
    └── {Feature}Modules.kt       # object : BaseFeature
```

### Characteristics

- **Self-contained** — a Gradle module with its own deps.
- **Independent** — only depends on `:core:common`, `:core:designsystem`, and (optionally) `:core:data`.
- **Complete** — data, presentation, navigation, DI — works in isolation.
- **Testable** — `commonTest` has fixtures, datasource, repository, viewmodel, UI, and integration tests; UI tests target `ScreenRoot`.

See [[Project-Requirements]] for the full rules.

---

## Claude Code: AI-Powered Development

```bash
cd /Users/you/path/to/KMPilot
claude
```

```
> Create a favorites feature with a list screen and empty state
```

Claude generates complete implementations: data models, API integration, UI screens, navigation, DI, tests, and documentation.

| Traditional | KMPilot + Claude Code |
|-------------|----------------------|
| Line-by-line coding | Feature-level generation |
| Generic templates | Project-specific patterns (auto-detected) |
| Manual test authoring | Automated test generation |
| Manual dependency wiring | Automatic integration (4 points) |
| Mental "don't forget X" | Hook-enforced guardrails |

---

## Four Tools You Need to Know

### 1. Skills → workflows

Multi-phase orchestrators. They handle planning, approval gates, execution, and validation.

The skills in this project:

| Skill | Purpose |
|-------|---------|
| `creating-kmp-feature` | Build a new feature end-to-end |
| `modifying-kmp-feature` | Change an existing feature (spec-first review gate) |
| `ui-designer` | Design in Stitch, produce a Compose Implementation Blueprint |
| `verify-ui` | Audit the implementation against the Stitch design |
| `using-design-system` | Auto-activated — enforces X-components in feature UI code |
| `bridging-swift-kotlin` | Bridge Swift to KMP for iOS-only APIs |

You **don't** chain skills with code — each skill is independently invocable. The user controls the pipeline.

→ See [[Skills]] for details.

### 2. Sub-Agents → specialists

Each skill spawns focused agents with their own context:

```
creating-kmp-feature
   ├── data-layer-agent          ┐ run in parallel
   ├── ui-layer-agent            ┘
   └── integration-agent         (after data + UI)

/feature-test
   ├── test-fixtures             (first)
   ├── test-datasource           ┐ parallel
   ├── test-repository           ┘
   ├── test-viewmodel            ┐ parallel
   ├── test-ui                   ┤
   └── test-integration          ┘

/feature-review
   └── code-reviewer
```

→ See [[Agents]].

### 3. Commands → direct utilities

```bash
/feature-test login            # generate fixtures + tests + coverage
/feature-review dashboard      # 11 rules + 4 integration points + spec
/features-health               # snapshot of spec/tests/review per feature
/audit-spec login              # generate spec from code
/audit-spec login --compare    # detect drift
/coverage                      # Kover reports for every feature
```

→ See [[Commands]].

### 4. Hooks → silent guardrails

Two hooks ship in `.claude/hooks/`:

| Hook | What it does |
|------|--------------|
| `protect-feature-files.sh` | Blocks direct `Edit`/`Write` on `feature/` source unless a skill is active |
| `reinject-on-compact.sh` | Re-injects the 10 rules + 4 integration points after context compaction |

So when you see:

```
Blocked: Cannot edit feature source files directly.
Use /creating-kmp-feature or /modifying-kmp-feature skill first.
```

…that's the system working. Run the skill.

→ See [[Hooks-and-Guardrails]].

---

## The Design Pipeline

```
┌────────────────┐   ┌──────────────────────┐   ┌─────────────┐
│  ui-designer   │──▶│ creating-kmp /       │──▶│  verify-ui  │
│  (Stitch)      │   │ modifying-kmp        │   │             │
│  → blueprint   │   │ (design-aware mode)  │   │ HTML ↔ Code │
└────────────────┘   └──────────────────────┘   └─────────────┘
        │                       │                      │
        ▼                       ▼                      ▼
   stitch-project.json   blueprintConsumed=true  features.*.verification
```

The `ui-designer` skill produces a **Compose Implementation Blueprint**. The implementation skills auto-detect it (Design Artifact Detection) and enter **design-aware mode** — updating `XTheme`, applying X-component constraint checks, and walking the blueprint's Post-Implementation Checklist. Then `verify-ui` audits the result against the persisted Stitch HTML.

Each skill is independently invocable; the only glue is the **blueprint contract** (`blueprintConsumed` flag).

→ See [[Design-Pipeline]].

---

## See It In Action

### You type:
```
> Create a book library feature with:
> - List screen with search
> - Detail screen
> - API: GET /api/books → returns {id, title, author, coverUrl}
```

### Claude does:

**Phase 0** — Detects `PKG_PREFIX`, `INIT_KOIN_PATH`, `NAV_HOST_PATH` from the existing repo.

**Phase 1** — Design Artifact Detection: no Stitch blueprint for `booklibrary` → normal mode.

**Phase 2** — Writes `.claude/docs/booklibrary/prd.md`.
*→ user approval required*

**Phase 3** — Writes `.claude/docs/booklibrary/tasks.md`.
*→ user approval required*

**Phase 4** — Activates the hook marker, spawns three agents in parallel:

```
data-layer-agent    [████████████] Building API layer
ui-layer-agent      [████████████] Building screens
integration-agent              [████████████] Wiring DI + nav + spec
```

**Phase 5** — Removes PRD/tasks (ephemeral), keeps `spec.md`, removes hook marker.

**Done.** Working feature, ready to navigate to.

---

## Your First 5 Minutes

```bash
cd /path/to/KMPilot
claude

> Create a hello world feature with a screen that displays "Hello, World!"

# Watch the workflow. Approve the PRD. Approve the tasks. See it build.

> Add a button that shows a toast message when clicked

# Modifying-kmp-feature kicks in — review the spec diff before approving.

> /feature-test helloworld

# Tests get generated, run, and Kover coverage opens in your browser.
```

---

## Write Requests That Work

### ✅ Specific
```
> Create a weather feature:
> - GET /api/weather?city={name}
> - Response: {"temp": 72, "condition": "sunny"}
> - Show current weather screen
> - Show 5-day forecast screen
```

### ❌ Vague
```
> Create a weather feature
```
Claude has to guess everything.

### Formulas

```
Create {feature name} with {what it does}

Create {feature name} with:
- {Screen 1}
- {Screen 2}
- API: {METHOD} {endpoint}
- Response: {sample json}

Add {what} to {where} that {does what}
```

---

## When Things Break

```
> Fix the build errors
> The book list isn't loading. Why?
> Explain this error: [paste]
```

Claude debugs like a teammate.

---

## Why This Works

| Step | Traditional | KMPilot |
|------|-------------|---------|
| Plan & write models | ~30 min | included |
| Write DataSource | ~45 min | included |
| Write Repository | ~30 min | included |
| Write ViewModel | ~45 min | included |
| Write UI screens | ~2h | included |
| Wire navigation | ~30 min | included |
| Write tests | ~2h | `/feature-test` |
| Debug integration | ~1h | hook-enforced |
| **Total** | **~7h** | **~15 min** |

Same patterns, same quality. The hooks make sure the rules don't drift over time.

---

## What's Next?

### Learn the tools
- [[Skills]] — all available skills
- [[Agents]] — every sub-agent
- [[Commands]] — every slash command
- [[Hooks-and-Guardrails]] — the guardrails ship with the repo
- [[Design-Pipeline]] — Stitch → Compose → audit

### Understand the patterns
- [[Project-Requirements]] — architecture rules Claude follows
- [[Workflows]] — full end-to-end examples

### Start building

```bash
claude
> Create a hello world feature
```

Welcome to AI-assisted development on KMP.

---

Back to [[Home]]
