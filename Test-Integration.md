# Test Integration Agent

Generates end-to-end integration tests: real `ViewModel` + `Repository` + `DataSource`, with only the HTTP layer mocked (`MockEngine`). Catches wiring bugs unit tests miss.

**Spawned by:** [[Test-Feature]] · **Model:** sonnet · **Color:** red
**Output path:**

```
feature/{name}/src/commonTest/kotlin/{pkg}/{name}/integration/{Feature}IntegrationTest.kt
```

## Two Patterns

### Remote DataSource (API-based)

```
Real   : ViewModel + Repository + DataSource implementations
Mocked : Only the HTTP layer (MockEngine)
```

### Local DataSource (in-memory / mock data)

```
Real   : ViewModel + Repository
Mocked : LocalDataSource interface (with object: implementations)
```

The agent picks the right pattern based on the YAML context.

## CRITICAL — Test Dispatcher

Same rule as ViewModel tests: `advanceUntilIdle()` after a coroutine-launching method, never after `setupWithMockEngine`.

```kotlin
// ❌ WRONG
setupWithMockEngine { ... }
advanceUntilIdle()

// ✅ CORRECT
setupWithMockEngine { ... }
viewModel.uiModel.test {
    val initial = awaitItem()
    advanceUntilIdle()
    val result = awaitItem()
}

// ✅ CORRECT
viewModel.retry()
advanceUntilIdle()
```

## Skeleton — Remote Pattern

```kotlin
@OptIn(ExperimentalCoroutinesApi::class)
class DashboardIntegrationTest {

    private val testDispatcher = StandardTestDispatcher()
    private lateinit var mockEngine: MockEngine
    private lateinit var viewModel: DashboardViewModel

    @BeforeTest fun setup()    { Dispatchers.setMain(testDispatcher) }
    @AfterTest  fun teardown() { Dispatchers.resetMain() }

    private fun setupWithMockEngine(
        handler: suspend MockRequestHandleScope.(HttpRequestData) -> HttpResponseData,
    ) {
        mockEngine = MockEngine { request -> handler(request) }
        val httpClient = HttpClient(mockEngine) {
            install(ContentNegotiation) {
                json(Json { ignoreUnknownKeys = true; isLenient = true })
            }
            install(Resources)
        }
        val apiClient   = ApiClient(httpClient)
        val dataSource  = DashboardRemoteDataSourceImpl(apiClient)
        val repository  = DashboardRepositoryImpl(dataSource)
        viewModel       = DashboardViewModel(repository)
    }

    @Test
    fun `full flow - load dashboards succeeds`() = runTest(testDispatcher) {
        setupWithMockEngine { _ ->
            respond(
                content = DashboardFixtures.validDashboardResponseJson,
                status = HttpStatusCode.OK,
                headers = headersOf(HttpHeaders.ContentType, ContentType.Application.Json.toString()),
            )
        }

        viewModel.uiModel.test {
            var current = awaitItem()
            if (current.dataState is UiState.Uninitialized) current = awaitItem()
            if (current.dataState is UiState.Loading) { advanceUntilIdle(); current = awaitItem() }

            assertTrue(current.dataState is UiState.Success)
            cancelAndIgnoreRemainingEvents()
        }
    }

    @Test
    fun `full flow - retry after failure succeeds`() = runTest(testDispatcher) {
        var requestCount = 0
        setupWithMockEngine { _ ->
            requestCount++
            if (requestCount == 1) {
                respond(DashboardFixtures.error503Json, HttpStatusCode.ServiceUnavailable, headers = jsonHeaders())
            } else {
                respond(DashboardFixtures.validDashboardResponseJson, HttpStatusCode.OK, headers = jsonHeaders())
            }
        }

        viewModel.uiModel.test {
            var current = awaitItem()
            while (current.dataState !is UiState.Failed) { advanceUntilIdle(); current = awaitItem() }

            viewModel.retry()
            advanceUntilIdle()
            while (current.dataState !is UiState.Success) current = awaitItem()

            assertEquals(2, requestCount)
            cancelAndIgnoreRemainingEvents()
        }
    }
}
```

## Skeleton — Local Pattern

```kotlin
private fun setupWithMockDataSource(dataSource: DashboardLocalDataSource) {
    val repository = DashboardRepositoryImpl(dataSource)
    viewModel = DashboardViewModel(repository)
}

@Test
fun `full flow - load items succeeds`() = runTest(testDispatcher) {
    val mockItems = DashboardFixtures.createDashboardList()
    val mockDataSource = object : DashboardLocalDataSource {
        override suspend fun getDashboards(): List<Dashboard> = mockItems
    }
    setupWithMockDataSource(mockDataSource)

    viewModel.uiModel.test {
        skipItems(1)
        advanceUntilIdle()
        val current = awaitItem()
        assertTrue(current.dataState is UiState.Success)
        cancelAndIgnoreRemainingEvents()
    }
}

@Test
fun `full flow - handles runtime exception`() = runTest(testDispatcher) {
    val mockDataSource = object : DashboardLocalDataSource {
        override suspend fun getDashboards(): List<Dashboard> {
            throw RuntimeException("Test error")
        }
    }
    setupWithMockDataSource(mockDataSource)

    viewModel.uiModel.test {
        skipItems(1)
        advanceUntilIdle()
        val failed = awaitItem()
        assertTrue(failed.dataState is UiState.Failed)
        val error = (failed.dataState as UiState.Failed).error as ErrorModel.Exception
        assertEquals("Test error", error.exception.message)
        cancelAndIgnoreRemainingEvents()
    }
}
```

## Checklist

- **Happy path:** single entity, list, mapped fields work E2E
- **HTTP errors (remote):** 400, 401, 403, 404, 500, 503 each → `Failed`
- **Network errors (remote):** timeout, refused → `Failed`
- **Parsing (remote):** malformed → `Failed`
- **Runtime errors (local):** `RuntimeException`, `NPE`, `IllegalStateException`
- **Retry:** error → retry → success, multiple retries, request count verified
- **Auth (remote):** Authorization header with Bearer, 401 triggers auth error
- **Request verification (remote):** URL, method, query params, body
- **Empty / edge cases:** empty list → empty state, null optionals, large response
- **User actions:** delete, update, create, item selection
- **Concurrency:** rapid requests / retries handled correctly

## Verify

```bash
./gradlew :feature:{featurename}:cleanDesktopTest \
          :feature:{featurename}:desktopTest --tests "*IntegrationTest"
```

---

Back to [[Testing-Agents]] | [[Agents]]
