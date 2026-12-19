# Quickstart

Choose one SDK. Each example queries the PlanetSide 2 PC faction collection
and prints faction ID `1`. You need internet access to Census and the language
runtime for your selected example.

## Get the source

```sh
git clone https://github.com/mozrin/blackclaw.git
cd blackclaw
git checkout 3113bd2c9e8578ecd1fc1c2a469ca733306dc8a5
```

The examples use Daybreak's shared `example` service ID by default. It is intended
for short tests and is subject to the upstream limit of 10 requests per minute
per client IP. For an application, obtain a service ID from
[Daybreak Census](https://census.daybreakgames.com/) and set
`CENSUS_SERVICE_ID` in your environment to the ID without the leading `s:`.
Avoid committing it or exposing it in request logs.

## Dart with Dio

Use Dart 3.8 or later. The example's `pubspec.yaml` references the checked-out
package using a local path.

```sh
cd examples/dart-dio
dart pub get
dart run main.dart
```

In your own Dart project, add `blackclaw_census` as a path dependency pointing
to `packages/dart-dio`, then import
`package:blackclaw_census/blackclaw_census.dart`. Create a `BlackclawCensus`
instance and call `getCensusApi()`.

[Example source](https://github.com/mozrin/blackclaw/blob/3113bd2c9e8578ecd1fc1c2a469ca733306dc8a5/examples/dart-dio/main.dart)

## TypeScript with Axios

Use Node.js 24 and npm. Run these commands from the repository root.

```sh
npm --prefix packages/typescript-axios install
node examples/typescript-axios/main.ts
```

The install builds the generated package. For another project, install the
checked-out `packages/typescript-axios` directory as a local npm dependency
after building it, and import `CensusApi` from `blackclaw-census`.

[Example source](https://github.com/mozrin/blackclaw/blob/3113bd2c9e8578ecd1fc1c2a469ca733306dc8a5/examples/typescript-axios/main.ts)

## Python

Use Python 3.10 or later. Run these commands from the repository root.

```sh
python3 -m venv .venv
.venv/bin/python -m pip install ./packages/python
.venv/bin/python examples/python/main.py
```

On Windows, substitute `.venv\Scripts\python.exe` for `.venv/bin/python`.
Import `ApiClient` and `CensusApi` from `blackclaw_census`. Use `ApiClient`
as a context manager to release its network resources when finished.

[Example source](https://github.com/mozrin/blackclaw/blob/3113bd2c9e8578ecd1fc1c2a469ca733306dc8a5/examples/python/main.py)

## Check your result

A successful run prints a JSON object with `"faction_id": "1"` and a name
provided by Daybreak. If the command reports a failure, see
[Troubleshooting](Troubleshooting).

by-dolly
