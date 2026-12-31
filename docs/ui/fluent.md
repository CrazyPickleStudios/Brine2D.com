---
title: Fluent UI Helpers
description: Chainable extension methods for configuring UI components and building hierarchies as a single expression
---

# Fluent UI Helpers

The `Brine2D.UI` namespace includes extension methods that let you configure a component and add it to its parent in one chained expression. They are sugar over existing properties: nothing here changes rendering or input behavior, so object initializers and the plain `AddChild` calls keep working.

---

## Configuring any component

These work on every `IUIComponent` and return the component, so calls chain.

| Method | Sets |
|--------|------|
| `Named(name)` | `Name` |
| `At(x, y)` / `At(position)` | `Position` |
| `Sized(width, height)` / `Sized(size)` | `Size` |
| `Visible(bool)` / `Hidden()` | `Visible` |
| `Enabled(bool)` / `Disabled()` | `Enabled` |
| `WithZOrder(z)` | `ZOrder` |
| `WithTabIndex(i)` | `TabIndex` |
| `WithTooltip(tooltip)` | `Tooltip` |
| `Configure(c => ...)` | Runs any code against the component, for members or events with no helper |

```csharp
var play = new UIButton("Play")
	.Named("PlayButton")
	.Sized(160, 40)
	.WithTabIndex(0)
	.Configure(b => b.OnClick += StartGame);
```

There are no dedicated helpers for newer properties such as `TextAlignment`, `OutlineThickness`, `Icon` or `Alignment`. Set them in an object initializer or with `Configure`.

`Sized` assigns `Size`, so on a `UILabel` or `UIRichTextLabel` it turns the label into a fixed box that its alignment works inside. See [Label & Rich Text](label.md#alignment-and-fixed-size).

---

## Anchoring

`AnchorTo` sets `Anchor` and `AnchorOffset` together on any `IAnchoredUIComponent`:

```csharp
var title = new UILabel("Brine2D")
	.AnchorTo(UIAnchor.TopCenter, 0, 24);

var quit = new UIButton("Quit")
	.AnchorTo(UIAnchor.BottomRight, new Vector2(-16, -16));
```

See [Positioning & Anchoring](positioning.md) for how anchors resolve.

---

## Building hierarchies

`With` adds a child and returns the **parent**, so a tree reads top to bottom. `AddChild` adds a child and returns the **child**, so you can keep a reference to it. Both take an optional `configure` action that runs before the child is added.

They are available on `UIPanel`, `UIStackPanel` and `UIGrid`. On `UICanvas` the pair is `With` and `AddComponent`.

```csharp
UILabel livesLabel = null!;

var hud = new UIPanel(new Vector2(16, 16), new Vector2(220, 64))
	.With(new UIImage(heartTexture, new Vector2(8, 8), new Vector2(24, 24)))
	.With(new UILabel("Lives", new Vector2(40, 12)), l => livesLabel = l);

_canvas.With(hud);
```

Use `AddChild` or `AddComponent` when you only want the child back:

```csharp
var score = _canvas.AddComponent(new UILabel("0").At(16, 16));
```

---

## Image, label and progress bar helpers

Chainable helpers for the leaf components that HUD elements are usually made from.

| Type | Methods |
|------|---------|
| `UIImage` | `WithTint`, `WithAlpha`, `WithSourceRect`, `MaintainAspect`, `WithRotation` |
| `UILabel` | `WithColor`, `WithFont`, `WithMaxWidth` |
| `UIProgressBar` | `WithColors(fill, background?)`, `WithRange(min, max)`, `WithDirection`, `WithLabel(text, color?)` |

```csharp
var health = new UIProgressBar(new Vector2(16, 48), new Vector2(200, 16))
	.WithColors(Color.Red, new Color(40, 0, 0))
	.WithRange(0, 100)
	.Named("HealthBar");
```

---

## Pinning an edge while resizing

An anchored component whose size changes can drift, because size-aware anchors such as `MiddleCenter` and `BottomRight` move the component's origin when `Size` changes. A bar that drains from one side needs one edge to stay put.

`PinAnchor()` captures the component's current size and `AnchorOffset` as the full-size baseline and returns a handle. `Resize(newSize)` then changes the size and recomputes `AnchorOffset` so the **leading edge** (left for horizontal bars, top for vertical) stays fixed. `PinTrailingEdge()` does the same for the **trailing edge** (right or bottom), for example a resource orb that drains from the top.

```csharp
var fill = new UIImage(barTexture, Vector2.Zero, new Vector2(200, 16))
	.AnchorTo(UIAnchor.BottomCenter, 0, -24)
	.PinAnchor();

void OnHealthChanged(float current, float max)
{
	fill.Resize(new Vector2(200f * current / max, 16f));
}
```

`Resize` returns the component, so you can keep chaining.

### Doing the math yourself

`UIAnchorResolver` is public. Custom components can call the same calculations the helpers use:

```csharp
Vector2 offset = UIAnchorResolver.ComputePinnedLeadingEdgeOffset(
	anchor, baseOffset, baseSize, currentSize);

Vector2 trailing = UIAnchorResolver.ComputePinnedTrailingEdgeOffset(
	anchor, baseOffset, baseSize, currentSize);
```

---

## Related Topics

- [Positioning & Anchoring](positioning.md)
- [Panel, Stack & Grid](layout.md)
- [UICanvas](canvas.md)
- [Custom UI](custom.md)
