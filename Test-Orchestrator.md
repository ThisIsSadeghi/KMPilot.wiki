# Test Orchestrator Agent

Coordinates test generation across all layers.

**Manual Invocation:**
```bash
> Use test-orchestrator agent to generate complete test suite for the login feature
```

## What it does

1. Analyzes feature implementation
2. Extracts models, DataSource, Repository, ViewModel, Screens
3. Spawns 6 specialized test agents in parallel
4. Ensures test consistency

## Spawns

- `test-fixtures` - Generate model fixtures
- `test-datasource` - Generate DataSource tests
- `test-repository` - Generate Repository tests
- `test-viewmodel` - Generate ViewModel tests
- `test-ui` - Generate UI tests
- `test-integration` - Generate E2E tests

---

Back to [[Agents]]
