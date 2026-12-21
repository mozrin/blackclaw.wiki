# SDK reference

Choose the reference that matches your generated client. Each page includes the
operations, argument names, response types, and runtime error behavior.

| SDK | Reference |
| --- | --- |
| Dart with Dio | [Dart Dio](SDK-dart-dio) |
| TypeScript with Axios | [TypeScript Axios](SDK-typescript-axios) |
| Python | [Python](SDK-python) |
| Rust with reqwest | [Rust](SDK-rust) |
| Go | [Go](SDK-go) |
| Kotlin with OkHttp | [Kotlin](SDK-kotlin) |
| Swift with URLSession | [Swift](SDK-swift) |
| PHP with Guzzle | [PHP](SDK-php) |
| C | [Example and setup](Quickstart#c-with-libcurl) |
| C++ | [Example and setup](Quickstart#c-with-cmake) |
| C# | [Example and setup](Quickstart#c-with-net) |
| VB.NET | [Example and setup](Quickstart#vbnet) |
| GDScript | [Example and setup](Quickstart#gdscript) |

## Common request fields

All clients call Daybreak directly and use the same
[OpenAPI contract](https://github.com/mozrin/blackclaw/blob/98d31e3f86c43a87c1a42443579146cb001dcefd/openapi/census.yaml).
Use [Quickstart](Quickstart) to get the reference revision and run an example.

| Field | Meaning |
| --- | --- |
| Service ID | Required string. Pass the ID without `s:`. The examples use the shared `example` ID for brief tests. |
| Namespace | Required. Select a product and platform from [Games and collections](Games-and-collections). |
| Collection | Required for retrieval and counting. Use a name returned by collection discovery. |
| Filters | Optional map from collection field names to strings. Each entry becomes its own query parameter. |
| Limit and start | Optional integers for retrieval. Limit is positive and start is a nonnegative offset. |
| Show and sort | Optional strings. Show names comma-separated fields. Sort uses entries such as `faction_id:1`. |
| Language | Optional string for localized fields, such as `en`. Availability depends on the collection. |

## Common response models

- **Collection inventory** has an optional `datatype_list` and `returned` total.
  Each entry has a required `name` and can also have `count`, `hidden`,
  `resolve_list` and `indexes`. The metadata types can vary by namespace.
- **Record retrieval** returns the JSON object supplied by Census. Read the
  collection-specific array such as `faction_list`, and check `returned` when
  present. Record shapes depend on the collection and projection.
- **Record count** has an optional integer `count`. A negative value can mean
  counting is unavailable. A value of zero means zero matches.
- **Census errors** can arrive with HTTP 200. Check `error`, `errorCode`, and
  `errorMessage` and distinguish an absent result from an empty result. Keep
  the service ID out of logs, especially when you inspect underlying HTTP errors.

See [Query guide](Query-guide) for filters and pagination and
[Troubleshooting](Troubleshooting) for upstream limits.

by-dolly
