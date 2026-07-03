# Health Report

A quick dashboard of spec / tests / review status across all feature modules.

**Usage:**
```bash
/health-report
```

Model: `haiku` (fast).

## What Gets Checked

For every directory matching `feature/*/build.gradle.kts`:

| Check | Description |
|-------|-------------|
| **Spec** | Does `.claude/docs/{feature}/spec.md` exist? |
| **Tests** | How many `*Test.kt` files in `commonTest`? |
| **Review** | Does `.claude/docs/{feature}/review.md` exist? |

## Health Criteria

| Check | ✅ Pass | ⚠️ Warning | ❌ Fail |
|-------|---------|------------|---------|
| Spec | spec.md exists | — | missing |
| Tests | 5+ test files | 1–4 files | 0 files |
| Review | review.md exists | — | missing |

## Example Output

```markdown
## Feature Health Report

| Feature | Spec | Tests | Review | Actions |
|---------|------|-------|--------|---------|
| dashboard | ✅ | ✅ 7 files | ✅ | - |
| profile | ✅ | ⚠️ 2 files | ❌ | /review-feature profile |
| login | ❌ | ❌ 0 files | ❌ | /audit-spec login |

### Summary
- Total: 3 features
- With Spec: 2/3
- With Tests: 2/3
- With Review: 1/3

### Recommended Actions
1. login — Missing spec → /audit-spec login
2. login — No tests → /test-feature login
3. profile — No review → /review-feature profile
```

## After Health Check

```bash
/audit-spec {featurename}      # missing spec
/test-feature {featurename}    # missing/low tests
/review-feature {featurename}  # missing review
/coverage                      # full coverage report
```

## Notes

- Snapshot only — does **not** run tests or reviews.
- Test count is based on `*Test.kt` files in `commonTest`.
- Useful as a `cron`-style sweep, or before sprint planning.
- The report ends with a **"Next step"** footer targeting the biggest gap across all features (most-missing column): run `/clear` to free the context window, then the matching command (`/audit-spec`, `/test-feature`, `/review-feature`, or `/coverage` when everything passes).

---

Back to [[Commands]]
