# Workflows

End-to-end recipes that combine skills, agents, and commands.

**New to KMPilot?** See [[Getting-Started]] for an introduction to the workflow model.

## Feature Lifecycle

```
┌─────────────────┐   ┌────────────────────┐   ┌─────────────────┐
│  ui-designer    │──▶│ creating-kmp /     │──▶│   verify-ui     │
│  (optional)     │   │ modifying-kmp      │   │   (optional)    │
└─────────────────┘   └────────────────────┘   └─────────────────┘
                              │
                              ▼
                      ┌────────────────┐
                      │ /feature-test  │
                      │ /feature-review│
                      └────────────────┘
```

Each step is independently invocable; the only coupling between design and implementation is the **blueprint contract** described in [[Design-Pipeline]].

## Available Workflows

### [[Complete-Feature-Creation|Complete Feature Creation]]

PRD → tasks → parallel data/UI agents → integration → spec → cleanup. Use this when starting a new feature from scratch.

### [[Feature-Modification|Feature Modification]]

Spec-first modification workflow with a mandatory user-approval gate on the proposed spec diff before any code changes.

## Test Generation

```bash
/feature-test login
```

Spawns the test orchestration described in [[Feature-Test]] and produces these files under the feature's `commonTest` source set:

```
feature/login/src/commonTest/kotlin/{pkg}/login/
├── fixtures/
│   ├── LoginFixtures.kt
│   └── LoginUiFixtures.kt
├── data/
│   ├── datasource/LoginRemoteDataSourceTest.kt
│   └── LoginRepositoryImplTest.kt
├── presentation/
│   ├── LoginViewModelTest.kt
│   └── ui/LoginScreenTest.kt   # targets LoginScreenRoot
└── integration/
    └── LoginIntegrationTest.kt
```

Tests run on the `desktopTest` target; UI tests target the `ScreenRoot` composable, not the ViewModel-wrapping `Screen`.

## Code Review

```bash
/feature-review login
```

Produces:

- `.claude/docs/login/review.md` — pass/warning/fail summary + per-rule findings
- `.claude/docs/login/fixes.md` — concrete `file:line` fixes you can paste back

See [[Feature-Review]] for the full ruleset.

## UI Design + Verification

```bash
/ui-designer myfeature            # Phase 0: project init (one-time) + Phase 1: design
# user approves design in Stitch
/creating-kmp-feature              # implementation skill auto-detects the blueprint
# or: /modifying-kmp-feature

/verify-ui myfeature              # HTML ↔ Code token audit + X-components compliance
```

See [[Design-Pipeline]] for what data flows between these.

## Project Health

```bash
/features-health   # snapshot of spec/tests/review presence
/coverage          # Kover reports for every feature
/audit-spec name --compare   # spec ↔ implementation drift
```

---

Back to [[Home]]
