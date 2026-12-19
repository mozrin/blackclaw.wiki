# Python SDK reference

Install the local `packages/python` directory with pip and import
`blackclaw_census`. See [Python setup](Quickstart#python).

## Client and operations

Use `ApiClient` as a context manager and pass it to `CensusApi`. Supply
`Configuration(host=...)` to `ApiClient` if you need an alternate base URL.

| Operation | Arguments | Result |
| --- | --- | --- |
| `list_collections` | `service_id`, `namespace` | `CollectionInventory` |
| `get_records` | `service_id`, `namespace`, `collection`, optional `filters`, `c_limit`, `c_start`, `c_show`, `c_sort`, `c_lang` | `dict[str, Any]` |
| `count_records` | `service_id`, `namespace`, `collection`, optional `filters` | `RecordCount` |

Service ID, namespace, and collection are strings. Pass a dictionary of
strings for filters, integers for limit and start, and strings for show,
sort, and language. `_request_timeout` accepts a number of seconds or a
connect and read timeout pair. The `_with_http_info` variants return an
`ApiResponse` with `data`, `status_code`, `headers`, and `raw_data`.
The `_without_preload_content` variants give access to the underlying
response stream, which the caller must release.

```python
from blackclaw_census import ApiClient, CensusApi

with ApiClient() as client:
    api = CensusApi(client)
    request = {"service_id": "example", "namespace": "ps2:v2", "_request_timeout": 10}
    query = {"collection": "faction", "filters": {"faction_id": "1"}}
    inventory = api.list_collections(**request)
    records = api.get_records(**request, **query, c_limit=1, c_show="faction_id,name")
    count = api.count_records(**request, **query)
    print(len(inventory.datatype_list or []), records.get("faction_list"), count.count)
```

## Models and errors

`CollectionInventory` and `RecordCount` are Pydantic models. Inventory
provides `datatype_list` and `returned`. Each `CollectionInfo` has `name`
and may have `count`, `hidden`, `resolve_list`, and `indexes`. Count is
`int | None`. Both response models have `error`, `error_code`, and
`error_message`.

Catch `ApiException` for unsuccessful HTTP statuses and `ApiValueError` or
`ValidationError` for invalid inputs or decoding. Transport failures can
surface as urllib3 exceptions. For a successful status, inspect the
[response envelope](SDK-reference#common-response-models) for Census errors.

[Runnable example](https://github.com/mozrin/blackclaw/blob/a69a41cd9580387666ec471b96379ced10280445/examples/python/main.py) · [Generated API](https://github.com/mozrin/blackclaw/blob/a69a41cd9580387666ec471b96379ced10280445/packages/python/blackclaw_census/api/census_api.py)

by-dolly
