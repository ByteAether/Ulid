# Overview

ByteAether.Ulid is a multi-target .NET ULID library with companion packages. Use shared build settings and package versions; keep package dependencies compatible with declared target frameworks. NuGet releases pack from `v`-prefixed tags.

## Structure

`src/ByteAether.Ulid.slnx` is the solution. Shared settings are in `src/Directory.Build.{props,targets}` and `src/Directory.Packages.props`. Core code/tests: `src/Ulid/`, `src/Ulid.Tests/`; companion packages have separate projects and tests, reference core by project reference, and reuse shared code where appropriate. Package docs are `PACKAGE.md`; shared docs are in root `README.md`. AOT smoke apps are `src/Ulid.Tests.AotConsole/` and `src/AspNetCore.Tests.AotConsole/`; core benchmarks are `src/Ulid.Benchmarks/`.

## Build and test

Use .NET 11. `global.json` selects SDK `11.0.100` with `latestFeature` roll-forward and Microsoft.Testing.Platform as the test runner. From the repository root, the CI build commands are:

```sh
dotnet restore src/ByteAether.Ulid.slnx -p:Configuration=CI-Debug
dotnet build src/ByteAether.Ulid.slnx --configuration CI-Debug --no-restore
```

For style validation, CI runs:

```sh
dotnet format whitespace src/ByteAether.Ulid.slnx --verify-no-changes --no-restore
```

### Test architecture

Test projects have two framework dimensions:

- `TargetFramework` is the runtime framework of the test host. Test hosts currently target `net11.0`.
- `ImplTargetFramework` selects the framework build of the referenced implementation.

Matrix-aware test projects declare their IDE default and applicable values in `ImplTargetFramework` and `SupportedImplFrameworks`. `Directory.Build.targets` uses the supported list to select test projects and shared test dependencies, and test project references pass `ImplTargetFramework` to implementations with `SetTargetFramework`. Keep each list aligned with the referenced implementation's `TargetFrameworks`:

| Test project | IDE/default `ImplTargetFramework` | `SupportedImplFrameworks` |
| --- | --- | --- |
| `Ulid.Tests` | `net10.0` | `net10.0;net9.0;net8.0;net7.0;net6.0;net5.0;netstandard2.1;netstandard2.0` |
| `AspNetCore.IntegrationTests` | `net11.0` | `net11.0;net10.0;net9.0;net8.0;net7.0;net6.0` |
| `AspNetCore.IntegrationTests.OpenApi` | `net11.0` | `net11.0;net10.0;net9.0;net8.0;net7.0;net6.0` |
| `EFCore.IntegrationTests` | `net11.0` | `net11.0;net10.0;net9.0;net8.0;net7.0;net6.0` |
| `DB.Shared.Tests` | `net10.0` | `net10.0;netstandard2.0` |
| `Dapper.IntegrationTests` | `net10.0` | `net10.0;net8.0;netstandard2.0` |
| `LinqToDB.IntegrationTests` | `net10.0` | `net10.0;net8.0;netstandard2.0` |
| `Cli.Tests` | `net6.0` | `net6.0` |

The CLI project itself targets `net6.0`; `Cli.Tests` passes `ImplTargetFramework` to both CLI and core project references. `Ulid.Tests.AotConsole` and `AspNetCore.Tests.AotConsole` are executable Native AOT smoke apps rather than xUnit projects.

`Directory.Build.targets` disables SDK framework symbols for xUnit projects and defines compatibility symbols from `ImplTargetFramework`, because the test host framework is not the framework under test. Test code and conditional test dependencies must therefore use `ImplTargetFramework` when the implementation build should control the condition.

#### Running tests from the IDE

Running a test project normally from the IDE does not set `ImplTargetFramework`, so it uses that project's default from the table above. Its test host still targets `net11.0`. Do not add a shared default for IDE runs: IDE defaults belong in each test project's `ImplTargetFramework` property.

#### Running the TFM matrix

The `.github/workflows/build-and-test.yml` debug matrix runs the solution from `src/` for:

`net11.0;net10.0;net9.0;net8.0;net7.0;net6.0;net5.0;netstandard2.1;netstandard2.0`

```sh
cd src
dotnet test --solution ByteAether.Ulid.slnx --configuration CI-Debug -p:ImplTargetFramework=<TFM> --results-directory ../TestResults
```

TRX output is under `TestResults/`. Shared test setup uses xUnit v3 and Microsoft.Testing.Platform TRX reporting; follow existing dependency patterns.

A separate CI-Release matrix runs only the core test project for `net10.0;net6.0;netstandard2.0`:

```sh
cd src
dotnet test --project Ulid.Tests/Tests.csproj --configuration CI-Release -p:ImplTargetFramework=<TFM> --results-directory ../TestResults
```

#### Packing NuGet packages

The CI build workflow packs the solution in CI-Debug with an explicit CI version and release notes:

```sh
dotnet pack src/ByteAether.Ulid.slnx --configuration CI-Debug -p:ContinuousIntegrationBuild=true -p:Version=0.0.0-ci-<short-sha> -p:PackageReleaseNotes="CI Build <short-sha>" --output ./output
```

Release packaging uses CI-Release and derives the package version by removing the leading `v` from the `GITHUB_REF_NAME` release tag:

```sh
dotnet pack src/ByteAether.Ulid.slnx --configuration CI-Release -p:ContinuousIntegrationBuild=true -p:Version=<version-without-v> --output ./output
```

For example, tag `v1.2.3` produces package version `1.2.3`. NuGet releases are published by pushing `./output/*.nupkg` to `https://api.nuget.org/v3/index.json`.

#### Native AOT smoke tests

Native AOT (`.github/workflows/build-and-test-aot.yml`) is validated on Linux and Windows with warnings as errors. The workflow restores, publishes, and runs both AOT consoles:

```sh
dotnet restore src/Ulid.Tests.AotConsole/Tests.AotConsole.csproj -p:Configuration=CI-Release --use-current-runtime -p:SelfContained=true
dotnet publish src/Ulid.Tests.AotConsole/Tests.AotConsole.csproj --configuration CI-Release --no-restore --use-current-runtime --self-contained true -o ./publish
./publish/Tests.AotConsole

dotnet restore src/AspNetCore.Tests.AotConsole/AspNetCore.Tests.AotConsole.csproj -p:Configuration=CI-Release --use-current-runtime -p:SelfContained=true
dotnet publish src/AspNetCore.Tests.AotConsole/AspNetCore.Tests.AotConsole.csproj --configuration CI-Release --no-restore --use-current-runtime --self-contained true -o ./publish-aspnetcore
./publish-aspnetcore/AspNetCore.Tests.AotConsole
```

## C# conventions

- Always use file-scoped namespaces. Follow `src/.editorconfig`: tabs, CRLF, braces, naming. Nullable and implicit usings are enabled.
- Always format every changed file before finishing: run `dotnet format src/ByteAether.Ulid.slnx` (whitespace, code style and import ordering from `src/.editorconfig`) and check with `dotnet format src/ByteAether.Ulid.slnx --verify-no-changes`. Note: CI only runs the narrower `dotnet format whitespace src/ByteAether.Ulid.slnx --verify-no-changes --no-restore`, so the full format here is stricter than CI.
- For multiline arguments/conditions, put each item on a new line, indented one tab; align the closing `)` with the construct:
  ```csharp
  Call(
      firstArgument,
      secondArgument
  );
  ```
- Preserve all target-framework compatibility; use `src/Compatibility/` where needed. Add/update tests for behavior changes and cover relevant `SupportedImplFrameworks`.
- Omit contextually implied domain terms from identifier and file names (e.g., `Transformer` over `UlidTransformer`), reserving specific prefixes solely for disambiguating multiple types in the same scope (e.g., `UlidConstraint` vs. `GuidConstraint`).
