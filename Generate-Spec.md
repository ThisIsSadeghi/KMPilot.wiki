# Generate Spec

Generates living documentation from an existing feature implementation.

**Usage:**
```bash
/generate-spec login
```

## What it does

1. Analyzes feature implementation in `feature/login/`
2. Extracts models, API contracts, state management, navigation
3. Generates comprehensive specification
4. Saves to `.claude/docs/login/spec/login.md`

## Output Includes

- Feature overview and requirements
- Architecture decisions
- Data models with field descriptions
- API endpoints and contracts
- State management patterns
- Navigation routes and callbacks
- Implementation details

## Example Output

```markdown
# Login Feature Specification

## Overview
User authentication feature with email/password login.

## Data Models
- LoginRequest: email (String), password (String)
- LoginResponse: token (String), user (User)

## API Endpoints
- POST /auth/login → Either<LoginResponse>

## State Management
- LoginUiState: Uninitialized | Loading | Success | Failed

## Navigation
- LoginRoute → onLoginSuccess: () -> Unit
```

## When to use

- After manually creating a feature (to generate docs)
- When specs are missing for existing features
- To document legacy features

---

Back to [[Commands]]
