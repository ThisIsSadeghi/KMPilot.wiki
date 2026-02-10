# Getting Started with KMPilot

**Build complete features by just describing them.** This guide shows you how.

---

## Table of Contents

- [What You'll Learn](#what-youll-learn)
- [Understanding "Features" in KMPilot](#understanding-features-in-kmpilot)
- [Claude Code: AI-Powered Development](#claude-code-ai-powered-development-in-your-terminal)
- [Three Tools You Need to Know](#three-tools-you-need-to-know)
  - [Skills → Specialized Workflows](#1-skills--specialized-workflows)
  - [Agents → Specialized AI Workers](#2-agents-sub-agents--specialized-ai-workers)
  - [Commands → Direct Operations](#3-commands--direct-operations)
- [Guardrails](#guardrails)
- [See It In Action](#see-it-in-action)
- [Your First 5 Minutes](#your-first-5-minutes)
- [Write Requests That Work](#write-requests-that-work)
- [The Formula](#the-formula)
- [What You'll See](#what-youll-see)
- [When Things Break](#when-things-break)
- [Why This Works](#why-this-works)
- [What's Next?](#whats-next)

---

## What You'll Learn

In 10 minutes, you'll understand how to:
- Talk to an AI and get working features
- Build data layers, UI screens, and navigation without manual coding
- Turn "Create a book library feature" into production-ready code

Let's dive in.

---

## Understanding "Features" in KMPilot

In KMPilot, a **feature** is a self-contained, isolated module representing a complete piece of functionality in your application. Each feature follows Clean Architecture principles and includes everything needed to work independently.

### Feature Structure

```
feature/{featurename}/
├── data/                    # Data Layer
│   ├── model/              # Network models (@Serializable)
│   ├── remote/             # DataSource (API calls)
│   └── repository/         # Repository (business logic)
│
└── presentation/           # UI Layer
    ├── model/              # UI models (presentation layer)
    ├── viewmodel/          # ViewModels (state management)
    ├── ui/                 # Composable screens
    └── navigation/         # Type-safe navigation routes
```

### Key Characteristics

**Self-Contained**: Each feature is a separate Gradle module with its own build configuration and dependencies.

**Independent**: Features don't depend on other features. They only depend on shared core modules (`:core:common`, `:core:designsystem`, `:core:data`).

**Complete**: Includes all layers—data, domain logic, presentation, and navigation—making it fully functional in isolation.

**Testable**: Full test coverage with unit tests for each layer and integration tests for the complete flow.

### Feature Examples

- **UI-Only Feature**: Settings screen with local state management (no API integration)
- **Standard Feature**: Product catalog with API calls, list screen, detail screen, and navigation
- **Complex Feature**: Authentication system with login, registration, password reset, OAuth support, and token management

This modular architecture ensures your codebase remains organized and maintainable as it grows.

---

## Claude Code: AI-Powered Development in Your Terminal

Claude Code is an agentic coding tool that transforms natural language descriptions into production-ready features.

### Usage

```bash
cd your-project
claude
```

```
> Create a favorites feature with a list screen and empty state
```

Claude generates complete implementations including data models, API integration, UI screens, navigation, tests, and documentation.

### Core Capabilities

**Pattern Recognition**: Analyzes your existing codebase to learn and replicate your architectural patterns, naming conventions, and coding style.

**Autonomous Implementation**: Builds multi-layer features end-to-end—from data models to UI components—without manual scaffolding.

**Continuous Validation**: Compiles and tests generated code to ensure integration compatibility before completion.

| Traditional Development | Claude Code |
|------------------------|-------------|
| Line-by-line coding | Feature-level generation |
| Generic code templates | Project-specific patterns |
| Manual test authoring | Automated test generation |
| Manual dependency wiring | Automatic integration |

**Result**: Code that matches your project's established conventions, not generic AI output.

---

## Three Tools You Need to Know

### 1. Skills → Specialized Workflows

**What are Skills in Claude Code?**

Skills are reusable, specialized capabilities that extend Claude's functionality for specific tasks or workflows. They're designed to be:
- **Domain-specific**: Tailored to particular types of work (feature creation, code review, testing, etc.)
- **Shareable**: Can be distributed across teams and projects
- **Contextual**: Activate automatically based on your request intent
- **Composable**: Can invoke agents and other tools to accomplish complex tasks

Think of skills as expert procedures that know how to orchestrate multiple steps to accomplish a goal. They handle planning, execution, and validation automatically.

**Skills in KMPilot:**

We use skills to automate entire feature development workflows. Here's one example:

**`creating-kmp-feature` Skill**

Activates when you say: `"Create a product catalog feature"`

```
Phase 1: Requirements  → Analyzes request, writes PRD
         ↓ (you review & approve)
Phase 2: Task Planning → Breaks into implementation tasks
         ↓ (you review & approve)
Phase 3: Execution     → Spawns specialized agents in parallel
         ↓
Phase 4: Integration   → Wires everything together, generates docs
```

This skill transforms your natural language request into a complete, tested, integrated feature following your project's architectural patterns.

**→ See [[Skills]] for all available skills and detailed documentation**

---

### 2. Agents (Sub-Agents) → Specialized AI Workers

**What are Sub-Agents in Claude Code?**

Sub-agents are specialized AI instances spawned to handle specific, focused tasks autonomously. They improve context management by:
- **Task Specialization**: Each agent focuses on one domain (data layer, UI, testing, etc.)
- **Parallel Execution**: Multiple agents can work simultaneously on different parts
- **Context Isolation**: Each agent has a focused context, avoiding token bloat
- **Pattern Learning**: Agents analyze existing code to replicate project-specific patterns

Sub-agents are Claude Code's way of delegating work to focused specialists, making complex tasks manageable and efficient.

**Agents in KMPilot:**

Our feature development uses multiple specialized agents working together. Here's one example:

**`data-layer-agent`**

When building a book library feature with API calls:

```
This agent:
✓ Analyzes how existing features handle API calls
✓ Learns your DataSource/Repository patterns
✓ Generates models with @Serializable matching API responses
✓ Creates interface + implementation pairs
✓ Uses Either<T> for error handling (your convention)
✓ Validates everything compiles
✓ Reports completion

You specify WHAT to build.
The agent figures out HOW by learning from your codebase.
```

Multiple agents run in parallel:
- `data-layer-agent` → API integration
- `ui-layer-agent` → Screens and ViewModels
- `integration-agent` → Wires everything together

This parallel execution dramatically speeds up development while maintaining quality and consistency.

**→ See [[Agents]] for all available agents and their specializations**

---

### 3. Commands → Direct Operations

**What are Commands in Claude Code?**

Commands are manual, single-purpose operations you invoke directly using slash notation. Unlike skills (multi-phase) or agents (autonomous), commands:
- **Execute immediately**: No planning or approval phases
- **Single responsibility**: Do one specific thing
- **User-controlled timing**: You decide exactly when they run
- **Utility-focused**: Reports, analysis, maintenance tasks

Commands give you direct control over specific operations when you need precise timing or manual intervention.

**Commands in KMPilot:**

We provide utility commands for testing, review, and project maintenance:

| Command | What It Does |
|---------|--------------|
| `/feature-test login` | Generate comprehensive tests for a feature |
| `/feature-review login` | Review feature against architecture rules |
| `/features-health` | Show health status for all features |
| `/audit-spec login` | Audit or regenerate a feature's spec |
| `/coverage` | Generate test coverage reports |

**Example:**

```
> /feature-test login
```

Executes immediately:
1. Analyzes feature implementation
2. Generates full test suite (DataSource, Repository, ViewModel, UI, Integration)
3. Runs tests and reports coverage

No workflows, no approvals—just direct action when you need it.

**→ See [[Commands]] for all available commands and usage guide**

---

## Guardrails

KMPilot uses Claude Code **hooks** to automatically enforce architecture rules. These run silently in the background — no action needed from you.

### Feature File Protection

If Claude tries to edit feature source files directly (bypassing the skill workflow), the edit is **blocked automatically** with a message:

```
Blocked: Cannot edit feature source files directly.
Use /creating-kmp-feature or /modifying-kmp-feature skill first.
```

This ensures every feature change goes through the proper skill workflow. Test files and `build.gradle.kts` are excluded from this protection.

### Context Preservation

During long conversations, Claude Code compacts earlier messages to free up context. A hook automatically **re-injects the 10 critical architecture rules and 4 integration points** after compaction, so Claude never "forgets" your project's patterns mid-session.

### Configuration

Hooks are defined in `.claude/settings.json` (committed to the repo, shared across the team). The hook scripts live in `.claude/hooks/`. No per-developer setup is required.

---

## See It In Action

Watch what happens when you create a feature:

### You Type:
```
> Create a book library feature with:
> - List screen with search
> - Detail screen
> - API: GET /api/books → returns {id, title, author, coverUrl}
```

### Claude Does:

**Step 1**: Generates Requirements Document
```
Feature: Book Library
Screens:
  - BookListScreen (search, grid view)
  - BookDetailScreen (cover, description)
API:
  - Models: Book, BooksResponse
  - Endpoint: GET /api/books
```
> Review this? (y/n)

**Step 2**: Creates Task List
```
Tasks:
✓ Create Book model
✓ Create BookRemoteDataSource
✓ Create BookRepository
✓ Create BookListViewModel
✓ Create BookListScreen
✓ Wire navigation
```
> Start implementation? (y/n)

**Step 3**: Agents Build (in parallel)
```
data-layer-agent   [████████████] Building API layer
ui-layer-agent     [████████████] Building screens
```

**Step 4**: Integration
```
✓ Gradle configured
✓ Dependency injection registered
✓ Navigation wired
✓ Tests generated
✓ Documentation created
```

**Done.** Working feature. Ready to run.

---

## Your First 5 Minutes

### 1. Start Claude
```bash
cd /path/to/KMPilot
claude
```

### 2. Try This
```
> Create a hello world feature with a screen that displays "Hello, World!"
```

Watch the workflow. See what gets generated.

### 3. Modify It
```
> Add a button that shows a toast message when clicked
```

See how Claude updates existing code.

### 4. Go Bigger
```
> Create a favorites feature where users can save and view items
```

Now you're building real functionality.

---

## Write Requests That Work

### ✅ Good: Specific and Complete
```
> Create a weather feature:
> - GET /api/weather?city={name}
> - Response: {"temp": 72, "condition": "sunny"}
> - Show current weather screen
> - Show 5-day forecast screen
```

**Result**: Exactly what you want.

### ❌ Bad: Vague
```
> Create a weather feature
```

**Result**: Claude guesses what you mean.

---

## The Formula

**For simple features:**
```
Create [feature name] with [what it does]
```

**For features with APIs:**
```
Create [feature name] with:
- [Screen 1]
- [Screen 2]
- API: [METHOD] [endpoint]
- Response: {sample json}
```

**For modifications:**
```
Add [what] to [where] that [does what]
```

---

## What You'll See

### PRD (Product Requirements Document)
The plan. Describes what will be built before any code is written.

### Task Breakdown
Step-by-step implementation plan. Shows which agents will build what.

### Spec (Living Documentation)
Permanent documentation that updates with your code. Always current.

**PRD and Tasks are temporary.** They're planning artifacts.
**Spec is permanent.** It's your feature's documentation.

---

## When Things Break

### Build fails?
```
> Fix the build errors
```

### Feature doesn't work?
```
> The book list isn't loading. Why?
```

### Don't understand an error?
```
> Explain this error: [paste error]
```

**Claude debugs like a teammate.** It investigates, explains, and fixes.

---

## Why This Works

**Traditional approach:**
1. Write models (30 min)
2. Write DataSource (45 min)
3. Write Repository (30 min)
4. Write ViewModel (45 min)
5. Write UI screens (2 hours)
6. Wire navigation (30 min)
7. Write tests (2 hours)
8. Debug integration (1 hour)

**Total: ~7 hours**

**With Claude Code:**
1. Describe feature (2 min)
2. Review plan (2 min)
3. Approve (1 click)
4. Built (5-10 min)

**Total: ~15 minutes**

**Same quality. Same patterns. 28x faster.**

---

## What's Next?

### Learn the Tools
- [[Skills]] → See all skills available in this project
- [[Agents]] → Meet each specialized agent
- [[Commands]] → Discover utility commands

### Understand the Patterns
- [[Project-Requirements]] → Architecture rules Claude follows
- [[Workflows]] → Complete examples

### Start Building

Open your terminal. Run `claude`. Describe a feature.

You're not just using a tool. You're working with an AI team that:
- Understands your codebase
- Learns your patterns
- Builds production-ready features
- Works at the speed of conversation

**Welcome to AI-assisted development.**

---

Back to [[Home]]
