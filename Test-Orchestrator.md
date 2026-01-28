# Test Orchestrator Agent

Surgical coordinator that pre-calculates contexts and spawns lean "worker" agents.

**Invoked via:** `/feature-test {featurename}` command

```bash
/feature-test login
```

## What It Does

1. **Context Pre-Computation** - Analyzes feature implementation once, extracts all needed context
2. **Spec Loading** - Loads `.claude/docs/{feature}/spec.md` if exists
3. **Worker Spawning** - Spawns 6 specialized test agents with pre-computed context
4. **Test Execution** - Runs tests and generates Kover coverage report
5. **Summary** - Reports test counts and spec coverage

## Pre-Computed Context (Workers Receive)

Each worker agent receives a focused context package:
- Feature name and package prefix
- Class names (DataSource, Repository, ViewModel, Screen)
- Method signatures with types
- Fixtures location
- Spec scenarios (if spec exists)

**Workers do NOT re-read source files** - they use the pre-computed context.

## Spawned Agents

| Agent | What It Generates | Dependencies |
|-------|------------------|--------------|
| `test-fixtures` | `{Feature}Fixtures.kt` + `{Feature}UiFixtures.kt` | None (runs first) |
| `test-datasource` | `{Feature}RemoteDataSourceTest.kt` | Fixtures |
| `test-repository` | `{Feature}RepositoryImplTest.kt` | Fixtures |
| `test-viewmodel` | `{Feature}ViewModelTest.kt` | Fixtures |
| `test-ui` | `{Feature}ScreenTest.kt` (targets ScreenRoot) | UiFixtures |
| `test-integration` | `{Feature}IntegrationTest.kt` | Fixtures |

## Execution Phases

```
Phase 1: Fixtures
    └── test-fixtures (must complete first - others depend on it)
         ↓
Phase 2: Unit Tests (parallel)
    ├── test-datasource
    └── test-repository
         ↓
Phase 3: Higher-Level Tests (parallel)
    ├── test-viewmodel
    ├── test-ui
    └── test-integration
         ↓
Phase 4: Validation
    └── Run all tests + Generate Kover coverage
```

## ErrorConst Pattern

All test agents follow standardized error handling:
- Use `ErrorConst` from fixtures for consistent error types
- `ErrorConst.NoNetwork`, `ErrorConst.Unauthorized`, `ErrorConst.ServerUnknownError`
- JSON error responses use `NetworkErrorModel` format: `{"detail": "...", "code": ...}`

## Spec-Aware Testing

If `.claude/docs/{feature}/spec.md` exists:
- Extracts FR-X.Y requirement scenarios
- Passes to ViewModel/UI agents for targeted test generation
- Maps test methods to spec requirements
- Reports spec coverage percentage in final summary

## Output

```
Test Generation Complete: login

Generated:
- LoginFixtures.kt (12 factories, 5 error constants)
- LoginUiFixtures.kt (8 UI state factories)
- LoginRemoteDataSourceTest.kt (18 tests)
- LoginRepositoryImplTest.kt (12 tests)
- LoginViewModelTest.kt (15 tests)
- LoginScreenTest.kt (10 tests)
- LoginIntegrationTest.kt (8 tests)

Total: 63 tests

Spec Coverage: 94% (17/18 scenarios covered)

Run: ./gradlew :feature:login:desktopTest
```

---

See also: [[/feature-test command|feature-test]] | [[Testing Agents]]

Back to [[Agents]]
