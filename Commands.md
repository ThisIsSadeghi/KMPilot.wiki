# Commands

Slash commands are single-purpose operations defined under `.claude/commands/`. Unlike skills, they execute immediately — no PRD or approval gate — and unlike sub-agents, you trigger them by name.

**New to commands?** See [[Getting-Started]] for an overview.

## Available Commands

| Command | Purpose | Detail |
|---------|---------|--------|
| `/test-feature {name}` | Generate fixtures + test suites + run + coverage | [[Test-Feature]] |
| `/review-feature {name}` | Architecture + spec compliance review | [[Review-Feature]] |
| `/health-report` | Dashboard of spec / tests / review status across all features | [[Health-Report]] |
| `/audit-spec {name}` / `--compare` | Generate spec from code, or detect drift | [[Audit-Spec]] |
| `/coverage` | Kover HTML report for every feature module | [[Coverage]] |

## Related but defined as Skills (not commands)

These are invoked the same way (`/name`) but are full skill workflows, not slash commands:

| Slash invocation | What it is |
|------------------|------------|
| `/create-feature` | Skill — see [[Create-Feature]] |
| `/modify-feature` | Skill — see [[Modify-Feature]] |
| `/design-ui [name]` | Skill — see [[Design-UI]] |
| `/verify-ui {name}` | Skill — see [[Verify-UI]] |

## Quick Reference

```bash
# Build / iterate on a feature
/create-feature
/modify-feature

# Design
/design-ui myfeature

# Validate
/verify-ui myfeature
/review-feature myfeature
/test-feature myfeature

# Maintenance
/audit-spec myfeature
/audit-spec myfeature --compare
/health-report
/coverage
```

---

Back to [[Home]]
