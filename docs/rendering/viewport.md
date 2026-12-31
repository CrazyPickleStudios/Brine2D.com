---
title: Viewport & Virtual Resolution
description: Draw at a fixed design resolution, scale it to any window, convert mouse positions, and choose between the scene, overlay and UI render phases
---

# Viewport & Virtual Resolution

A fixed design resolution lets you write the game once, at one size, and have it fit any window. You pick a width and height, draw at that size, and Brine2D scales the finished frame into the window with bars where the aspect ratios differ.

```csharp
builder.Services.AddLetterbox(1280, 720);
```

With that one call:

- All drawing happens at 1280x720, whatever the window size.
- `IRenderer.Width` and `Height` report 1280 and 720, including between frames, so a camera or `UICanvas` created while a scene loads gets the design size.
- `IInputContext.MousePosition` reports positions in that same 1280x720 space.
- Post-processing is enabled for you.

Without `AddLetterbox` nothing changes. The game draws at the window size, and every conversion described below returns its input unchanged.

---

## Scale Modes

`ViewportScaleMode` controls how the design image fits the window.

| Mode | Result |
|------|--------|
| `Fit` | Largest uniform scale that fits entirely inside the window. Bars fill the rest. Nothing is cropped or distorted. This is the default |
| `IntegerFit` | Largest whole-number scale that fits. Every game pixel becomes the same number of screen pixels. Falls back to `Fit` while the window is smaller than the design resolution |
| `Stretch` | Fills the window. No bars, but the picture is distorted when the aspect ratios differ |
| `Fill` | Uniform scale that covers the window. No bars and no distortion, but the edges of the design image can be cropped |

`ViewportScaleFilter` controls how the image is sampled while scaling.

| Filter | Use for |
|--------|---------|
| `Linear` | Smooth bilinear filtering. High-resolution art and non-integer scales. This is the default |
| `Nearest` | Hard pixel edges. Pair it with `IntegerFit` for pixel art |

Set both when you register the viewport:

```csharp
builder.Services.AddLetterbox(320, 180, o =>
{
	o.BarColor    = Color.Black;
	o.ScaleMode   = ViewportScaleMode.IntegerFit;
	o.ScaleFilter = ViewportScaleFilter.Nearest;
});
```

Or change them at runtime through `IViewport`. The change applies on the next frame.

```csharp
public class SettingsScene : Scene
{
	private readonly IViewport _viewport;

	public SettingsScene(IViewport viewport) => _viewport = viewport;

	private void UsePixelPerfect()
	{
		_viewport.ScaleMode   = ViewportScaleMode.IntegerFit;
		_viewport.ScaleFilter = ViewportScaleFilter.Nearest;
	}
}
```

---

## IViewport

Inject `IViewport` anywhere you need the design size or a coordinate conversion.

| Member | Description |
|--------|-------------|
| `IsFixedResolution` | `true` when `AddLetterbox` is configured |
| `DesignWidth`, `DesignHeight`, `DesignSize` | The area the game draws in. The window size when there is no fixed resolution |
| `ScaleMode`, `ScaleFilter` | Settable at runtime |
| `Layout` | Where the game image sits inside the window right now |
| `WindowToDesign(Vector2)` | Window position to design position. Outside the design area when the position is over a bar |
| `DesignToWindow(Vector2)` | Design position to window position |
| `WindowToDesignDelta(Vector2)` | Window movement to design movement |
| `TryWindowToDesign(Vector2, out Vector2)` | Like `WindowToDesign`, but returns `false` over a bar |

The conversions account for bars and for high pixel density displays.

---

## Mouse Input

Under a fixed resolution the mouse reports design coordinates. `MousePosition`, `MouseDelta`, `MouseMovedEvent` and the mouse button events all use the same space you draw in, so `UICanvas`, `Camera2D.ScreenToWorld` and your own hit tests work at any window size without conversion.

| Member | Description |
|--------|-------------|
| `MousePosition` | Cursor position in design coordinates |
| `WindowMousePosition` | Raw window position |
| `IsMouseInViewport` | `true` when the cursor is over the game image instead of a bar |

```csharp
if (Input.IsMouseInViewport && Input.IsMouseButtonPressed(MouseButton.Left))
{
	var design = Input.MousePosition;   // already in the space you draw in
	var window = Input.WindowMousePosition;
}
```

`IInputContext.SetTextInputArea` also takes design coordinates under a fixed resolution and converts them for the platform.

---

## ViewportLayout

`IViewport.Layout` is a `ViewportLayout`, a record struct that describes the placement.

| Member | Description |
|--------|-------------|
| `Source` | The visible part of the design image. All of it, except in `Fill`, which crops |
| `Destination` | The window rectangle the image is drawn into. Anything outside is a bar |
| `Scale` | Window pixels per design pixel on each axis |
| `VisibleDesignBounds` | The part of design space the whole window covers, bars included |
| `IsValid` | `false` for a zero-sized output, such as a minimized window |

`VisibleDesignBounds` is larger than the design area when bars are showing, and smaller under `Fill`. Use it to anchor interface to the window edges instead of the game image.

`ViewportLayout.Compute` builds a layout from a design size, an output size and a scale mode. It is a pure function, so you can use it in tests without a window.

---

## Render Phases

Under a fixed resolution a frame has four stages. The scene stage draws into the design image. Overlay content draws on that image after post-processing. The UI stage draws after the image has been scaled into the window.

```mermaid
graph LR
	A["Scene<br/>World.Render, OnRender"] --> B["Post-processing<br/>design resolution"]
	B --> C["Overlay<br/>OnRenderOverlay, transitions"]
	C --> D["Scaled into window"]
	D --> E["UI<br/>OnRenderUI, native resolution"]

	style A fill:#2d5016,stroke:#4ec9b0,stroke-width:2px,color:#fff
	style B fill:#4a2d4a,stroke:#c586c0,stroke-width:2px,color:#fff
	style C fill:#3d3d2a,stroke:#dcdcaa,stroke-width:2px,color:#fff
	style D fill:#1e3a5f,stroke:#569cd6,stroke-width:2px,color:#fff
	style E fill:#1e3a5f,stroke:#569cd6,stroke-width:2px,color:#fff
```

| Phase | Callback | Resolution | Camera | Use for |
|-------|----------|------------|--------|---------|
| Scene | `OnRender`, ECS render systems | Design | Set | The game world |
| Overlay | `OnRenderOverlay` | Design | Cleared | HUD and debug text that should not be grayscaled or blurred by a scene effect |
| UI | `OnRenderUI` | Window | Cleared | Interface that should stay sharp at any window size |

### Overlay

`OnRenderOverlay` runs after scene post-processing. A grayscale or blur effect applies to the world but not to what you draw here. It is drawn into the design image, so it is scaled with the game and looks soft in a window much larger than the design resolution. Scene transitions also render in this phase.

```csharp
protected override void OnRenderOverlay(GameTime gameTime)
{
	Renderer.DrawText($"FPS: {_fps:0}", 8, 8, Color.White);
}
```

### UI

`OnRenderUI` runs after the scaled image is presented. It still takes design coordinates and receives design-space mouse input, but rasterizes at the window's native resolution, so text and lines stay sharp. It can draw over the bars, which makes `Layout.VisibleDesignBounds` the right reference for anchoring to the window edges.

```csharp
protected override void OnRenderUI(GameTime gameTime)
{
	var bounds = _viewport.Layout.VisibleDesignBounds;
	Renderer.DrawText($"Score: {_score}", bounds.X + 16, bounds.Y + 16, Color.White);
}
```

A scene's `UICanvas` is rendered in this phase before `OnRenderUI` runs, so anything you draw in `OnRenderUI` appears over the canvas. See [Canvas](../ui/canvas.md).

Things to know about the UI phase:

- Without a fixed design resolution, `OnRenderUI` behaves like `OnRenderOverlay`.
- Scissor rectangles are mapped to output pixels and clamped to the window. Clipping content into the left or top bars is not supported.
- While the window is being resized, text keeps its previous scale until the window has been steady for a few frames, so glyphs are not re-rasterized on every frame of a drag.
- `IRenderer.BeginUIPhase()` is a default interface method, so custom renderers keep compiling.

### Drawing after ApplyPostProcessing

If you call `ApplyPostProcessing()` yourself, drawing afterwards lands on the post-processed design image, in design coordinates. `EndFrame` applies post-processing on its own, with a warning, if you never called it.

---

## Scissor Rectangles

Under a fixed resolution, scissor rectangles are clamped to the design size instead of the window size.

---

## Related Topics

- [Post-Processing](post-processing.md#letterbox)
- [Cameras](cameras.md)
- [Mouse Input](../input/mouse.md)
- [Scene Transitions](../scenes/transitions.md)
- [v1.3 Release Notes](../whats-new/v-1.3.md)
