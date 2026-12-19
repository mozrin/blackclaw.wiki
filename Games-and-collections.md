# Games and collections

Use the namespace to choose a product and, for PlanetSide 2, the platform or
region. Blackclaw verified that each of the following namespace inventories
returned JSON data from Census.

| Product | Namespace | Starting collection |
| --- | --- | --- |
| EverQuest II | `eq2` | `achievement` |
| PlanetSide 2 PC | `ps2:v2` | `faction` |
| PlanetSide 2 PlayStation, US | `ps2ps4us:v2` | `faction` |
| PlanetSide 2 PlayStation, EU | `ps2ps4eu:v2` | `faction` |
| DC Universe Online | `dcuo:v1` | Discover collections first and check the response for your query |
| Magic: The Gathering Online | `mtgo:v1` | `tournament_calendar` |

The aliases `ps2`, `ps2ps4us`, `ps2ps4eu`, `dcuo`, and `mtgo` follow
Daybreak's current defaults. Use the versioned names above when version
stability matters.

## Discover collections

Call `listCollections` in Dart or TypeScript, or `list_collections` in Python.
The response's `datatype_list` contains each advertised collection's `name`.
Some entries also include a count, indexes, or related collection names.
Census can return an inventory for a collection that has restricted access,
requires specific filters, or currently has no data. Check the inventory when
switching a query between games or platforms.

The SDKs preserve collection records as JSON objects. Treat identifiers as
opaque, since Census can return numeric-looking identifiers as strings.
Collection-specific schemas and field meanings are defined by the upstream
service. The SDKs cover JSON collection discovery, retrieval, and counts within
the scopes in the [contract](https://github.com/mozrin/blackclaw/blob/a69a41cd9580387666ec471b96379ced10280445/openapi/census.yaml).
For other interfaces such as event streaming, images, or XML, see the
[Daybreak documentation](https://census.daybreakgames.com/).

by-dolly
