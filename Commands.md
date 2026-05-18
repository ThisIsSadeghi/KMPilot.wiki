# Commands

Slash commands are single-purpose operations defined under `.claude/commands/`. Unlike skills, they execute immediately — no PRD or approval gate — and unlike sub-agents, you trigger them by name.

**New to commands?** See [[Getting-Started]] for an overview.

## Available Commands

| Command | Purpose | Detail |
|---------|---------|--------|
| `/feature-test {name}` | Generate fixtures + test suites + run + coverage | [[Feature-Test]] |
| `/feature-review {name}` | Architecture + spec compliance review | [[Feature-Review]] |
| `/features-health` | Dashboard of spec / tests / review status across all features | [[Features-Health]] |
| `/audit-spec {name}` / `--compare` | Generate spec from code, or detect drift | [[Audit-Spec]] |
| `/coverage` | Kover HTML report for every feature module | [[Coverage]] |

## Related but defined as Skills (not commands)

These are invoked the same way (`/name`) but are full skill workflows, not slash commands:

| Slash invocation | What it is |
|------------------|------------|
| `/creating-kmp-feature` | Skill — see [[Creating-KMP-Feature]] |
| `/modifying-kmp-feature` | Skill — see [[Modifying-KMP-Feature]] |
| `/ui-designer [name]` | Skill — see [[UI-Designer]] |
| `/verify-ui {name}` | Skill — see [[Verify-UI]] |

## Quick Reference

```bash
# Build / iterate on a feature
/creating-kmp-feature
/modifying-kmp-feature

# Design
/ui-designer myfeature

# Validate
/verify-ui myfeature
/feature-review myfeature
/feature-test myfeature

# Maintenance
/audit-spec myfeature
/audit-spec myfeature --compare
/features-health
/coverage
```

---

Back to [[Home]]
