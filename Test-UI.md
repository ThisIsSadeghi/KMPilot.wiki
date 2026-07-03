# Test UI Agent

Generates Compose UI tests using `runComposeUiTest`. Tests run on the `desktopTest` target.

**Spawned by:** [[Test-Feature]] · **Model:** sonnet · **Color:** yellow
**Output path:**

```
feature/{name}/src/commonTest/kotlin/{pkg}/{name}/presentation/ui/{Feature}ScreenTest.kt
```

> UI tests now live in **`commonTest`** (with `compose.desktop.currentOs` added to `desktopTest` deps). The previous `androidTest` location is gone.

## Key Concept: ScreenRoot Pattern

| Composable | Tested? |
|------------|---------|
| `{Feature}Screen` | NO — it's a ViewModel wrapper |
| `{Feature}ScreenRoot` | YES — ViewModel-independent, takes `uiModel: {Feature}UiModel` + callbacks |

```kotlin
// NOT TESTED
@Composable fun DashboardScreen(viewModel: DashboardViewModel, ...) { ... }

// THIS IS TESTED
@Composable fun DashboardScreenRoot(uiModel: DashboardUiModel, onRetry: () -> Unit, ...) { ... }
```

## What It Tests

| Group | Cases |
|-------|-------|
| **State rendering** | Uninitialized initial, Loading indicator, Success content, Empty placeholder, all error variants |
| **Callbacks** | Back, Retry, Item click with entity, primary action, delete, submit |
| **Text input** | Accepts input, `onChange` fires, submit disabled empty/invalid, enabled when valid |
| **Dialogs** | Appears when `showDialog=true`, shows entity data, confirm/dismiss callbacks, loading indicator when `isActionInProgress` |
| **Accessibility** | Loading content description, button labels, "Back" description |

## Skeleton

```kotlin
@OptIn(ExperimentalTestApi::class)
class DashboardScreenTest {

    @Test
    fun `shows loading indicator when state is Loading`() = runComposeUiTest {
        setContent {
            MaterialTheme {
                DashboardScreenRoot(
                    uiModel = DashboardUiFixtures.createLoadingState(),
                    onBackClick = {},
                    onRetry = {},
                )
            }
        }
        onNodeWithText("Loading").assertExists()
    }

    @Test
    fun `shows content when state is Success`() = runComposeUiTest {
        val entities = DashboardFixtures.createDashboardList(3)
        setContent {
            MaterialTheme {
                DashboardScreenRoot(
                    uiModel = DashboardUiFixtures.createSuccessState(entities),
                    onBackClick = {},
                    onRetry = {},
                )
            }
        }
        onAllNodesWithText(entities[0].name).onFirst().assertIsDisplayed()
    }

    @Test
    fun `shows network error message and retry button`() = runComposeUiTest {
        setContent {
            DashboardScreenRoot(
                uiModel = DashboardUiFixtures.createNetworkErrorState(),
                onBackClick = {},
                onRetry = {},
            )
        }
        onNodeWithText("Error: Error, Check your connection and try again.", substring = true).assertIsDisplayed()
        onNodeWithText("Retry").assertIsDisplayed()
    }

    @Test
    fun `retry button invokes onRetry callback`() = runComposeUiTest {
        var retryCalled = false
        setContent {
            DashboardScreenRoot(
                uiModel = DashboardUiFixtures.createNetworkErrorState(),
                onBackClick = {},
                onRetry = { retryCalled = true },
            )
        }
        onNodeWithText("Retry").performClick()
        assertTrue(retryCalled)
    }
}
```

## Strings & Localization (Rule 12)

Feature UI text comes from `composeResources/values/strings.xml`, not literals — so tests **assert against the resource value, never a hardcoded English copy** (otherwise tests break when copy is edited or a non-default locale is active):

```kotlin
@Test
fun failedState_showsRetry() = runComposeUiTest {
    val retry = runBlocking { getString(Res.string.retry_label) }   // resolve the resource
    setContent { FeatureScreenRoot(uiModel = failedModel, onRetry = {}) }
    onNodeWithText(retry).assertIsDisplayed()
}
```

Content descriptions follow the same rule (`getString(Res.string.cd_back)`). Repository-supplied data (entity names, dates) is asserted directly from the test fixture, as before.

## Callback Naming Conventions

| Callback | Purpose |
|----------|---------|
| `onBackClick` | navigation back |
| `onRetry` / `onRetryLoadEntities` | retry failed operation |
| `onEntityClick` / `onItemClick` | item selection |
| `onFieldChange` (e.g. `onPinChange`) | input changes |
| `onPerformAction` (e.g. `onPerformLogin`) | primary action |
| `onShowDialog` / `onDismissDialog` | dialog visibility |
| `onConfirmAction` | confirm dialog action |

## Error Messages from `ErrorConst`

UI tests assert on the **actual rendered text**, which comes from `ErrorConst`:

- Network: `"Error, Check your connection and try again."`
- Unauthorized: `"You must login (#1001)"`
- Not found: `"{Resource} not found (#404)"`
- Server: `"An unknown network error has occurred! (#500)"`

## Verify

```bash
./gradlew :feature:{featurename}:cleanDesktopTest \
          :feature:{featurename}:desktopTest --tests "*ScreenTest"
```

---

Back to [[Testing-Agents]] | [[Agents]]
