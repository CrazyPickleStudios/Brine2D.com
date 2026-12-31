---
title: Label & Rich Text
description: UILabel and UIRichTextLabel: static text, alignment, wrapping, outlines, shadows, and markup
---

# Label & Rich Text

Brine2D provides two text components:

- **`UILabel`**: plain text, fast, minimal properties
- **`UIRichTextLabel`**: markup/BBCode support, alignment, line-spacing, outline, drop shadow

Both implement `IUIComponent` and `IAnchoredUIComponent`.

---

## UILabel

### Constructor

```csharp
var label = new UILabel("Score: 0", new Vector2(20, 20));
_canvas.Add(label);
```

`Size` is estimated at construction time and updated accurately on the first `Render` call.

Labels draw any script the font covers, and characters the font lacks come from the fallback chain, including color emoji. `MaxWidth` wrapping understands CJK text. See [Text & Unicode](../rendering/text.md).

### Properties

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `Text` | `string` | `""` | Text to display |
| `Color` | `Color` | White | Text color |
| `Font` | `IFont?` | `null` | Custom font; `null` uses the renderer default |
| `MaxWidth` | `float` | `0` | Pixel width at which text wraps; `0` = no wrapping, except in a fixed-size label (see below) |
| `Size` | `Vector2` | text size | Setting it makes the label a fixed box that alignment works inside |
| `AutoSize` | `bool` | `true` | `true` while the label sizes itself to its text. Set it to `false` to keep the current `Size` as a fixed box |
| `TextAlignment` | `TextAlignment` | `Left` | `Left`, `Center` or `Right` inside the box |
| `VerticalAlignment` | `VerticalAlignment` | `Top` | `Top`, `Middle` or `Bottom` inside the box |
| `CenterOnCapHeight` | `bool` | `true` | With `VerticalAlignment.Middle`, centers single-line text on the capital letters instead of the line box |
| `OutlineThickness` | `float` | `0` | Outline width in pixels; `0` draws no outline |
| `OutlineColor` | `Color` | Black | Outline color |
| `ShadowOffset` | `Vector2?` | `null` | Drop shadow offset; `null` disables the shadow |
| `ShadowColor` | `Color` | `(0, 0, 0, 128)` | Shadow color |

### Alignment and fixed size

A label whose `Size` is never set measures its text on every render and sizes itself to fit, as it always has. `TextAlignment` and `VerticalAlignment` have nothing to align against in that mode.

Setting `Size` turns the label into a fixed box (and `AutoSize` reports `false`). The text is then aligned inside that box. Text wraps at `MaxWidth`, or at the width of the box when `MaxWidth` is `0`. If `MaxWidth` is set and is wider than the box, the box width is used.

```csharp
var title = new UILabel("Game Over", new Vector2(0, 0))
{
	Size              = new Vector2(400, 60),
	TextAlignment     = TextAlignment.Center,
	VerticalAlignment = VerticalAlignment.Middle,
	Anchor            = UIAnchor.MiddleCenter,
};
_canvas.Add(title);
```

Set `AutoSize = true` to go back to sizing from the text.

`CenterOnCapHeight` only matters with `VerticalAlignment.Middle`. It centers single-line text on the capital letters, which looks right in fonts whose ascent and descent are uneven. Multi-line text, or a font that reports no cap height, is centered on the line box. Set it to `false` to always use the line box.

### Outline and shadow

```csharp
var score = new UILabel("1200", new Vector2(20, 20))
{
	OutlineThickness = 2f,
	OutlineColor     = Color.Black,
	ShadowOffset     = new Vector2(2, 2),
};
```

The shadow is only drawn when `ShadowOffset` is set, and the outline only when `OutlineThickness` is above `0`.

### Click event

```csharp
label.OnClick += () => Debug.Log("Label clicked");
```

Labels support a single `OnClick` event. This lets you use a label as a lightweight link or interactive element without the visual chrome of a button.

### Example: HUD score counter

```csharp
var scoreLabel = new UILabel("Score: 0", Vector2.Zero)
{
	Color  = Color.White,
	Font   = _hudFont,
	Anchor = UIAnchor.TopRight,
	AnchorOffset = new Vector2(-20, 20),
};
_canvas.Add(scoreLabel);

// Update each frame
scoreLabel.Text = $"Score: {_score}";
```

---

## UIRichTextLabel

### Constructor

```csharp
var rtl = new UIRichTextLabel("[color=#FF4444]Warning:[/color] low health", new Vector2(20, 50));
_canvas.Add(rtl);
```

### Properties

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `Text` | `string` | `""` | Markup text |
| `Color` | `Color` | White | Default text color where no tag overrides |
| `Font` | `IFont?` | `null` | Custom font |
| `MaxWidth` | `float` | `0` | Wrap width; `0` = no wrapping, except in a fixed-size label (see below) |
| `MaxHeight` | `float` | `0` | Height constraint for vertical alignment; `0` = no constraint. Ignored in a fixed-size label |
| `Size` | `Vector2` | text size | Setting it makes the label a fixed box that alignment works inside |
| `AutoSize` | `bool` | `true` | `true` while the label sizes itself to its text. Set it to `false` to keep the current `Size` as a fixed box |
| `HorizontalAlign` | `TextAlignment` | `Left` | `Left`, `Center`, or `Right` within the box, or within `MaxWidth` when there is no fixed size |
| `VerticalAlign` | `VerticalAlignment` | `Top` | `Top`, `Middle`, or `Bottom` within the box, or within `MaxHeight` when there is no fixed size |
| `CenterOnCapHeight` | `bool` | `true` | In a fixed box with `VerticalAlign.Middle`, centers single-line text on the capital letters instead of the line box |
| `LineSpacing` | `float` | `1.2` | Line height multiplier |
| `OutlineThickness` | `float` | `0` | Outline width in pixels; `0` draws no outline |
| `OutlineColor` | `Color` | Black | Outline color |
| `ShadowOffset` | `Vector2?` | `null` | Drop-shadow offset; `null` disables the shadow |
| `ShadowColor` | `Color` | `(0,0,0,128)` | Shadow color |
| `MarkupParser` | `IMarkupParser?` | `null` | Custom markup parser; `null` = renderer BBCode default |

### Fixed box

Setting `Size` on a rich text label makes it a fixed box, so you do not need `MaxWidth` or `MaxHeight` to align it. `HorizontalAlign` and `VerticalAlign` position the text inside the box. Text wraps at `MaxWidth`, or at the width of the box when `MaxWidth` is `0`, and it is never clipped: `MaxHeight` is ignored in a fixed box, and text taller than the box runs past it.

A label whose `Size` is never set sizes itself to its text exactly as before, and `MaxWidth` and `MaxHeight` work as they did in 1.x.

With `VerticalAlign.Middle`, single-line text is centered on its capital letters, using the metrics of the label's font. Inline `[size=N]` markup can change the text size mid-line, and the font metrics no longer describe that line. Set `CenterOnCapHeight = false` to center on the line box instead.

### Markup tags (BBCode)

Tags are parsed by the renderer's built-in BBCode parser by default.

| Tag | Example | Effect |
|-----|---------|--------|
| `[color=#rrggbb]` | `[color=#FF0000]red[/color]` | Inline color |
| `[size=N]` | `[size=32]big[/size]` | Inline font size |
| `[b]` | `[b]bold[/b]` | Bold |
| `[i]` | `[i]italic[/i]` | Italic |
| `[u]` | `[u]underline[/u]` | Underline |
| `[s]` | `[s]strikethrough[/s]` | Strikethrough |

### Example: styled tooltip body

```csharp
var body = new UIRichTextLabel(
	"[b]Fireball[/b]\n[color=#AAAAAA]Deals [color=#FF6600]50[/color] fire damage.[/color]",
	new Vector2(10, 10))
{
	MaxWidth        = 200f,
	LineSpacing     = 1.3f,
	ShadowOffset    = new Vector2(1, 1),
	ShadowColor     = new Color(0, 0, 0, 160),
};
```

### Example: centred header

```csharp
var header = new UIRichTextLabel("Game Over", new Vector2(0, 0))
{
	Font             = _titleFont,
	Color            = Color.White,
	Size             = new Vector2(400, 60),
	HorizontalAlign  = TextAlignment.Center,
	VerticalAlign    = VerticalAlignment.Middle,
	OutlineThickness = 2f,
	Anchor           = UIAnchor.MiddleCenter,
};
```

---

## Choosing between the two

| Scenario | Use |
|----------|-----|
| HUD counter, name tag, static caption | `UILabel` |
| Inline color or style variation | `UIRichTextLabel` |
| Multi-line wrapped paragraph | `UIRichTextLabel` with `MaxWidth` |
| Tooltip body with formatting | `UIRichTextLabel` |
| Performance-critical list rows | `UILabel` (lighter) |
