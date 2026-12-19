# Dart Dio SDK reference

Import `package:blackclaw_census/blackclaw_census.dart` after adding
`packages/dart-dio` as a path dependency. See [Dart setup](Quickstart#dart-with-dio).

## Client and operations

Create `BlackclawCensus()` and call `getCensusApi()`. The SDK takes Dart named
arguments. Pass a configured Dio instance to `BlackclawCensus(dio: ...)` to
control timeouts and interceptors, or set timeout options on `client.dio`.
Close the Dio instance when your application is finished with it.

| Operation | Arguments | Resolved response |
| --- | --- | --- |
| `listCollections` | `serviceId`, `namespace` | `Response<CollectionInventory>` |
| `getRecords` | `serviceId`, `namespace`, `collection`, optional `filters`, `cColonLimit`, `cColonStart`, `cColonShow`, `cColonSort`, `cColonLang` | `Response<Map<String, Object?>>` |
| `countRecords` | `serviceId`, `namespace`, `collection`, optional `filters` | `Response<RecordCount>` |

The first arguments in each row are required strings. Filters are a
`Map<String, String>`. Limit and start are `int`, while show, sort, and
language are `String`. All operations return a `Future` and accept
optional Dio cancellation, header, status-validation, and progress arguments.

```dart
final client = BlackclawCensus();
final api = client.getCensusApi();
const serviceId = 'example';
const namespace = 'ps2:v2';
const collection = 'faction';
const filters = {'faction_id': '1'};

try {
  final inventory = await api.listCollections(
    serviceId: serviceId, namespace: namespace,
  );
  final records = await api.getRecords(
    serviceId: serviceId, namespace: namespace, collection: collection,
    filters: filters, cColonLimit: 1, cColonShow: 'faction_id,name',
  );
  final count = await api.countRecords(
    serviceId: serviceId, namespace: namespace, collection: collection, filters: filters,
  );
  print(inventory.data?.datatypeList?.length);
  print(records.data?['faction_list']);
  print(count.data?.count);
} finally {
  client.dio.close();
}
```

## Models and errors

Use `response.data` for the result and `statusCode` and `headers` for HTTP
metadata. `CollectionInventory.datatypeList` is a nullable list of
`CollectionInfo`. An entry exposes `name`, `count`, `hidden`,
`resolveList`, and `indexes`. `RecordCount.count` is a nullable `int`.
Both envelopes expose `error`, `errorCode`, and `errorMessage`.

Catch `DioException` for networking, rejected statuses, or decoding failures.
For HTTP 200 business errors inspect the body as described in the
[common response models](SDK-reference#common-response-models).

[Runnable example](https://github.com/mozrin/blackclaw/blob/a69a41cd9580387666ec471b96379ced10280445/examples/dart-dio/main.dart) · [Generated API](https://github.com/mozrin/blackclaw/blob/a69a41cd9580387666ec471b96379ced10280445/packages/dart-dio/lib/src/api/census_api.dart)

by-dolly
