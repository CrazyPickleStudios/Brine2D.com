---
title: Building from Source
description: Build and test the Brine2D engine from source
---

# Building from Source

This page covers building the engine repository. To use Brine2D in your own game, install the NuGet package instead (see [Getting Started](../getting-started/quickstart.md)).

## Requirements

- .NET 10 SDK
- Git
- Linux and macOS only: HarfBuzz and FreeType, used for text shaping. On Debian and Ubuntu install `libharfbuzz0b` and `libfreetype6`. On macOS run `brew install harfbuzz freetype`.

SDL does not need to be installed. The native SDL libraries come from NuGet packages and are copied to the output folder when you build.

## Build and Test

```bash
git clone https://github.com/CrazyPickleStudios/Brine2D
cd Brine2D
dotnet restore
dotnet build --configuration Release
dotnet test --configuration Release
```

The solution file is `Brine2D.slnx`. It contains the engine (`src/Brine2D`), the `Brine2D.Build` MSBuild package, both test projects and the samples.

To run the feature demos from the repository root:

```bash
dotnet run --project samples/FeatureDemos
```

Relative asset paths resolve against the build output folder, so the working directory does not matter.

## Native Dependencies

`src/Brine2D/Brine2D.csproj` references one set of packages per platform, so the same build works on Windows, Linux and macOS.

| Package | Version |
|---|---|
| `SDL3-CS` | 3.4.20 |
| `SDL3-CS.Windows`, `SDL3-CS.Linux`, `SDL3-CS.MacOS` | 3.4.20 |
| `SDL3-CS.<Platform>.Image` | 3.4.8.1 |
| `SDL3-CS.<Platform>.TTF` | 3.2.2.15 |
| `SDL3-CS.<Platform>.Mixer` | 3.2.4.15 |
| `SDL3-CS.<Platform>.Shadercross` | 3.0.0.15 |

The other dependencies are Box2D.NET.Release, ZstdSharp.Port and the Microsoft.Extensions Hosting, Logging and ObjectPool packages. All are stable releases, with no prerelease packages.

The Linux and macOS Shadercross packages bundle DXC, so there is nothing to install for shader compilation.

## Continuous Integration

The CI workflow (`.github/workflows/ci.yml`) runs on Ubuntu, Windows and macOS. Each job installs the .NET 10 SDK, then runs `dotnet restore`, `dotnet build --configuration Release` and `dotnet test --configuration Release` with code coverage collection. It installs no SDL or other system packages.

