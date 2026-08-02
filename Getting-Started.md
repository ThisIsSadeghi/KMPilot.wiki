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

A **feature** is a self-contained, isolated module with its own data, presentation, and DI layers. The reference example is `dashboard`; other features (`assetdetail`, `profile`, `receive`, `send`, `swap`) ship in the project for reference.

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
    └── {Feature}Modules.kt       # val {featurename}Module (idiomatic Koin)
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
| `create-feature` | Build a new feature end-to-end |
| `modify-feature` | Change an existing feature (spec-first review gate) |
| `design-ui` | Design in Stitch, produce a Compose Implementation Blueprint |
| `verify-ui` | Audit the implementation against the Stitch design |
| `using-design-system` | Auto-activated — enforces X-components in feature UI code |
| `bridge-swift` | Bridge Swift to KMP for iOS-only APIs |

You **don't** chain skills with code — each skill is independently invocable. The user controls the pipeline.

→ See [[Skills]] for details.

### 2. Sub-Agents → specialists

Each skill spawns focused agents with their own context:

```
create-feature
   ├── data-layer          ┐
   ├── platform            ┤ run in parallel (set picked by
   ├── ui-layer            ┘ the feature's Platform Profile)
   └── integrator          (last)

/test-feature
   ├── test-fixtures             (first)
   ├── test-datasource           ┐ parallel
   ├── test-repository           ┘
   ├── test-viewmodel            ┐ parallel
   ├── test-ui                   ┤
   └── test-integration          ┘

/review-feature
   └── code-reviewer
```

→ See [[Agents]].

### 3. Commands → direct utilities

```bash
/test-feature login            # generate fixtures + tests + coverage
/review-feature dashboard      # 14 rules + 4 integration points + spec
/health-report               # snapshot of spec/tests/review per feature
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
| `reinject-on-compact.sh` | Re-injects the 14 rules + 4 integration points after context compaction |

So when you see:

```
Blocked: Cannot edit feature source files directly.
Use /create-feature or /modify-feature skill first.
```

…that's the system working. Run the skill.

→ See [[Hooks-and-Guardrails]].

---

## The Design Pipeline

```
┌────────────────┐   ┌──────────────────────┐   ┌─────────────┐
│  design-ui   │──▶│ create-feature /       │──▶│  verify-ui  │
│  (Stitch)      │   │ modify-feature        │   │             │
│  → blueprint   │   │ (design-aware mode)  │   │ HTML ↔ Code │
└────────────────┘   └──────────────────────┘   └─────────────┘
        │                       │                      │
        ▼                       ▼                      ▼
   stitch-project.json   blueprintConsumed=true  features.*.verification
```

The `design-ui` skill produces a **Compose Implementation Blueprint**. The implementation skills auto-detect it (Design Artifact Detection) and enter **design-aware mode** — updating `XTheme`, applying X-component constraint checks, and walking the blueprint's Post-Implementation Checklist. Then `verify-ui` audits the result against the persisted Stitch HTML.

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
data-layer    [████████████] Building API layer
ui-layer      [████████████] Building screens
integrator              [████████████] Wiring DI + nav + spec
```

**Phase 5** — Removes PRD/tasks (ephemeral), keeps `spec.md`, removes hook marker.

**Done.** Working feature, ready to navigate to.

---

## Two ways in

| You have | Entry point |
|---|---|
| Nothing yet — a new KMP app | `install.sh` — see the [README Quick Start](https://github.com/ThisIsSadeghi/KMPilot#quick-start) |
| A Kotlin Multiplatform app already | `install.sh --adopt`, run from your repo's root — see [ADOPTING.md](https://github.com/ThisIsSadeghi/KMPilot/blob/main/ADOPTING.md) |

Adopt mode vendors `core/common`, `core/data` and `core/designsystem` into your existing repo renamed to your own package, wires them in, and installs `.claude/` — after which everything in this guide works the same way it does in a generated project. It never edits your Kotlin, never touches your version catalog, and refuses rather than guessing when your project's shape is one it cannot handle safely.

---

## Your First 5 Minutes

```bash
cd /path/to/KMPilot
claude

> Create a hello world feature with a screen that displays "Hello, World!"

# Watch the workflow. Approve the PRD. Approve the tasks. See it build.

> Add a button that shows a toast message when clicked

# Modifying-kmp-feature kicks in — review the spec diff before approving.

> /test-feature helloworld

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
| Write tests | ~2h | `/test-feature` |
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
