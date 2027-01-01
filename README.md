# Api.Client.Nager

[![Build & Pack](https://github.com/D9bolic/D9bolic.Api.Client.Nager/actions/workflows/build.yml/badge.svg)](https://github.com/D9bolic/D9bolic.Api.Client.Nager/actions/workflows/build.yml)

**A strongly typed .NET client for the Nager.Date public-holidays API - generated at compile time, published as NuGet.**

This package is produced by the [D9bolic API client generator](https://github.com/D9bolic/D9bolic.Api.Client): a `.client` file describing the Nager.Date OpenAPI document is compiled into fully typed resource classes and request/response wrappers. The generated code ships inside the package - no runtime code generation, no CLI step.

Part of the [D9bolic](https://github.com/D9bolic) suite. Generator reference: [`docs/Generator.md`](https://github.com/D9bolic/D9bolic.Api.Client/blob/main/docs/Generator.md).

## Package

| Package | What it is |
|---|---|
| `D9bolic.Holidays.Nager.API.Client` | Nager.Date public-holidays client (country/year holidays, upcoming dates...) |

MIT-licensed, targets `net10.0`.

## Install

```xml
<PackageReference Include="D9bolic.Holidays.Nager.API.Client" Version="0.0.1" />
```

## Usage

```csharp
var nager = new NagerClient(settings);

var holidays = await nager.PublicHolidays.GetByCountryAndYearAsync("DE", 2026);
```

Configuration (base URL, timeouts) and cross-cutting middleware are documented in the [generator docs](https://github.com/D9bolic/D9bolic.Api.Client/blob/main/docs/Generator.md).

## Build locally

```powershell
dotnet build Api.Client.Nager.sln -c Release
```

Packages land in `artifacts/`. Building requires the generator as a submodule (`Api.Client`) - it is wired up automatically on clone.

## License

MIT - see [LICENSE](LICENSE). Use it however you like: commercial, private or open source, no strings attached.