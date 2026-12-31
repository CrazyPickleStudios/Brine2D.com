---
title: Texture Atlasing
description: Pack many sprites into one texture at runtime with ITextureAtlasBuilder
---

# Texture Atlasing

A texture atlas packs many small images into one texture. Sprites that share a texture can be drawn in the same batch, which means fewer texture switches and fewer draw calls.

Brine2D builds atlases at runtime from image files. There is no pre-build step: point the builder at your files, and it packs them and uploads the result to the GPU. Relative paths resolve against `AssetOptions.BasePath`, which defaults to the build output folder, so the images must be copied there (see [Asset Paths](../assets/loading.md#asset-paths)).

---

## Setup

Register atlas support once. It is not part of the default services.

```csharp
using Brine2D.Rendering.SDL;

builder.Services.AddTextureAtlasing(options =>
{
	options.MaxAtlasWidth  = 2048;
	options.MaxAtlasHeight = 2048;
	options.Padding        = 2;
});
```

The options are defaults for every builder, and each builder can override them per atlas.

| Option | Default | Description |
|--------|---------|-------------|
| `MaxAtlasWidth` | `2048` | Maximum atlas width in pixels |
| `MaxAtlasHeight` | `2048` | Maximum atlas height in pixels |
| `Padding` | `2` | Pixels between packed images |
| `UsePowerOfTwo` | `true` | Round the atlas size up to a power of two |
| `DefaultScaleMode` | `Nearest` | `Nearest` or `Linear` filtering |
| `Extrude` | `0` | Pixels of edge duplication into the padding (see [Texture bleeding](#texture-bleeding)) |

---

## Building an atlas

`ITextureAtlasBuilder` is registered as transient, so each injected builder is a fresh one. Inject it into a scene or service and chain calls:

```csharp
using Brine2D.Rendering.TextureAtlas;

public class GameScene : Scene
{
	private readonly ITextureAtlasBuilder _atlasBuilder;
	private ITextureAtlasCollection? _atlases;

	public GameScene(ITextureAtlasBuilder atlasBuilder) => _atlasBuilder = atlasBuilder;

	protected override async Task OnLoadAsync(CancellationToken ct, IProgress<float>? progress = null)
	{
		_atlases = await _atlasBuilder
			.WithName("GameSprites")
			.AddTexture("assets/sprites/player.png")
			.AddTexture("assets/sprites/bullet.png")
			.AddFolder("assets/sprites/enemies")
			.BuildAsync(ct);
	}

	protected override void OnExit() => _atlases?.Dispose();
}
```

| Method | Purpose |
|--------|---------|
| `WithName(name)` | Name of the resulting collection |
| `AddTexture(path, name?)` | Add one image. The region name defaults to the file name without extension |
| `AddFolder(folder, pattern, recursive)` | Add every matching file. Defaults to `"*.png"`, not recursive. Regions are named by their path inside the folder (see [Region names](#region-names)) |
| `WithMaxSize(w, h)` | Override the maximum atlas size |
| `WithPadding(pixels)` | Override the padding |
| `WithPowerOfTwo(bool)` | Override power-of-two rounding |
| `WithScaleMode(mode)` | Override filtering |
| `WithExtrude(pixels)` | Duplicate edge pixels into the padding |
| `Clear()` | Reset the builder so it can be reused |

`BuildAsync` returns an `ITextureAtlasCollection`. If the images do not fit in one atlas, the builder creates several automatically, and the collection looks regions up across all of them. The collection owns the GPU textures, so dispose it when you are finished with it.

!!! note "Upload thread"
	The GPU upload runs on the main thread, the same as the normal texture loader, so `BuildAsync` is safe to await from a scene load.

---

## Region names

Every image becomes a named region. Two images cannot share a name, because the name is how a region is looked up. If names collide, `BuildAsync` throws before doing any work:

```text
Cannot build atlas: the name 'icon' is used by both 'assets/a/icon.png' and
'assets/b/icon.png'. Pass a unique name to AddTexture ...
```

Pass an explicit name when file names repeat across folders:

```csharp
builder
	.AddTexture("assets/ui/icon.png", "ui-icon")
	.AddTexture("assets/items/icon.png", "item-icon");
```

!!! warning "Before 1.2"
	Regions were matched to images by name, so same-named files silently received the first image's pixels. From 1.2 this is an error instead.

### Folders and sub-folders

`AddFolder` names each region by its path relative to the folder, without the extension, using `/` separators. Files directly in the folder keep their plain name:

```csharp
builder.AddFolder("assets/sprites", recursive: true);
// assets/sprites/hero.png          -> "hero"
// assets/sprites/enemies/slime.png -> "enemies/slime"
// assets/sprites/pickups/slime.png -> "pickups/slime"
```

!!! note "Changed in 2.0"
	In 1.x a recursive `AddFolder` named `enemies/slime.png` just `slime`, so same-named files in different folders collided. Use `AddTexture(path, name)` if you want a different name.

### Finding a region by path

A region can also be found by the path it was added from, ignoring case. That lets a [Brine2D.Build](../assets/build-package.md) constant work as a lookup key:

```csharp
var hero = _atlases.GetRegion(Assets.Sprites.Hero);   // "assets/sprites/hero.png"
var same = _atlases.GetRegion("hero");
```

---

## Using regions

An `AtlasRegion` tells you which texture to draw from and where the image sits inside it.

```csharp
AtlasRegion region = _atlases.GetRegion("player");

if (_atlases.TryGetRegion("shield", out var shield)) { /* ... */ }
bool exists = _atlases.ContainsRegion("bullet");
```

| Property | Description |
|----------|-------------|
| `Name` | The region name |
| `AtlasTexture` | The `ITexture` the region lives in |
| `SourceRect` | The pixel rectangle inside the atlas |
| `OriginalWidth`, `OriginalHeight` | Size of the source image |
| `UVCoordinates` | The same rectangle as normalized UVs |

### On a sprite

`SetRegion` sets the texture and source rectangle together. Sprites that point at the same atlas texture batch together.

```csharp
player.AddComponent<SpriteComponent>(s => s.SetRegion(_atlases.GetRegion("player")));
```

`SetRegion(ITextureAtlas atlas, string regionName)` does the lookup for you when you have a single atlas rather than a collection. Setting `Texture` and `SourceRect` by hand works too:

```csharp
var region = _atlases.GetRegion("player");

player.AddComponent<SpriteComponent>(s =>
{
	s.Texture    = region.AtlasTexture;
	s.SourceRect = region.SourceRect;
});
```

The component's `Region` property holds the last region assigned with `SetRegion`.

### In the UI

```csharp
var region = _atlases.GetRegion("heart");

var icon = new UIImage(region.AtlasTexture, new Vector2(8, 8), new Vector2(24, 24))
{
	SourceRect = region.SourceRect,
};
```

`UIImage` takes its aspect ratio from `SourceRect`, so a region from a non-square atlas keeps the shape of the original image. `UIImage.FromRegion(region, position)` and `SetRegion(region)` do the same assignment in one call; see [Image (UI)](../ui/image.md).

### Immediate drawing

```csharp
_renderer.DrawTexture(region.AtlasTexture, position, region.SourceRect);
```

---

## Atlases in a manifest

An `AssetManifest` can declare an atlas, so it is built during `PreloadAsync` with the rest of a scene's assets:

```csharp
public class LevelAssets : AssetManifest
{
	public readonly AssetRef<ITextureAtlasCollection> Sprites =
		Atlas("sprites", b => b.AddFolder("assets/sprites", recursive: true));
}
```

The atlas is reference counted and disposed when the last manifest using it unloads, so you do not dispose it yourself. It needs `AddTextureAtlasing()`. See [Asset Manifests](../assets/manifests.md#texture-atlases).

---

## Headless mode

Texture atlasing works in a [headless](choosing-renderer.md#headless-mode) host, so server code and tests can build atlases and look up regions. The builder reads each image's size from its file header (PNG, JPEG, GIF, BMP, WebP, QOI and TGA) and packs from those sizes. The resulting atlas carries no pixels.

- An existing file in a format the header reader does not know gets a 1x1 region.
- A missing file is skipped with a warning, as it is when windowed.

---

## Limits and errors

| Situation | Result |
|-----------|--------|
| No textures added | `InvalidOperationException`: "Cannot build atlas: no textures added" |
| Two images with the same name | `InvalidOperationException` naming both files |
| An image larger than the maximum atlas size | `InvalidOperationException` naming the image, before any atlas is built |
| A file that fails to load or does not exist | Logged as a warning and skipped. If none load, `InvalidOperationException` |
| A folder passed to `AddFolder` that does not exist | Logged as a warning and nothing is added. Check it against `BasePath` |

The size check allows for padding: an image fits when `width + 3 * padding` is within `MaxAtlasWidth` and `height + 3 * padding` is within `MaxAtlasHeight`. Raise the maximum with `WithMaxSize`, or shrink the image.

---

## Transparency

Pixels are copied into the atlas exactly as they were in the source image, alpha included. Soft-edged art such as glows, smoke and shields looks the same from an atlas as from its own texture.

!!! warning "Before 1.2"
	Each image was alpha-blended onto the transparent atlas, which multiplied color by alpha and darkened semi-transparent pixels. Rebuilding with 1.2 fixes it; there is nothing to change in your code.

---

## Texture bleeding

With `Linear` filtering the GPU can sample a pixel or two past a region's edge and pick up its neighbor. Two settings prevent that:

- **`Padding`** leaves a gap between images. `2` is enough for most sprites; use `4` or more for art that is scaled a lot.
- **`Extrude`** copies each image's outermost pixel row and column into the padding, so the sampled neighbor matches the edge. Padding must be at least as large as the extrusion.

```csharp
builder
	.WithScaleMode(TextureScaleMode.Linear)
	.WithPadding(2)
	.WithExtrude(1);
```

Pixel art drawn with `Nearest` filtering does not bleed and can use a padding of `1`.

---

## Best practices

- **Group sprites drawn together.** Characters, UI and effects usually make good separate atlases.
- **Build during loading.** Packing and uploading take time; do not build atlases in the render loop.
- **Keep atlases within a safe size.** `2048x2048` works on nearly all hardware; `4096x4096` needs a modern GPU.
- **Use one filtering mode per atlas.** Scale mode applies to the whole texture.
- **Dispose collections you no longer need,** for example in `OnExit`.

---

## Troubleshooting

### Dark or faint semi-transparent sprites

Update to 1.2 or later and rebuild. See [Transparency](#transparency).

### Lines or fringes at sprite edges

Texture bleeding. Increase `Padding` and add `WithExtrude`. See [Texture bleeding](#texture-bleeding).

### "Texture '...' is too large for atlas"

The image plus padding exceeds the maximum atlas size. Use `WithMaxSize` or a smaller image.

### "the name '...' is used by both ..."

Two files resolve to the same region name. Pass a unique name to `AddTexture`.

---

## See Also

- [Sprites & Textures](sprites.md)
- [Asset Manifests](../assets/manifests.md)
- [Image (UI)](../ui/image.md)
- [Performance Optimization](../performance/optimization.md)
- [What's New in 1.2](../whats-new/v-1.2.md)
