# Rust SDK reference

Add `blackclaw-census` from `packages/rust` as a Cargo path dependency.
Import the library as `blackclaw_census`. See [Rust setup](Quickstart#rust).
The SDK uses async reqwest and enables its Rustls transport by default.

## Client and operations

Construct `Configuration::new()` and pass `&configuration` to the functions
in `blackclaw_census::apis::census_api`. A configuration can also supply a
custom reqwest client or base path. Await each call from an async runtime.

| Function | Arguments after configuration | Success type |
| --- | --- | --- |
| `list_collections` | `service_id`, `namespace` | `CollectionInventory` |
| `get_records` | `service_id`, `namespace`, `collection`, `filters`, `c_colon_limit`, `c_colon_start`, `c_colon_show`, `c_colon_sort`, `c_colon_lang` | `HashMap<String, serde_json::Value>` |
| `count_records` | `service_id`, `namespace`, `collection`, `filters` | `RecordCount` |

Required string values use `&str`. Filters take an
`Option<HashMap<String, String>>`, limit and start take `Option<i32>`, and
show, sort, and language take `Option<&str>`. Pass `None` for an unused
option. Each call returns `Result<T, Error<OperationError>>` with the
operation-specific error type.

```rust
use blackclaw_census::apis::{census_api, configuration::Configuration};
use std::collections::HashMap;

let client = Configuration::new();
let (service_id, namespace, collection) = ("example", "ps2:v2", "faction");
let filters = HashMap::from([("faction_id".to_owned(), "1".to_owned())]);
let inventory = census_api::list_collections(&client, service_id, namespace).await?;
let records = census_api::get_records(
    &client, service_id, namespace, collection, Some(filters.clone()),
    Some(1), None, Some("faction_id,name"), None, None,
).await?;
let count = census_api::count_records(
    &client, service_id, namespace, collection, Some(filters),
).await?;
println!("{:?} {:?} {:?}", inventory.returned, records.get("faction_list"), count.count);
```

## Models and errors

`CollectionInventory.datatype_list` is an optional vector of `CollectionInfo`.
Entries use snake_case field names. Their `count` and `hidden` preserve
arbitrary JSON and distinguish missing from explicit null through nested
options. `RecordCount.count` is `Option<i64>`. Both response envelopes expose
`error`, `error_code`, and `error_message`.

Match on `Error::Reqwest` for transport failures, `Error::Serde` for JSON
failures, or `Error::ResponseError` for HTTP failures. The latter includes the
HTTP status and raw content. Check the
[response envelope](SDK-reference#common-response-models) after successful HTTP
requests.

[Runnable example](https://github.com/mozrin/blackclaw/blob/a69a41cd9580387666ec471b96379ced10280445/examples/rust/src/main.rs) · [Generated API](https://github.com/mozrin/blackclaw/blob/a69a41cd9580387666ec471b96379ced10280445/packages/rust/src/apis/census_api.rs)

by-dolly
