# KMPilot - AI Tools Reference

Comprehensive reference for the AI-powered Kotlin Multiplatform development toolkit in KMPilot.

## Table of Contents

- [Overview](#overview)
- [Getting Started](#getting-started)
- [[Skills]]
- [[Agents]]
- [[Commands]]
- [[Design-Pipeline]]
- [[Hooks-and-Guardrails]]
- [[Workflows]]
- [[Project-Requirements]]

---

## Overview

KMPilot uses Claude Code with specialized **skills**, **sub-agents**, **slash commands**, and **hooks** to automate feature development under Clean Architecture and a Specification-Driven Development (SDD) workflow.

**Key Capabilities:**

- **Spec-first development** — every feature has a living `spec.md`; the spec is updated *before* code is changed.
- **Design pipeline** — `design-ui` produces a Stitch design + Compose blueprint, implementation skills auto-detect it and enter design-aware mode, `verify-ui` audits the result.
- **Zero-config context discovery** — package prefix, Koin init path and NavHost path are detected from the existing code.
- **Clean Architecture enforcement** — 14 critical rules + 4 integration points are validated automatically.
- **Hook-based guardrails** — direct edits to `feature/` files are blocked unless an implementation skill is active; architecture rules are re-injected after context compaction.
- **Platform capabilities & native views** — device APIs (GPS, camera, biometrics) and native views (maps, WebView) are handled inside the implementation skills (Rule 14), with an iOS-Swift bridge leg (`bridge-swift`) when a Swift SDK is needed.
- **Parallel agent execution** — data, platform, UI, and integration layers are built concurrently when possible.
- **Comprehensive test generation** — fixtures, datasource, repository, viewmodel, UI, and end-to-end integration tests with Kover coverage.

---

## What's Available

| Type | What it is | Examples |
|------|------------|----------|
| **Skills** | Multi-phase workflows that orchestrate work | `create-feature`, `modify-feature`, `design-ui`, `verify-ui`, `using-design-system`, `bridge-swift` |
| **Agents** | Focused specialists spawned by skills/commands | data-layer, platform, ui-layer, integrator, code-reviewer, 6 test agents |
| **Commands** | Direct slash-command utilities | `/test-feature`, `/review-feature`, `/health-report`, `/audit-spec`, `/coverage` |
| **Hooks** | Silent guardrails on tool calls and sessions | `protect-feature-files.sh`, `reinject-on-compact.sh` |

---

## Getting Started

New to AI-assisted development or KMPilot? Start here:

**[[Getting-Started]]** — Learn what "features" are in this project, understand how Claude Code skills, agents, commands, and hooks fit together, and watch a feature get built end-to-end.

---

## Next Steps

- **New users**: read [[Getting-Started]] first.
- **Building a feature**: see [[Create-Feature]] (or [[Modify-Feature]] for changes).
- **Designing UI first**: see [[Design-Pipeline]] for the `design-ui` → implementation → `verify-ui` flow.
- **Reference**: [[Skills]] · [[Agents]] · [[Commands]] · [[Hooks-and-Guardrails]] · [[Project-Requirements]] · [[Workflows]]
