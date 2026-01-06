# Feature Modification

Spec-first feature modification workflow using KMPilot skills and agents.

## Input

```bash
> Add pagination to the product list feature
```

## Process Flow

```
Phase 0: Context Discovery
✓ Detected project structure

Phase 1: Load Specification
✓ Loaded: .claude/docs/productcatalog/spec/productcatalog.md

Phase 2: Plan Changes
✓ Affected layers: data, ui
✓ Changes: Add pagination to API, update ViewModel, update UI

Phase 3: Implement
✓ Modified ProductRepository (add page parameter)
✓ Modified ProductListViewModel (add loadMore function)
✓ Modified ProductListScreen (add LazyColumn pagination)

Phase 4: Validate
✓ Build passed
✓ Ktlint formatted

Phase 5: Update Spec
✓ Regenerated spec with changelog
✓ Added: "2025-01-05 - Added pagination to product list"

✅ Modification Complete!
```

## Spec Changelog Entry

```markdown
## Last Updated

2025-01-05 - Added pagination to product list
- ProductRepository: Added page parameter to getProducts
- ProductListViewModel: Added loadMore function for pagination
- ProductListScreen: Replaced Column with LazyColumn for pagination

2025-01-03 - Initial implementation
- Created product list with search and filters
```

---

Back to [[Workflows]]
