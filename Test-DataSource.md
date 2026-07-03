# Test DataSource Agent

Generates DataSource tests using Ktor `MockEngine`.

> **Scope (Rule 14):** covers **REST** DataSources (Ktor `ApiClient` + MockEngine) only. A **platform** DataSource (GPS/camera/biometrics behind an `expect/actual` interface) has no MockEngine and no HTTP — it's exercised by faking the DataSource interface (Mokkery) at the Repository/ViewModel level via [[Test-Repository]] / [[Test-ViewModel]]; per-platform `actual` classes are not unit-tested in `commonTest`.

**Spawned by:** [[Test-Feature]] · **Model:** sonnet · **Color:** blue
**Output path:**

```
feature/{name}/src/commonTest/kotlin/{pkg}/{name}/data/datasource/{Feature}RemoteDataSourceTest.kt
```

Does **not** re-read source files; uses the YAML context the orchestrator passes.

## What It Tests

| Group | Cases |
|-------|-------|
| **Success** | 200 single entity, 200 list, 200 empty list, paginated (if applicable) |
| **HTTP errors** | 400, 401, 403, 404, 500, 503 — each maps through `ErrorConst` |
| **Network failures** | Connection refused, timeout, unknown host → `NoNetwork` |
| **Parsing** | Malformed JSON, missing fields, null optionals, extra fields ignored |
| **Request verification** | Correct URL, method, auth header, content-type, body, query params |

## Skeleton

```kotlin
class DashboardRemoteDataSourceTest {

    private lateinit var mockEngine: MockEngine

    private fun createDataSource(
        handler: suspend MockRequestHandleScope.(HttpRequestData) -> HttpResponseData,
    ): DashboardRemoteDataSource {
        mockEngine = MockEngine { request -> handler(request) }
        val client = HttpClient(mockEngine) {
            install(ContentNegotiation) {
                json(Json { ignoreUnknownKeys = true; isLenient = true })
            }
            install(Resources)
        }
        return DashboardRemoteDataSourceImpl(ApiClient(client))
    }

    // === Success ===
    @Test
    fun `getDashboard returns success when API returns 200`() = runTest {
        val ds = createDataSource { _ ->
            respond(
                content = DashboardFixtures.validDashboardJson,
                status = HttpStatusCode.OK,
                headers = headersOf(HttpHeaders.ContentType, ContentType.Application.Json.toString()),
            )
        }

        val result = ds.getDashboard()
        assertTrue(result is Either.Success)
    }

    // === HTTP errors — copy the block, change status + JSON ===
    @Test
    fun `getDashboard returns failure on 401 Unauthorized`() = runTest {
        val ds = createDataSource { _ ->
            respond(
                content = DashboardFixtures.error401Json,
                status = HttpStatusCode.Unauthorized,
                headers = headersOf(HttpHeaders.ContentType, ContentType.Application.Json.toString()),
            )
        }

        val result = ds.getDashboard()
        assertTrue(result is Either.Failure)
        val error = (result as Either.Failure).error as ErrorModel.MessageCode
        assertEquals("You must login", error.message)
        assertEquals(1001, error.code)
    }

    // === Network ===
    @Test
    fun `getDashboard returns failure on connection error`() = runTest {
        val ds = createDataSource { _ -> throw Exception("Connection refused") }
        val result = ds.getDashboard()
        assertTrue(result is Either.Failure)
        assertEquals(ErrorConst.NoNetwork, (result as Either.Failure).error)
    }

    // === Request verification ===
    @Test
    fun `getDashboard sends correct request path`() = runTest {
        var capturedUrl: String? = null
        val ds = createDataSource { request ->
            capturedUrl = request.url.toString()
            respond(
                content = DashboardFixtures.validDashboardResponseJson,
                status = HttpStatusCode.OK,
                headers = headersOf(HttpHeaders.ContentType, ContentType.Application.Json.toString()),
            )
        }
        ds.getDashboard()
        assertNotNull(capturedUrl)
        assertTrue(capturedUrl!!.contains("/api/v1/dashboard/"))
    }
}
```

## Error-mapping Pattern

All tests follow the `ErrorConst` mapping:

- HTTP 401 → `ErrorConst.Unauthorized` ("You must login (#1001)")
- Blank / null `detail` → `ServerUnknownError(httpCode)`
- Connection failures → `ErrorConst.NoNetwork`

## Verify

```bash
./gradlew :feature:{featurename}:cleanDesktopTest \
          :feature:{featurename}:desktopTest --tests "*RemoteDataSourceTest"
```

---

Back to [[Testing-Agents]] | [[Agents]]
