# Feature Modification

Spec-first workflow for changing an existing feature, driven by the `modifying-kmp-feature` skill.

## Input

```
> Add pagination to the product catalog feature
```

## Process Flow

```
Step 1: Parse → featurename = "productcatalog"

Step 2: Spec Check
✓ Loaded: .claude/docs/productcatalog/spec.md
  (if missing → STOP, user must run /audit-spec first)

Step 2.5: Design Artifact Detection
✓ No unconsumed blueprint → normal mode

Step 3: Understand
✓ Read spec sections: Requirements, Architecture, State Management, Navigation

Step 4: Plan
✓ Affected layers: data, ui
✓ Changes: add pagination params to API, update ViewModel, update UI

Step 5: Draft Spec Changes (diff format)
   Section 3.1 Requirements
   + FR-4.1 Pagination (10 items per page, infinite scroll)
   Section 6.2 State
   + currentPage: Int = 0
   + isLoadingMore: Boolean
   ...

Step 6: Review Gate (USER APPROVES)
   [ ] Approve  [ ] Modify  [ ] Reject

Activate hook marker: touch /tmp/.claude-kmpilot-skill-active

Step 7: Implement
✓ ProductCatalogRepository: page parameter added to getProducts
✓ ProductCatalogViewModel: loadMore function added
✓ ProductCatalogScreen: LazyColumn pagination

Step 8: Validate
✓ ./gradlew :feature:productcatalog:assembleAndroidMain
✓ ./gradlew :feature:productcatalog:ktlintFormat

Step 9: Update Specification
✓ Applied APPROVED changes (no regenerate)
✓ Changelog: "2026-05-18 - Added pagination to product catalog"
✓ Version bumped: 1.2.0 → 1.3.0

Remove hook marker: rm -f /tmp/.claude-kmpilot-skill-active

✅ Modification Complete
```

## The Review Gate

The skill **never** writes code until you approve the proposed spec diff:

```markdown
## Spec Change Review: productcatalog

**Requested modification:** "Add pagination..."

### Proposed Spec Updates

| Section | Change Type | Description |
|---------|-------------|-------------|
| 3.1 Requirements | Addition | Added FR-4.1 for pagination |
| 6.2 State | Modification | Added currentPage, isLoadingMore |
| 7.1 Test Scenarios | Addition | Pagination scenarios |

### Proposed Changelog Entry
- 2026-05-18 - Added pagination to product catalog

**Please review:**
- [ ] Approve
- [ ] Modify
- [ ] Reject
```

This gate prevents scope creep, maintains spec authority, and means failed implementations don't leave a half-updated spec.

## Spec Changelog Entry

```markdown
## Last Updated

2026-05-18 - Added pagination to product catalog
- ProductCatalogRepository: page parameter on getProducts
- ProductCatalogViewModel: loadMore function for pagination
- ProductCatalogScreen: LazyColumn pagination

2026-05-15 - Initial implementation
- Created product catalog with search and filters
```

Version-bump policy:

- **Patch** (X.Y.Z+1) — bug fix, no API change
- **Minor** (X.Y+1.0) — new functionality, backward-compatible

## Design-Aware Variant

If a Stitch design blueprint exists with `blueprintConsumed: false`:

```
Step 2.5: ✓ Blueprint detected → design-aware mode

Step 4 (plan):
  + XTheme update from blueprint Color Audit
  + X-Component Constraint Check
  + Component Tree from blueprint

Step 7 (implement):
  1. XTheme update — add missing roles to BOTH schemes
  2. X-Component Constraint Check
  3. Component implementation
  4. Post-Implementation Checklist

Step 9: blueprintConsumed set to true in stitch-project.json
```

See [[Design-Pipeline]].

## See Also

- [[Modifying-KMP-Feature]] — full skill detail
- [[Audit-Spec]] — generate a spec for features that don't have one
- [[Verify-UI]] — audit after a design-aware modification

---

Back to [[Workflows]]
