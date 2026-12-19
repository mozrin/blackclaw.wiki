# Quickstart

Choose one SDK. Each example queries the PlanetSide 2 PC faction collection
and prints faction ID `1`. You need internet access to Census and the language
runtime for your selected example. The [SDK reference](SDK-reference) covers
all operation signatures and response types.

## Get the source

```sh
git clone https://github.com/mozrin/blackclaw.git
cd blackclaw
git checkout a69a41cd9580387666ec471b96379ced10280445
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

[Example source](https://github.com/mozrin/blackclaw/blob/a69a41cd9580387666ec471b96379ced10280445/examples/dart-dio/main.dart)

## TypeScript with Axios

Use Node.js 24 and npm. Run these commands from the repository root.

```sh
npm --prefix packages/typescript-axios install
node examples/typescript-axios/main.ts
```

The install builds the generated package. For another project, install the
checked-out `packages/typescript-axios` directory as a local npm dependency
after building it, and import `CensusApi` from `blackclaw-census`.

[Example source](https://github.com/mozrin/blackclaw/blob/a69a41cd9580387666ec471b96379ced10280445/examples/typescript-axios/main.ts)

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

[Example source](https://github.com/mozrin/blackclaw/blob/a69a41cd9580387666ec471b96379ced10280445/examples/python/main.py)

## Rust

Use a current stable Rust toolchain with Cargo. The example uses a path
dependency and exercises all three Census operations.

```sh
cargo run --manifest-path examples/rust/Cargo.toml
```

[Rust API reference](SDK-rust)

## Go

Use Go 1.23 or later. The example's `go.mod` points to the local SDK module.

```sh
cd examples/go
go run .
```

[Go API reference](SDK-go)

## Kotlin

Use JDK 21 and Gradle 8.14. The example uses the SDK as an included Gradle build.

```sh
gradle -p examples/kotlin run
```

[Kotlin API reference](SDK-kotlin)

## Swift

Use Swift 6 with Swift Package Manager. The example includes a local package
dependency on `packages/swift`.

```sh
swift run --package-path examples/swift/census-example Example
```

[Swift API reference](SDK-swift)

## PHP

Use Composer and PHP 8.4.27 or later in the 8.4 series, or PHP 8.5.12 or later
in the 8.5 series. Enable the curl, JSON, and mbstring extensions.

```sh
composer install --working-dir=packages/php --no-dev
php examples/php/main.php
```

[PHP API reference](SDK-php)

## Check your result

A successful run prints a JSON object with `"faction_id": "1"` and a name
provided by Daybreak. If the command reports a failure, see
[Troubleshooting](Troubleshooting).

by-dolly
