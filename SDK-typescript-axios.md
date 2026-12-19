# TypeScript Axios SDK reference

Use the npm package `blackclaw-census` from `packages/typescript-axios`.
See [TypeScript setup](Quickstart#typescript-with-axios) for the build and
local install.

## Client and operations

Import `CensusApi` and instantiate it. Each class method takes a typed request
object and optional Axios `RawAxiosRequestConfig`. Use that second argument for
a timeout or cancellation signal. The constructor accepts a `Configuration`,
base path, and Axios instance for application-wide transport settings.

| Operation | Request type | Promise response |
| --- | --- | --- |
| `listCollections` | `CensusApiListCollectionsRequest` with `serviceId`, `namespace` | `AxiosResponse<CollectionInventory>` |
| `getRecords` | `CensusApiGetRecordsRequest` with `serviceId`, `namespace`, `collection`, optional `filters`, `cLimit`, `cStart`, `cShow`, `cSort`, `cLang` | `AxiosResponse<{ [key: string]: any }>` |
| `countRecords` | `CensusApiCountRecordsRequest` with `serviceId`, `namespace`, `collection`, optional `filters` | `AxiosResponse<RecordCount>` |

The service ID and collection are strings. Namespace uses a string-literal
union for each operation. Filters are `Record<string, string>`. Limit and
start are numbers. Show, sort, and language are strings.

```ts
import { CensusApi } from 'blackclaw-census';

const api = new CensusApi();
const request = { serviceId: 'example', namespace: 'ps2:v2' } as const;
const query = { ...request, collection: 'faction', filters: { faction_id: '1' } };
const options = { timeout: 10_000 };

const { data: inventory } = await api.listCollections(request, options);
const { data: records } = await api.getRecords(
  { ...query, cLimit: 1, cShow: 'faction_id,name' }, options,
);
const { data: count } = await api.countRecords(query, options);
console.log(inventory.datatype_list?.length, records.faction_list, count.count);
```

## Models and errors

`AxiosResponse.data` carries the body. `status` and `headers` carry HTTP
metadata. The `CollectionInventory` interface has an optional `datatype_list`
of `CollectionInfo` and `returned`. Entries have a required `name` and
optional `count`, `hidden`, `resolve_list`, and `indexes`. `RecordCount`
has an optional numeric `count`. Both envelopes expose `error`,
`errorCode`, and `errorMessage`. Narrow dynamic record values before using
them as typed data.

Axios rejects failed requests with an `AxiosError`. Its `response` is
available for HTTP errors. Missing required parameters can raise
`RequiredError` before a request. A Census business error can still resolve
with HTTP 200, so check the [response envelope](SDK-reference#common-response-models).
The package also exports a functional API, a factory, and a request parameter
creator for advanced Axios integrations.

[Runnable example](https://github.com/mozrin/blackclaw/blob/a69a41cd9580387666ec471b96379ced10280445/examples/typescript-axios/main.ts) · [Generated API](https://github.com/mozrin/blackclaw/blob/a69a41cd9580387666ec471b96379ced10280445/packages/typescript-axios/api.ts)

by-dolly
