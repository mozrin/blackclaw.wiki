# Quickstart

These examples discover the PlanetSide 2 PC faction collection, query faction
ID `1`, and read a typed EverQuest II character. The first line prints the
localized faction name. The next line shows the EQ2 character ID, name, level,
and location when Census provides one.

## Get the source

```sh
git clone https://github.com/mozrin/blackclaw.git
cd blackclaw
```

Use a revision with the SDK and example you want to run. The current examples
are covered by [the public Census SDK change](https://github.com/mozrin/blackclaw/pull/12).
Run the commands from the repository root.

Set `CENSUS_SERVICE_ID` to a registered Daybreak service ID without the `s:`
prefix. The defaults use Daybreak's shared `example` ID for brief tests and
EQ2 character `450971707027`. Set `CENSUS_CHARACTER_ID` to choose another EQ2
character. [Daybreak Census service ID documentation](https://census.daybreakgames.com/#service-id)

## C with libcurl

Initialize libcurl with the SDK before making requests and release it at the end. The example discovers a collection from the inventory, reads the returned JSON through Jansson, and holds the character parent object while traversing its borrowed location data.

Install CMake, a C11 compiler, pkg-config, libcurl, and Jansson. The example
owns the response and character objects. Call `bc_result_free` and
`bc_character_free` when finished.

```sh
cmake -S examples/c -B build/c-example
cmake --build build/c-example
./build/c-example/blackclaw-c-example
```

## C++ with CMake

The C++ client exposes the same Census operations as the C library. The example checks the returned document through a scoped result object and uses an optional character to represent an empty lookup. Keep the result alive while using a view into its JSON or strings.

Install CMake, a C++17 compiler, pkg-config, libcurl, and Jansson. The C++
example's response and character wrappers manage their own storage.

```sh
cmake -S examples/cpp -B build/cpp-example
cmake --build build/cpp-example
./build/cpp-example/blackclaw-cpp-example
```

## C# with .NET

The console program awaits discovery and queries on a `CensusClient`, reads the localized faction name from a `JsonElement`, then awaits `Eq2Client.CharacterAsync`. The typed record retains its JSON under `Raw`.

Use the .NET 10 SDK. The example uses `CensusClient` for discovery and queries
and `Eq2Client` for the typed lookup.

```sh
dotnet run --project examples/csharp/Example.csproj
```

## Dart with Dio

The example configures a `BlackclawCensus` transport and shares it between the general and EQ2 clients. It awaits collection discovery, reads a nested faction name from the document map, and accesses the character's source record through `raw`.

Use Dart 3.8 or later. The example's path dependency loads the local Dio SDK.

```sh
cd examples/dart-dio
dart pub get
dart run main.dart
```

## Go

The example configures the generated transport once and wraps it with the read client. It sets a context timeout, passes filters through `url.Values`, and checks nullable name and level fields before printing the character.

Use Go 1.23 or later. The example's module uses the checked-out Go SDK.

```sh
cd examples/go
go run .
```

## GDScript

The example adds the Census client to the scene tree, then awaits discovery and the matching faction query. It checks each response dictionary's `ok` flag before reading `data`. Integer identifiers larger than Godot can read exactly as JSON numbers are returned as strings, including in nested records. The addon also prepares PlanetSide WebSocket subscriptions and decodes event frames.

Use Godot 4.7.2. Copy the local addon into the example project and run it
headlessly. The project uses a scene-tree node for asynchronous HTTP requests.

```sh
mkdir -p examples/gdscript/addons
cp -R packages/gdscript/addons/blackclaw_census examples/gdscript/addons/
godot --headless --path examples/gdscript --script main.gd
```

## Kotlin

The example wraps a generated OkHttp transport, discovers the faction collection, and passes filters as a map of string lists. It reads localized names from Gson JSON and the EQ2 result from the typed character snapshot.

Use JDK 21 and Gradle 8.14. The example loads the SDK as an included Gradle
build.

```sh
gradle -p examples/kotlin run
```

## PHP

The discovery response exposes the advertised collections as JSON snapshot objects. The faction query uses an associative array of Census options. The EQ2 client returns a nullable readonly character with typed `name` and `level` properties and a raw JSON snapshot.

Use PHP 8.4.27 or 8.5.12 or a later patch in either supported series, with
Composer and the extensions declared by the SDK.

```sh
composer install --working-dir=packages/php
php examples/php/main.php
```

## Python

Create an `ApiClient` as a context manager and pass it to the general and EQ2 readers. Query results expose the full nested response as read-only mappings and tuples. The typed character uses a string ID and retains the complete record under `raw`.

Use Python 3.10 or later. The example closes its generated API client after the
queries finish.

```sh
python3 -m venv .venv
.venv/bin/python -m pip install ./packages/python
.venv/bin/python examples/python/main.py
```

## Rust

The example awaits discovery and filters faction ID `1` using ordered query pairs. Character lookup returns a `Result<Option<Character>>`, so an upstream failure and an empty result follow different control paths. Raw fields remain available as `serde_json::Value`.

Use a current stable Rust toolchain with Cargo. The example builds the local
SDK as a path dependency.

```sh
cargo run --manifest-path examples/rust/Cargo.toml
```

## Swift

Use `CensusClient` and `EQ2Client` with the same configuration. The example pattern-matches the collection envelope as `JSONValue`, then reads the typed character properties. The source record stays available through `raw`.

Use Swift 6 and Swift Package Manager. The example depends on the checked-out
Swift SDK.

```sh
swift run --package-path examples/swift/census-example Example
```

## TypeScript with Axios

The example builds the Axios SDK once and uses it from Node.js. It awaits discovery, filters the faction collection by ID, and reads a nested localized name. The typed character ID is a string and the JSON decoder preserves large integers in the original record.

Use Node.js 24 and npm. Installing dependencies builds the local Axios SDK.

```sh
npm --prefix packages/typescript-axios install
node examples/typescript-axios/main.ts
```

## VB.NET

The sample awaits `DiscoverAsync` and `QueryAsync` on the shared .NET client. It reads the localized faction name from the returned document and uses `Eq2Client.CharacterAsync` for the typed character snapshot.

Use the .NET 10 SDK. The Visual Basic project references the same assembly as
the C# example.

```sh
dotnet run --project examples/vbnet/Example.vbproj
```

## Check your result

Each guide above runs against live Census by default. The repository's fixture
runner builds and runs the same examples against deterministic test records,
including cases with large numeric identifiers and nested event payloads.

```sh
python3 verification/run_examples.py
```

Use the [Query guide](Query-guide) for filters, pagination, and counts, and
[Troubleshooting](Troubleshooting) for upstream errors and service-ID limits.

by-dolly
