# Kotlin SDK reference

Use the Kotlin/JVM Gradle project in `packages/kotlin` with the
`io.github.mozrin.blackclaw:census` dependency. The example connects it with
Gradle's `includeBuild`. See [Kotlin setup](Quickstart#kotlin).

## Client and operations

Import `io.github.mozrin.blackclaw.census.apis.CensusApi`. Create a
`CensusApi()`, optionally passing a base path and an OkHttp `Call.Factory`.
The methods block the calling thread. Use an appropriate worker thread
in UI or coroutine applications.

| Operation | Arguments | Result |
| --- | --- | --- |
| `listCollections` | `serviceId`, `NamespaceListCollections` | `CollectionInventory` |
| `getRecords` | `serviceId`, `NamespaceGetRecords`, `collection`, optional `filters`, `cLimit`, `cStart`, `cShow`, `cSort`, `cLang` | `Map<String, Any>` |
| `countRecords` | `serviceId`, `NamespaceCountRecords`, `collection`, optional `filters` | `RecordCount` |

The namespace enums are nested in `CensusApi`. The parameter is named
`namespace`. Service ID and collection are strings, filters are
`Map<String, String>`, limit and start are `Int`, and the projection, sort,
and language values are strings. The `WithHttpInfo` methods return
`ApiResponse<T?>`, which can expose status, headers, and result by subtype.

```kotlin
val api = CensusApi()
val serviceId = "example"
val collection = "faction"
val filters = mapOf("faction_id" to "1")
val inventory = api.listCollections(serviceId, CensusApi.NamespaceListCollections.ps2ColonV2)
val records = api.getRecords(
    serviceId, CensusApi.NamespaceGetRecords.ps2ColonV2, collection, filters,
    cLimit = 1, cShow = "faction_id,name",
)
val count = api.countRecords(serviceId, CensusApi.NamespaceCountRecords.ps2ColonV2, collection, filters)
println(listOf(inventory.datatypeList?.size, records["faction_list"], count.count))
```

## Models and errors

`CollectionInventory.datatypeList` is a nullable list of `CollectionInfo`,
with `returned` available separately. Entries expose `name`, `count`,
`hidden`, `resolveList`, and `indexes`. `RecordCount.count` is `Long?`.
Both envelopes have nullable `error`, `errorCode`, and `errorMessage`.
The dynamic map can contain null JSON values even when a generated element
type is written as `Any`; narrow values before use.

Inspect `ClientException` and `ServerException` for unsuccessful HTTP calls.
Network and decode failures can surface as I/O or Gson exceptions. Inspect the
[response envelope](SDK-reference#common-response-models) for successful HTTP
calls with upstream error fields.

[Runnable example](https://github.com/mozrin/blackclaw/blob/a69a41cd9580387666ec471b96379ced10280445/examples/kotlin/src/main/kotlin/Main.kt) · [Generated API](https://github.com/mozrin/blackclaw/blob/a69a41cd9580387666ec471b96379ced10280445/packages/kotlin/src/main/kotlin/io/github/mozrin/blackclaw/census/apis/CensusApi.kt)

by-dolly
