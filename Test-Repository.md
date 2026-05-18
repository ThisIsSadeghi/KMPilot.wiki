# Test Repository Agent

Generates Repository tests using **Mokkery** for mocking the DataSource.

**Spawned by:** [[Feature-Test]] · **Model:** sonnet · **Color:** cyan
**Output path:**

```
feature/{name}/src/commonTest/kotlin/{pkg}/{name}/data/{Feature}RepositoryImplTest.kt
```

The file lives in `data/` (not `data/repository/`).

## What It Tests

| Group | Cases |
|-------|-------|
| **Success** | Mapped entity / list / empty / single / large (100) |
| **Error propagation** | `NoNetwork`, `Unauthorized`, `ServerUnknownError`, `MessageCode(404 / 400)`, `SerializationError` |
| **Data transformation** | Timestamps → `Long`, nested objects, null optionals, filters / sorts |
| **Parameter verification** | ID, offset/limit, ordering, filters |
| **Boundary** | Max page (100), min page (1), zero offset, special chars in ID |
| **Caching** (if applicable) | Hit, miss → network, update, cache failure |

## Skeleton

```kotlin
class DashboardRepositoryImplTest {

    private val remoteDataSource = mock<DashboardRemoteDataSource>()
    private lateinit var repository: DashboardRepositoryImpl

    @BeforeTest
    fun setup() { repository = DashboardRepositoryImpl(remoteDataSource = remoteDataSource) }

    @AfterTest
    fun teardown() { resetAnswers(remoteDataSource) }

    // === Success ===
    @Test
    fun `getDashboards returns mapped entity list on success`() = runTest {
        val response = DashboardFixtures.createDashboardResponse()
        everySuspend { remoteDataSource.getDashboards(any(), any(), any()) } returns
            Either.Success(response)

        val result = repository.getDashboards()

        assertTrue(result is Either.Success)
        assertEquals(3, result.value.size)
    }

    // === Error propagation ===
    @Test
    fun `getDashboards propagates network failure`() = runTest {
        everySuspend { remoteDataSource.getDashboards(any(), any(), any()) } returns
            Either.Failure(DashboardFixtures.networkError)

        val result = repository.getDashboards()

        assertTrue(result is Either.Failure)
        assertEquals(DashboardFixtures.networkError, (result as Either.Failure).error)
    }

    // === Parameter verification ===
    @Test
    fun `getDashboards passes correct parameters to dataSource`() = runTest {
        everySuspend { remoteDataSource.getDashboards(any(), any(), any()) } returns
            Either.Success(DashboardFixtures.createDashboardResponse())

        repository.getDashboards(offset = 10, limit = 20, ordering = "-created_time")

        verifySuspend { remoteDataSource.getDashboards(10, 20, "-created_time") }
    }
}
```

## Key Patterns

- `everySuspend { ... } returns Either.Success(...)` for happy-path stubs.
- `everySuspend { ... } sequentiallyReturns listOf(...)` for retry-flow stubs.
- `verifySuspend { ... }` for argument assertions.
- `resetAnswers(mock)` in `@AfterTest` for clean state across tests.
- Error fixtures use `ErrorConst` constants from `{Feature}Fixtures`.

## Verify

```bash
./gradlew :feature:{featurename}:cleanDesktopTest \
          :feature:{featurename}:desktopTest --tests "*RepositoryImplTest"
```

---

Back to [[Testing-Agents]] | [[Agents]]
