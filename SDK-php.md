# PHP SDK reference

Use the `mozrin/blackclaw-census` Composer project in `packages/php`.
See [PHP setup](Quickstart#php) for installation and supported runtimes.

## Client and operations

Import `Blackclaw\Census\Api\CensusApi`. The constructor accepts a Guzzle
client and `Blackclaw\Census\Configuration`. Provide a shared Guzzle client
to configure timeouts. Pass positional arguments in the order below or use
the generated PHP argument names as keyword labels.

| Operation | Arguments | Result |
| --- | --- | --- |
| `listCollections` | `$service_id`, `$namespace` | `CollectionInventory` |
| `getRecords` | `$service_id`, `$namespace`, `$collection`, optional `$filters`, `$c_limit`, `$c_start`, `$c_show`, `$c_sort`, `$c_lang` | `array<string, mixed>` |
| `countRecords` | `$service_id`, `$namespace`, `$collection`, optional `$filters` | `RecordCount` |

Required values are strings. Filters are an associative string map. Limit
and start are integers, and show, sort, and language are strings. Optional
values may be `null`. Each method also accepts an optional trailing
`$contentType` parameter. The synchronous `WithHttpInfo` variants return
`[body, status, headers]`. The `Async` variants return Guzzle promises for
the body, or for the three-element array with `AsyncWithHttpInfo`.
The `Request` variants build PSR-7 request objects for custom transport.

```php
$api = new CensusApi();
$serviceId = 'example';
$namespace = 'ps2:v2';
$collection = 'faction';
$filters = ['faction_id' => '1'];

$inventory = $api->listCollections($serviceId, $namespace);
$records = $api->getRecords(
    $serviceId, $namespace, $collection, $filters, c_limit: 1, c_show: 'faction_id,name'
);
$count = $api->countRecords($serviceId, $namespace, $collection, $filters);
print_r([count($inventory->getDatatypeList() ?? []), $records['faction_list'] ?? [], $count->getCount()]);
```

## Models and errors

Use `getDatatypeList()` and `getReturned()` on `CollectionInventory`.
`CollectionInfo` has getters for name, count, hidden, resolve list, and
indexes. `RecordCount::getCount()` gives the count or `null`. Both envelopes
provide `getError()`, `getErrorCode()`, and `getErrorMessage()`. The top
level of a record response is an associative array. Nested JSON objects are
decoded as `stdClass` values.

Catch `Blackclaw\Census\ApiException` for failed HTTP or transport
requests. It exposes the HTTP code when one is available, response headers,
and body. Invalid arguments or response data can also raise PHP exceptions.
Check the [response envelope](SDK-reference#common-response-models) when HTTP
succeeds.

[Runnable example](https://github.com/mozrin/blackclaw/blob/a69a41cd9580387666ec471b96379ced10280445/examples/php/main.php) · [Generated API](https://github.com/mozrin/blackclaw/blob/a69a41cd9580387666ec471b96379ced10280445/packages/php/lib/Api/CensusApi.php)

by-dolly
