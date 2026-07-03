# Workflows

End-to-end recipes that combine skills, agents, and commands.

**New to KMPilot?** See [[Getting-Started]] for an introduction to the workflow model.

## Feature Lifecycle

```
┌─────────────────┐   ┌────────────────────┐   ┌─────────────────┐
│  design-ui    │──▶│ create-feature /     │──▶│   verify-ui     │
│  (optional)     │   │ modify-feature      │   │   (optional)    │
└─────────────────┘   └────────────────────┘   └─────────────────┘
                              │
                              ▼
                      ┌────────────────┐
                      │ /test-feature  │
                      │ /review-feature│
                      └────────────────┘
```

Each step is independently invocable; the only coupling between design and implementation is the **blueprint contract** described in [[Design-Pipeline]].

## Available Workflows

### [[Complete-Feature-Creation|Complete Feature Creation]]

PRD → tasks → parallel data/platform/UI agents → integration → spec → cleanup. Use this when starting a new feature from scratch. The agent set follows the feature's Platform Profile (Rule 14).

### [[Feature-Modification|Feature Modification]]

Spec-first modification workflow with a mandatory user-approval gate on the proposed spec diff before any code changes.

## Test Generation

```bash
/test-feature login
```

Spawns the test orchestration described in [[Test-Feature]] and produces these files under the feature's `commonTest` source set:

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
/review-feature login
```

Produces:

- `.claude/docs/login/review.md` — pass/warning/fail summary + per-rule findings
- `.claude/docs/login/fixes.md` — concrete `file:line` fixes you can paste back

See [[Review-Feature]] for the full ruleset.

## UI Design + Verification

```bash
/design-ui myfeature            # Phase 0: project init (one-time) + Phase 1: design
# user approves design in Stitch
/create-feature              # implementation skill auto-detects the blueprint
# or: /modify-feature

/verify-ui myfeature              # HTML ↔ Code token audit + X-components compliance
```

See [[Design-Pipeline]] for what data flows between these.

## Project Health

```bash
/health-report   # snapshot of spec/tests/review presence
/coverage          # Kover reports for every feature
/audit-spec name --compare   # spec ↔ implementation drift
```

---

Back to [[Home]]
