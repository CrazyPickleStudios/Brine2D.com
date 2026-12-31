---
title: World Labels
description: UIWorldLabel and IUIWorldComponent: project world-space positions to screen-space UI
---

# World Labels

`UIWorldLabel` renders text that is anchored to a 2D world position. Each frame the canvas projects the `WorldPosition` through `UICanvas.WorldCamera` to compute the screen position. Typical uses: floating name tags, damage numbers, waypoint markers, health bars above enemies.

---

## Setup

### Assign a camera

```csharp
_canvas.WorldCamera = _gameCamera; // ICamera
```

The camera must be set for projection to work. When `WorldCamera` is `null`, world components are rendered at their last assigned `Position` (screen-space fallback).

### Add a world label

```csharp
var label = new UIWorldLabel
{
	WorldPosition = new Vector2(10f, 5f),
	Text          = "Enemy",
	TextColor     = Color.Red,
};
_canvas.AddWorldComponent(label);

// Remove later
_canvas.RemoveWorldComponent(label);
```

World components do **not** go through `UICanvas.Add`. Use `AddWorldComponent` and `RemoveWorldComponent`.

---

## Properties

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `WorldPosition` | `Vector2` | `(0,0)` | Anchor point in world space |
| `ScreenOffset` | `Vector2` | `(0,0)` | Pixel offset added after projection (e.g. lift the label above an entity) |
| `CullWhenOffScreen` | `bool` | `true` | Skip rendering when the projected position is outside the viewport |
| `Text` | `string` | `""` | Label text |
| `TextColor` | `Color` | White | Text color |
| `Font` | `IFont?` | `null` | Custom font |
| `MaxWidth` | `float` | `0` | Wrap width; `0` = no wrap |
| `Alignment` | `TextAlignment` | `Left` | Where the text sits relative to the projected point: `Left` starts at it, `Center` centers on it, `Right` ends at it |

---

## Outline and shadow

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `OutlineThickness` | `float` | `0` | Outline width in pixels; `0` draws no outline |
| `OutlineColor` | `Color` | Black | Outline color |
| `ShadowOffset` | `Vector2?` | `null` | Drop shadow offset; `null` disables the shadow |
| `ShadowColor` | `Color` | `(0,0,0,128)` | Shadow color |

A light outline keeps a name tag readable over a busy scene without a background box.

---

## Background and border

When `BackgroundPadding > 0` a filled rectangle is drawn behind the text. It follows the aligned text, and so does `Contains`:

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `BackgroundPadding` | `float` | `0` | Interior padding; `0` = no background |
| `BackgroundColor` | `Color` | `(0,0,0,160)` | Background fill |
| `BorderColor` | `Color?` | `null` | Optional border color; `null` = no border |
| `BorderThickness` | `float` | `1` | Border width in pixels |

---

## Centering the label

The projection gives the world point's screen coordinate. Set `Alignment` to place the text relative to that point:

```csharp
// Centered on the entity, lifted 40 px above it
label.Alignment    = TextAlignment.Center;
label.ScreenOffset = new Vector2(0f, -40f);
```

`Left` (the default) starts the text at the point, `Center` centers it on the point and `Right` ends it at the point. The background, border and `Contains` hit test follow the aligned text.

When `MaxWidth` is set and the text wraps, the whole `MaxWidth` block is placed on the point, and each line aligns inside it the same way.

!!! note "Changed in 2.0"
	Before `Alignment`, centering needed a hand-measured offset such as `ScreenOffset = new Vector2(-label.Size.X / 2f, -40f)`. Use `Alignment = TextAlignment.Center` instead and keep `ScreenOffset` for the vertical lift.

---

## Updating labels each frame

```csharp
// In your game loop / entity update:
_nameLabel.WorldPosition = _enemy.Position;
_nameLabel.Text          = $"{_enemy.Name} ({_enemy.Health} HP)";
```

---

## Example: floating name tags

```csharp
var nameLabel = new UIWorldLabel
{
	Text              = player.Name,
	TextColor         = Color.White,
	Alignment         = TextAlignment.Center,
	OutlineThickness  = 1f,
	BackgroundPadding = 4f,
	BackgroundColor   = new Color(0, 0, 0, 140),
	ScreenOffset      = new Vector2(0f, -40f),
	CullWhenOffScreen = true,
};
_canvas.AddWorldComponent(nameLabel);
_canvas.WorldCamera = _mainCamera;

// Update each frame
nameLabel.WorldPosition = player.Position;
```

---

## Example: damage numbers

```csharp
void ShowDamage(Vector2 worldPos, int damage)
{
	var dmg = new UIWorldLabel
	{
		WorldPosition    = worldPos,
		ScreenOffset     = new Vector2(0f, -30f),
		Alignment        = TextAlignment.Center,
		Text             = $"-{damage}",
		TextColor        = new Color(255, 80, 80),
		OutlineThickness = 2f,
		CullWhenOffScreen = true,
	};
	_canvas.AddWorldComponent(dmg);

	// Tween upward and fade out then remove
	var tween = new UITween(0f, 1f, 0.8f, t =>
	{
		dmg.WorldPosition  = worldPos + new Vector2(0f, -t * 40f);
		dmg.TextColor      = new Color(255, 80, 80, (byte)(255 * (1f - t)));
	});
	tween.OnComplete += () => _canvas.RemoveWorldComponent(dmg);
	_canvas.StartTween(tween);
}
```

---

## IUIWorldComponent

`UIWorldLabel` implements `IUIWorldComponent`. If you need a custom world-space component, implement this interface:

```csharp
public interface IUIWorldComponent : IUIComponent
{
	Vector2 WorldPosition { get; set; }
	Vector2 ScreenOffset  { get; set; }
	bool    CullWhenOffScreen { get; set; }
}
```

Register custom world components the same way: `_canvas.AddWorldComponent(myComponent)`.
