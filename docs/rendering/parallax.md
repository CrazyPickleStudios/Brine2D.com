---
title: Parallax Backgrounds
description: Draw scrolling, tiled background layers that move at different speeds behind a camera with ParallaxBackground and ParallaxLayer
---

# Parallax Backgrounds

A parallax background is a stack of images that scroll at different speeds as the camera moves. Distant layers (sky, mountains) follow the camera closely and barely seem to move, and near layers (trees, fog) move almost as fast as the world, which gives a 2D scene depth.

`ParallaxBackground` holds the layers and draws them back to front. Each `ParallaxLayer` is one image with its own follow factors, tiling, scale, tint and opacity, plus optional auto-scroll for clouds and mist. Both live in `Brine2D.Rendering`.

---

## Example

The background is a plain object, not a component. Build it with the textures a scene loads, draw it from a render system that runs before the sprites, and call `Update` each frame so auto-scroll layers drift.

```csharp
public class ForestScene : Scene
{
	private readonly IAssetLoader _assets;
	private readonly ParallaxBackground _background = new();
	private Camera2D _camera = null!;

	public ForestScene(IAssetLoader assets) => _assets = assets;

	protected override async Task OnLoadAsync(CancellationToken ct, IProgress<float>? progress = null)
	{
		var sky    = await _assets.GetOrLoadTextureAsync("assets/images/sky.png", cancellationToken: ct);
		var clouds = await _assets.GetOrLoadTextureAsync("assets/images/clouds.png", cancellationToken: ct);
		var hills  = await _assets.GetOrLoadTextureAsync("assets/images/hills.png", cancellationToken: ct);
		var trees  = await _assets.GetOrLoadTextureAsync("assets/images/trees.png", cancellationToken: ct);

		_background.AddLayer(sky, parallaxX: 0f, parallaxY: 0f);

		var cloudLayer = _background.AddLayer(clouds, parallaxX: 0.2f, parallaxY: 0f);
		cloudLayer.AutoScroll = new Vector2(12f, 0f);
		cloudLayer.Offset     = new Vector2(0f, 40f);
		cloudLayer.Opacity    = 0.8f;

		_background.AddLayer(hills, parallaxX: 0.4f, parallaxY: 0.4f).Offset = new Vector2(0f, 360f);
		_background.AddLayer(trees, parallaxX: 0.7f, parallaxY: 0.7f).Offset = new Vector2(0f, 420f);

		_camera = new Camera2D(1280, 720) { Position = new Vector2(640f, 360f) };
		Renderer.Camera = _camera;

		World.AddSystem(new ParallaxRenderSystem(_background));
	}

	protected override void OnUpdate(GameTime gameTime)
	{
		_background.Update(gameTime);

		if (Input.IsKeyDown(Key.Right))
			_camera.Position += new Vector2(200f * (float)gameTime.DeltaTime, 0f);
	}
}

public class ParallaxRenderSystem : RenderSystemBase
{
	private readonly ParallaxBackground _background;

	public ParallaxRenderSystem(ParallaxBackground background) => _background = background;

	public override int RenderOrder => SystemRenderOrder.Background;

	public override void Render(IEntityWorld world, IRenderer renderer, GameTime gameTime)
	{
		if (renderer.Camera is { } camera)
			_background.Draw(renderer, camera);
		else
			_background.Draw(renderer, new Rectangle(0f, 0f, renderer.Width, renderer.Height));
	}
}
```

Layers are drawn in the order they were added, so add the farthest one first.

---

## Parallax Factors

`ParallaxX` and `ParallaxY` say how much of the camera's movement a layer follows.

| Value | Result |
|-------|--------|
| `1` | Moves with the world, like a sprite. This is the default |
| `0` | Stays fixed on screen, like a sky that never moves |
| Between 0 and 1 | Moves slower than the world. Smaller values look farther away |
| Above 1 | Moves faster than the world, for a foreground layer |

`Offset` is where the layer's top-left corner sits when the view's top-left is at the world origin. Use it to place a strip of hills or trees at the right height. `GetPlacement` returns the result as a `ParallaxPlacement` if you need to draw a layer yourself.

---

## Tiling and Auto-Scroll

An image repeats along an axis while that axis has repeating turned on, so a layer can cover any width of world. Repeating is on for X and off for Y by default, which suits a horizontal strip.

```csharp
var mist = _background.AddLayer(mistTexture, parallaxX: 0.5f, parallaxY: 0.5f);
mist.RepeatX = true;
mist.RepeatY = true;
mist.AutoScroll = new Vector2(-8f, 3f);
```

`AutoScroll` is a drift in world units per second. It is applied by `ParallaxBackground.Update`, which adds it to `ScrollOffset`. Call `Update` once per frame, or nothing moves.

---

## ParallaxBackground

| Member | Description |
|--------|-------------|
| `Layers` | The layers, farthest first. Read-only list |
| `Add(layer)` | Adds a layer in front of the existing ones. Returns the background so calls can chain |
| `AddLayer(texture, parallaxX = 1, parallaxY = 1)` | Creates a layer from a texture, adds it in front, and returns it |
| `Remove(layer)` | Removes a layer. Returns `true` if it was present |
| `Clear()` | Removes every layer |
| `Update(float deltaSeconds)` | Advances the auto-scroll of every layer |
| `Update(GameTime gameTime)` | Same, using the frame's `DeltaTime` |
| `Draw(IDrawContext context, ICamera camera)` | Draws every visible layer for the camera's current view |
| `Draw(IDrawContext context, Rectangle visibleBounds)` | Draws for a world-space rectangle you provide |

## ParallaxLayer

| Member | Default | Description |
|--------|---------|-------------|
| `Texture` | Constructor argument | The image drawn. Cannot be set to `null` |
| `ParallaxX`, `ParallaxY` | `1` | Follow factors for each axis |
| `Offset` | `(0, 0)` | Top-left position when the view's top-left is at the world origin |
| `AutoScroll` | `(0, 0)` | Drift in world units per second, applied by `Update` |
| `ScrollOffset` | `(0, 0)` | Accumulated drift. Settable, for example to reset it |
| `RepeatX` | `true` | Tile horizontally to fill the view |
| `RepeatY` | `false` | Tile vertically to fill the view |
| `Scale` | `1` | Uniform scale applied to the image |
| `Opacity` | `1` | 0 is invisible and 1 is opaque |
| `Tint` | `Color.White` | Color multiplied with the image |
| `Visible` | `true` | Whether the layer is drawn |

---

## Things to Know

- The ECS render systems run before the scene's `OnRender`. A background drawn in `OnRender` therefore appears on top of sprites drawn by render systems. Draw it from a render system with `RenderOrder` set to `SystemRenderOrder.Background`, as above, so it ends up behind them.
- Draw it in the scene phase. `OnRenderOverlay` and `OnRenderUI` run with the camera cleared, so there is no camera to pass and the layers would not follow the world. See [Render Phases](viewport.md#render-phases).
- `Draw(context, camera)` throws `ArgumentNullException` when the camera is `null`. `IRenderer.Camera` can be `null`, so check it first, or pass a rectangle to the other overload.
- The camera's visible bounds include zoom and rotation, so a rotated or zoomed-out camera draws more tiles. Tiling is computed from those bounds, not from the window.
- A layer that does not repeat on an axis draws one tile on that axis and does not stretch. With `RepeatY` off and `ParallaxY` at 0, the image is pinned to the top of the view, so the sky has to be tall enough on its own.
- Each visible tile is one `DrawTexture` call. A small texture with both repeat flags on a large view produces many calls, so use large images that tile cleanly for repeating layers.
- Tile size is the texture size times `Scale`. The image is scaled from its top-left corner.
- A layer with `Visible` off or `Opacity` of 0 or less is skipped. `Opacity` multiplies the alpha of `Tint`, and the result is clamped.
- `ParallaxBackground` does not update itself. It is not a system and is not registered in DI. A background updated from a scene's `OnUpdate` keeps scrolling while the world is paused, and one updated from an update system pauses with the world.
- The layers hold the textures you give them. Textures from `IAssetLoader` are released when the scene unloads, so build the background in the scene that loads them.

---

## Related

- [Cameras](cameras.md): camera position, zoom and the visible bounds that drive the layers
- [Viewport & Virtual Resolution](viewport.md): render phases and the design resolution
- [Systems](../ecs/systems.md): render systems and `SystemRenderOrder`
- [Loading Assets](../assets/loading.md): loading textures, including nearest filtering for pixel art
- [Texture Atlasing](texture-atlasing.md): packing images into one texture
- [Rendering Tilemaps](../tilemaps/rendering.md): tile layers with their own parallax factors
- [What's New in 2.0](../whats-new/v-2.0.md)
