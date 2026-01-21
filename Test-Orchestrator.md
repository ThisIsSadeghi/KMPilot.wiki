# Test Orchestrator Agent

Coordinates test generation across all layers.

**Manual Invocation:**
```bash
> Use test-orchestrator agent to generate complete test suite for the login feature
```

## What it does

1. Analyzes feature implementation
2. Loads spec.md (if exists) to extract test scenarios
3. Extracts models, DataSource, Repository, ViewModel, Screens
4. Spawns 6 specialized test agents in parallel
5. Passes spec scenarios to ViewModel/UI agents for targeted tests
6. Reports spec coverage in final summary

## Spawns

- `test-fixtures` - Generate model fixtures
- `test-datasource` - Generate DataSource tests
- `test-repository` - Generate Repository tests
- `test-viewmodel` - Generate ViewModel tests
- `test-ui` - Generate UI tests
- `test-integration` - Generate E2E tests

---

Back to [[Agents]]
