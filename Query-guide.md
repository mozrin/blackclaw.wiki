# Query guide

Start by choosing a [namespace](Games-and-collections) and discovering its
collections. Then choose an operation.

| Operation | Dart, TypeScript, Kotlin, Swift and PHP | Python and Rust | Go |
| --- | --- | --- | --- |
| Discover collections | `listCollections` | `list_collections` | `ListCollections` |
| Retrieve records | `getRecords` | `get_records` | `GetRecords` |
| Count matching records | `countRecords` | `count_records` | `CountRecords` |

Each call takes a service ID and namespace. Retrieval and counting also take
a collection name and an optional map of string filters. See your
[SDK reference](SDK-reference) for exact signatures and options.

## Retrieve a specific record

The [runnable examples](Quickstart) send this request:

```text
GET https://census.daybreakgames.com/s:example/get/ps2:v2/faction/?faction_id=1&c:limit=1&c:show=faction_id,name
```

The filter map contains `faction_id` and the string `"1"`. The SDK sends
it as a query parameter with the same name. A successful result contains an
array at `faction_list` and the number of returned entries in `returned`.
Other collections use their own list names, such as `achievement_list` for
EverQuest II achievements.

## Choose fields and page through records

| Census parameter | Dart | TypeScript | Python | Purpose |
| --- | --- | --- | --- | --- |
| `c:show` | `cColonShow` | `cShow` | `c_show` | Include a comma-separated set of fields |
| `c:limit` | `cColonLimit` | `cLimit` | `c_limit` | Request a bounded number of records |
| `c:start` | `cColonStart` | `cStart` | `c_start` | Start from an offset |
| `c:sort` | `cColonSort` | `cSort` | `c_sort` | Order by fields, such as `faction_id:1` |
| `c:lang` | `cColonLang` | `cLang` | `c_lang` | Choose a language for localized fields |

For a collection that supports offset pagination, keep the filters and sort
stable and advance the offset by the number of records returned. Stop on an
empty page and use a caller-defined limit on total requests. Daybreak documents
special paging behavior for partitioned collections such as PlanetSide 2
characters.

## Count before retrieving

Call the count operation with the same namespace, collection and filters.
For example, `ps2:v2` / `faction` with `faction_id=1` returns `{"count":1}`
when the faction is available. A collection can return an error or a negative
count when a count is unavailable. Treat that as unavailable and handle it
separately from zero matches.

For additional filter syntax and per-collection limits, see the
[Daybreak Census documentation](https://census.daybreakgames.com/).

by-dolly
