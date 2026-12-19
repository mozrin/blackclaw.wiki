# Go SDK reference

Import `github.com/mozrin/blackclaw/packages/go` as `census`. The example
uses a `replace` directive to resolve the package from the checkout.
See [Go setup](Quickstart#go).

## Client and operations

Call `census.NewAPIClient(census.NewConfiguration())` and use its
`CensusAPI` service. Pass a `context.Context` with a deadline to bound
request time. `Configuration.HTTPClient` can supply a shared HTTP client.

| Request builder | Arguments after the context | First result after `Execute()` |
| --- | --- | --- |
| `ListCollections` | `serviceId`, `namespace` | `*CollectionInventory` |
| `GetRecords` | `serviceId`, `namespace`, `collection` | `map[string]interface{}` |
| `CountRecords` | `serviceId`, `namespace`, `collection` | `*RecordCount` |

All required arguments are strings. Chain `Filters(map[string]string)`
for retrieval or counts. Retrieval also accepts `CLimit(int32)`,
`CStart(int32)`, `CShow(string)`, `CSort(string)`, and `CLang(string)`.
Each `Execute()` returns the typed result, an `*http.Response`, and an
`error`.

```go
ctx, cancel := context.WithTimeout(context.Background(), 30*time.Second)
defer cancel()
api := census.NewAPIClient(census.NewConfiguration()).CensusAPI
id, ns, collection := "example", "ps2:v2", "faction"
filters := map[string]string{"faction_id": "1"}

inventory, _, err := api.ListCollections(ctx, id, ns).Execute()
if err != nil {
    return err
}
records, _, err := api.GetRecords(ctx, id, ns, collection).
    Filters(filters).CLimit(1).CShow("faction_id,name").Execute()
if err != nil {
    return err
}
count, _, err := api.CountRecords(ctx, id, ns, collection).Filters(filters).Execute()
if err != nil {
    return err
}
fmt.Println(len(inventory.GetDatatypeList()), records["faction_list"], count.GetCount())
```

## Models and errors

`CollectionInventory.DatatypeList` is a slice of `CollectionInfo`. The entry
fields are `Name`, `Count`, `Hidden`, `ResolveList`, and `Indexes`. Use
`GetCountOk()` on a `RecordCount` to distinguish a missing count from zero.
`Error`, `ErrorCode`, and `ErrorMessage` are optional fields on both
envelopes. Inspect JSON maps by type assertion.

Check the returned error before using a result. HTTP and deserialization
failures may expose a `GenericOpenAPIError` with a response body. The
returned HTTP response, when present, provides status and headers. Inspect
the [response envelope](SDK-reference#common-response-models) for HTTP 200
business errors.

[Runnable example](https://github.com/mozrin/blackclaw/blob/a69a41cd9580387666ec471b96379ced10280445/examples/go/main.go) · [Generated API](https://github.com/mozrin/blackclaw/blob/a69a41cd9580387666ec471b96379ced10280445/packages/go/api_census.go)

by-dolly
