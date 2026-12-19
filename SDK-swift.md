# Swift SDK reference

Add `packages/swift` as a local Swift Package Manager dependency and import
the `BlackclawCensus` product. See [Swift setup](Quickstart#swift).

## Client and operations

Use the static methods on `CensusAPI`. They take Swift argument labels and
return asynchronously. Pass an optional `BlackclawCensusAPIConfiguration`
when you need to set a base URL or a request builder factory.

| Operation | Arguments | Success type |
| --- | --- | --- |
| `listCollections` | `serviceId`, `namespace: Namespace_listCollections` | `CollectionInventory` |
| `getRecords` | `serviceId`, `namespace: Namespace_getRecords`, `collection`, optional `filters`, `cLimit`, `cStart`, `cShow`, `cSort`, `cLang` | `[String: JSONValue]` |
| `countRecords` | `serviceId`, `namespace: Namespace_countRecords`, `collection`, optional `filters` | `RecordCount` |

Pass a `String` service ID and collection and use the enum nested in
`CensusAPI` for each namespace argument. Filters take `[String: String]?`,
limit and start `Int?`, and show, sort, and language `String?`. Each method
also has a `WithRequestBuilder` variant. Await its `execute()` for a typed
`Response<T>` with status code, headers, body, and raw body data.

```swift
let serviceID = "example"
let collection = "faction"
let filters = ["faction_id": "1"]
let inventory = try await CensusAPI.listCollections(serviceId: serviceID, namespace: .ps2V2)
let records = try await CensusAPI.getRecords(
    serviceId: serviceID, namespace: .ps2V2, collection: collection,
    filters: filters, cLimit: 1, cShow: "faction_id,name"
)
let count = try await CensusAPI.countRecords(
    serviceId: serviceID, namespace: .ps2V2, collection: collection, filters: filters
)
print(inventory.datatypeList?.count ?? 0, records["faction_list"] ?? .null, count.count as Any)
```

## Models and errors

`CollectionInventory.datatypeList` is an optional list of `CollectionInfo`. Each entry contains `name` and optional `count`, `hidden`,
`resolveList`, and `indexes`. `RecordCount.count` is `Int64?`. Both typed
envelopes expose optional `error`, `errorCode`, and `errorMessage`.

Use `JSONValue` cases such as `.array`, `.dictionary`, `.string`, and
`.null` to inspect raw record data. The SDK throws `ErrorResponse` for
networking, HTTP status, and decoding failures. For a successful status,
inspect the [response envelope](SDK-reference#common-response-models).

[Runnable example](https://github.com/mozrin/blackclaw/blob/a69a41cd9580387666ec471b96379ced10280445/examples/swift/census-example/Sources/Example/Example.swift) · [Generated API](https://github.com/mozrin/blackclaw/blob/a69a41cd9580387666ec471b96379ced10280445/packages/swift/Sources/BlackclawCensus/APIs/CensusAPI.swift)

by-dolly
