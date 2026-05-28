# Test ViewModel Agent

Generates ViewModel tests using **Turbine** for `StateFlow` assertions and **Mokkery** to mock the Repository.

**Spawned by:** [[Feature-Test]] · **Model:** sonnet · **Color:** orange
**Output path:**

```
feature/{name}/src/commonTest/kotlin/{pkg}/{name}/presentation/{Feature}ViewModelTest.kt
```

The file sits at the root of `presentation/` (no `viewmodel/` subdir).

## CRITICAL — Test Dispatcher Usage

`advanceUntilIdle()` must be called **immediately after** a method that triggers coroutines. **Never** immediately after ViewModel creation.

```kotlin
// ❌ WRONG
createViewModel()
advanceUntilIdle()    // don't do this!

// ✅ CORRECT — init block testing
viewModel.uiModel.test {
    val initial = awaitItem()    // init runs automatically
    advanceUntilIdle()           // let init coroutine complete
    val result = awaitItem()
}

// ✅ CORRECT — after explicit method call
viewModel.retry()
advanceUntilIdle()    // immediately after!
val result = expectMostRecentItem()
```

## What It Tests

| Group | Cases |
|-------|-------|
| **Initial state** | Uninitialized or Loading, auto data-load if applicable |
| **Happy path** | Uninitialized → Loading → Success, mapped data, item count, all fields |
| **Error path** | → Loading → Failed (Network / Server / Unauthorized), error message |
| **Retry** | Failed → Loading → Success, Failed → Loading → Failed, retry ignored when not Failed |
| **Debouncing** | Second load ignored while loading, rapid clicks → single action |
| **Empty state** | Empty list flag, appropriate message |
| **Input validation** (forms) | Empty / blank / max length / valid |
| **User actions** | Correct params, state update on success/failure |
| **Refresh** | Shows refreshing, updates data, failure keeps existing data |
| **Dialog** | Show/hide toggling, confirm calls repository |

## Skeleton

```kotlin
@OptIn(ExperimentalCoroutinesApi::class)
class DashboardViewModelTest {

    private val testDispatcher = StandardTestDispatcher()
    private val repository = mock<DashboardRepository>()
    private lateinit var viewModel: DashboardViewModel

    @BeforeTest fun setup()    { Dispatchers.setMain(testDispatcher) }
    @AfterTest  fun teardown() { Dispatchers.resetMain(); resetAnswers(repository) }

    private fun createViewModel() { viewModel = DashboardViewModel(repository) }

    // === Loading → Success ===
    @Test
    fun `loadDashboards emits Loading then Success on success`() = runTest {
        everySuspend { repository.getDashboards(any(), any(), any()) } returns
            DashboardFixtures.createSuccessDashboardList()
        createViewModel()

        viewModel.uiModel.test {
            var current = awaitItem()
            if (current.dataState is UiState.Uninitialized) current = awaitItem()
            assertTrue(current.dataState is UiState.Loading)

            advanceUntilIdle()

            current = awaitItem()
            assertTrue(current.dataState is UiState.Success)
            assertEquals(3, (current.dataState as UiState.Success).value.size)

            cancelAndIgnoreRemainingEvents()
        }
    }

    // === Retry flow ===
    @Test
    fun `retry after failure transitions to Loading then Success`() = runTest {
        everySuspend { repository.getDashboards(any(), any(), any()) } sequentiallyReturns listOf(
            DashboardFixtures.createFailureDashboard(),
            DashboardFixtures.createSuccessDashboardList(),
        )
        createViewModel()

        viewModel.uiModel.test {
            var current = awaitItem()
            while (current.dataState !is UiState.Failed) {
                advanceUntilIdle()
                current = awaitItem()
            }
            viewModel.retry()
            advanceUntilIdle()
            current = expectMostRecentItem()
            assertTrue(current.dataState is UiState.Success)

            cancelAndIgnoreRemainingEvents()
        }
    }

    // === User action verification ===
    @Test
    fun `onAction calls repository with correct params`() = runTest {
        everySuspend { repository.performAction(any()) } returns Either.Success(Unit)
        createViewModel()

        viewModel.uiModel.test {
            skipItems(1)
            viewModel.onAction("test-param")
            advanceUntilIdle()
            verifySuspend { repository.performAction("test-param") }
            cancelAndIgnoreRemainingEvents()
        }
    }
}
```

## Turbine Tips

```kotlin
cancelAndIgnoreRemainingEvents()
skipItems(1)
while (current.dataState !is UiState.Success) { current = awaitItem() }
expectNoEvents()
```

## Verify

```bash
./gradlew :feature:{featurename}:cleanDesktopTest \
          :feature:{featurename}:desktopTest --tests "*ViewModelTest"
```

---

Back to [[Testing-Agents]] | [[Agents]]
