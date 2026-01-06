## Troubleshooting

### Build Errors After Feature Generation

Check the 4 integration points:

1. **settings.gradle.kts**
   ```
   include(":feature:yourfeature")
   ```

2. **composeApp/build.gradle.kts**
   ```
   implementation(projects.feature.yourfeature)
   ```

3. **initKoin.kt**
   ```
   modules(YourFeatureModule().module)
   ```

4. **BaseAppNavHost.kt**
   ```
   composable<YourFeatureRoute> { YourFeatureScreen() }
   ```

### Package Prefix Not Detected

Create at least one feature with namespace:
```
android {
    namespace = "com.yourpackage.featurename"
}
```

### Spec Not Found for Modification

Generate it first:
```
/generate-spec yourfeature
```

### More Information

For more details, see:
- .claude/skills/ - Skill implementation details
- .claude/agents/ - Agent specifications
- CLAUDE.md - Architecture rules and conventions