---
title: Loading Assets
description: Load textures, sounds, music, and fonts with IAssetLoader
---

# Loading Assets

All assets are loaded through `IAssetLoader`, which caches results and manages lifetimes automatically.

---

## Inject IAssetLoader

```csharp
public class GameScene : Scene
{
    private readonly IAssetLoader _assets;

    public GameScene(IAssetLoader assets) => _assets = assets;
}
```

---

## Asset Paths

A relative path resolves against `AssetOptions.BasePath`. It defaults to `AppContext.BaseDirectory`, the folder the game runs from, which is the build output folder. The current working directory is not used, so `dotnet run --project Game` works from any folder as long as your assets are copied to the output folder (see [Project Setup](index.md#project-setup)).

| Path | Result |
|------|--------|
| `"assets/images/player.png"` | Resolved against `BasePath` |
| `"C:\Games\Content\player.png"` or `"/opt/game/player.png"` | Rooted, used as given |

To keep content somewhere else, set `BasePath`. A relative value is resolved against `AppContext.BaseDirectory`, and an absolute value is used as given:

```csharp
builder.Configure(options =>
{
    options.Assets.BasePath = "Content";
});
```

`BasePath` applies to textures, sounds, music, fonts, tilemaps, Aseprite files, [texture atlas](../rendering/texture-atlasing.md) inputs, `RenderingOptions.FallbackFontPaths` and `SDL3ShaderLoader.LoadFromFileAsync`. Tiled tileset images and external tilesets are relative to the map file that references them.

Backslashes are converted to forward slashes. The cache compares paths ignoring case, so `"Assets/Player.png"` and `"assets/player.png"` share one entry, but the file is opened with the casing you passed. On a case-sensitive file system such as Linux the file name must still match exactly, so `startButton.png` loads as `startButton.png`.

!!! note "Changed in 2.0"
    In 1.x, relative paths were resolved against the current working directory. A game that depended on that must now copy its assets to the output folder, or point `BasePath` at them.

---

## Loading by Type

### Textures

```csharp
// Default (linear filtering - smooth scaling)
var texture = await _assets.GetOrLoadTextureAsync("assets/images/background.png", cancellationToken: ct);

// Nearest filtering - sharp pixel art
var pixelArt = await _assets.GetOrLoadTextureAsync(
    "assets/images/player.png",
    TextureScaleMode.Nearest,
    ct);
```

The `(path, scaleMode)` pair is the cache key - the same file at different scale modes is cached separately.

### Sound Effects

```csharp
var jump = await _assets.GetOrLoadSoundAsync("assets/audio/jump.wav", ct);
Audio.PlaySound(jump);
```

### Music

```csharp
var theme = await _assets.GetOrLoadMusicAsync("assets/audio/theme.ogg", ct);
Audio.PlayMusic(theme);
```

### Fonts

```csharp
var font = await _assets.GetOrLoadFontAsync("assets/fonts/ui.ttf", size: 16, ct);
Renderer.SetDefaultFont(font);
```

The `(path, size)` pair is the cache key - the same file at different sizes is cached separately.

Brine2D embeds Noto Sans (Regular, Bold, Italic and Bold Italic) as the default font. To add bold and italic faces to a font you load yourself, or to cover scripts it lacks, see [Text & Unicode](../rendering/text.md).

---

## Releasing Assets

Assets loaded through a scoped `IAssetLoader` are released automatically when the scene unloads. For manual control:

```csharp
// Release a specific texture
_assets.ReleaseTexture("assets/images/player.png");

// Release with scale mode (if loaded with non-default)
_assets.ReleaseTexture("assets/images/player.png", TextureScaleMode.Nearest);

// Release other types
_assets.ReleaseSound("assets/audio/jump.wav");
_assets.ReleaseMusic("assets/audio/theme.ogg");
_assets.ReleaseFont("assets/fonts/ui.ttf", size: 16);

// Release everything
_assets.UnloadAll();
```

---

## Loading with Progress

Report progress to a loading screen:

```csharp
protected override async Task OnLoadAsync(CancellationToken ct, IProgress<float>? progress = null)
{
    _texture = await _assets.GetOrLoadTextureAsync("assets/images/player.png", cancellationToken: ct);
    progress?.Report(0.33f);

    _sound = await _assets.GetOrLoadSoundAsync("assets/audio/jump.wav", ct);
    progress?.Report(0.66f);

    _music = await _assets.GetOrLoadMusicAsync("assets/audio/theme.ogg", ct);
    progress?.Report(1.0f);
}
```

---

## Supported Formats

| Extension | Type | Loader |
|-----------|------|--------|
| `.png` `.jpg` `.jpeg` `.bmp` `.tga` `.gif` `.webp` | Texture | `GetOrLoadTextureAsync` |
| `.wav` `.mp3` `.flac` `.aac` | Sound | `GetOrLoadSoundAsync` |
| `.ogg` | Music | `GetOrLoadMusicAsync` |
| `.ttf` `.otf` | Font | `GetOrLoadFontAsync` |

---

## Headless Mode

With `Headless = true` the loader returns stub assets with no pixels or audio, but a texture reports the real size read from its file header (PNG, JPEG, GIF, BMP, WebP, QOI and TGA). A missing or unrecognised file reports 1x1. See [Headless Mode](../rendering/choosing-renderer.md#headless-mode).

---

## Next Steps

- **[Asset Manifests](manifests.md)** - Parallel preloading with typed manifests
- **[Brine2D.Build](build-package.md)** - Compile-time asset path generation