---
title: Brine2D.Build
description: Optional MSBuild tooling that generates compile-time asset path constants
---

# Brine2D.Build

Optional MSBuild package that generates a strongly-typed `Assets` class from your `assets/` folder on every build. Full IntelliSense, compile-time safety, no content pipeline.

---

## Installation

```bash
dotnet add package Brine2D.Build
```

That's it. The `.targets` file is imported automatically by NuGet.

---

## What Gets Generated

Given `assets/images/player.png` and `assets/audio/jump.wav`, Brine2D.Build generates (into `obj/`):

```csharp
namespace MyGame;

public static partial class Assets
{
    public static class Audio
    {
        public const string Jump = "assets/audio/jump.wav";
    }

    public static class Images
    {
        public const string Player = "assets/images/player.png";
    }
}
```

---

## Supported Asset Types

| Extension | Category |
|-----------|----------|
| `.png` `.jpg` `.jpeg` `.bmp` `.tga` `.gif` `.webp` | Images |
| `.wav` `.mp3` `.flac` `.aac` | Sounds |
| `.ogg` | Music |
| `.ttf` `.otf` | Fonts |
| `.tmj` `.tsj` | Tiled maps and tilesets |
| `.hlsl` `.spv` | Shaders |

All other file types in the folder are ignored.

!!! note "Changed in 2.0"
    Brine2D.Build 1.2.0 adds constants for Tiled maps and tilesets (`.tmj`, `.tsj`) and shaders (`.hlsl`, `.spv`). Before, only images, audio and fonts were generated.

---

## Usage

Use generated constants with `IAssetLoader` or `AssetManifest`:

```csharp
// Direct loading
var texture = await _assets.GetOrLoadTextureAsync(Assets.Images.Player, cancellationToken: ct);

// With manifest
public class LevelAssets : AssetManifest
{
    public readonly AssetRef<ITexture>     Player = Texture(Assets.Images.Player);
    public readonly AssetRef<ISoundEffect> Jump   = Sound(Assets.Audio.Jump);
}
```

The constants are relative paths that start with the assets folder name, so they resolve against `AssetOptions.BasePath` like any other relative path (see [Asset Paths](loading.md#asset-paths)). The folder must be copied to the output directory.

---

## Texture Atlases

An atlas finds a region by the path the image was added from, as well as by its name. The same constant works for a loose texture and for an atlas lookup:

```csharp
var atlas = await atlasBuilder
    .AddFolder("assets/sprites")        // or AddTexture(Assets.Sprites.Hero)
    .BuildAsync(ct);

sprite.SetRegion(atlas.GetRegion(Assets.Sprites.Hero));
```

The short region names from `AddFolder` still work (`hero`, `enemies/slime`). See [Texture Atlasing](../rendering/texture-atlasing.md).

---

## Name Collisions

Folder and file names become PascalCase identifiers (`my-sprite.png` becomes `MySprite`). Files with the same name in different folders never clash, because each folder is its own nested class. When two entries in the same folder would get the same identifier, the generated code stays valid:

| Clash | Result |
|-------|--------|
| `coin.png` and `coin.ogg` | `CoinPng` and `CoinOgg` |
| `my-sprite.png` and `my_sprite.png` | `MySpritePng` and `MySpritePng2` |
| Folder `player/` and file `player.png` | `Player` (the folder) and `PlayerPng` (the file) |
| `images/images.png` | `Images.ImagesPng` (a member cannot share its enclosing type's name) |

Files without a clash keep their plain name. Folder names keep their dots (`v1.2/` becomes `V12`).

!!! note "Changed in 2.0"
    Before Brine2D.Build 1.1.1, a clash such as `coin.png` next to `coin.ogg` made the generated class fail to compile.

---

## Configuration

All optional:

```xml
<PropertyGroup>
  <Brine2DAssetsFolder>content</Brine2DAssetsFolder>
  <Brine2DAssetsNamespace>MyGame</Brine2DAssetsNamespace>
  <Brine2DAssetsClassName>GameAssets</Brine2DAssetsClassName>
  <Brine2DGenerateAssets>false</Brine2DGenerateAssets>
</PropertyGroup>
```

---

## Incremental Builds

The generation target runs on every build and rewrites the generated `.cs` file only when its content would change. Adding, deleting, renaming or copying an asset is always picked up, whatever the file's timestamp, and when nothing changed the generated file is left untouched so compilation stays incremental.

Visual Studio's Fast Up-to-Date Check also has full visibility into the assets folder via `UpToDateCheckInput`/`UpToDateCheckBuilt` items, so adding, removing, or renaming an asset reliably triggers regeneration on the next build — no manual `obj`/`bin` clean required.

!!! note "Before Brine2D.Build 1.2.2"
    Earlier versions compared file timestamps, so a copied file that kept an old timestamp, a deleted file, or a renamed file could leave a stale generated file and fail the build with errors about missing constants. Upgrade, or delete `Brine2D.Assets.generated.cs` in `obj/`.

---

## The partial Keyword

The generated class is `partial`, so you can extend it:

```csharp
public static partial class Assets
{
    public static class Runtime
    {
        public static string LevelPath(int level) => $"assets/levels/level_{level:D2}.tmj";
    }
}
```

---

## Without This Package

Brine2D.Build is entirely optional. Manifests work with string paths:

```csharp
public class LevelAssets : AssetManifest
{
    public readonly AssetRef<ITexture> Player = Texture("assets/images/player.png");
}
```

---

## Next Steps

- **[Asset Manifests](manifests.md)** - Using manifests with or without Brine2D.Build
- **[Loading Assets](loading.md)** - Direct loading API