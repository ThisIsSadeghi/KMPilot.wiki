# Testing Agents

Specialized agents for generating comprehensive test suites.

## Overview

Testing Agents are spawned by the [[Feature-Test|/feature-test]] command to provide full coverage across all layers:

- **test-fixtures** - Generate model fixtures with sensible defaults
- **test-datasource** - Generate DataSource tests with MockEngine
- **test-repository** - Generate Repository tests with Mokkery
- **test-viewmodel** - Generate ViewModel tests with Turbine
- **test-ui** - Generate Compose UI tests
- **test-integration** - Generate E2E integration tests

## Invocation

Use the `/feature-test` command:

```bash
/feature-test login
```

See [[Feature-Test]] for full orchestration details.

## Test Pyramid

```
        ┌──────────┐
        │ E2E      │  test-integration
        ├──────────┤
        │  UI      │  test-ui
        ├──────────┤
        │ViewModel│  test-viewmodel
        ├──────────┤
        │Repository│  test-repository
        ├──────────┤
        │DataSource│  test-datasource
        └──────────┘
        Fixtures   ← test-fixtures (shared)
```

## Agents

### [[Test-Fixtures]]

Generates reusable test data builders with sensible defaults.

**Creates:**
```kotlin
object LoginFixtures {
    fun loginRequest(...)
    fun loginResponse(...)
    fun user(...)
}
```

### [[Test-DataSource]]

Generates DataSource layer tests using MockEngine.

**Tests:**
- HTTP response handling
- Error scenarios
- Status codes
- JSON serialization

### [[Test-Repository]]

Generates Repository layer tests using Mokkery mocking.

**Tests:**
- DataSource delegation
- Error propagation
- Data transformation
- Cache behavior

### [[Test-ViewModel]]

Generates ViewModel tests using Turbine for Flow testing.

**Tests:**
- State transitions
- Event handling
- Side effects
- Loading states

### [[Test-UI]]

Generates Compose UI tests.

**Tests:**
- Component rendering
- User interactions
- State display
- Navigation events

### [[Test-Integration]]

Generates end-to-end integration tests (MockEngine → ViewModel).

**Tests:**
- Full flow from API to UI state
- Real repository/datasource integration
- Error handling across layers

---

Back to [[Agents]]
