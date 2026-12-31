---
title: UIButton
description: Clickable button with per-state colors, nine-slice textures, icons, text effects, and keyboard focus
---

# UIButton

`UIButton` is the standard clickable control. It supports four visual states (normal, hover, pressed, disabled), nine-slice texture skinning per state, an optional icon, configurable text alignment, text outline and shadow, and keyboard focus.

Implements `IUIComponent` and `IAnchoredUIComponent`.

---

## Constructor

```csharp
var button = new UIButton("Play", new Vector2(100, 200), new Vector2(160, 48));
_canvas.Add(button);
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `text` | `string` | Label text rendered inside the button (default `""`) |
| `position` | `Vector2` | Screen-space top-left in pixels (default `(0, 0)`) |
| `size` | `Vector2?` | Width and height in pixels (default `UIButton.DefaultSize`, 120x40) |

---

## Events

```csharp
button.OnClick      += () => StartGame();
button.OnRightClick += () => OpenContextMenu();

button.OnHoverEnter += () => PlayHoverSound();
button.OnHoverExit  += () => { };

button.OnFocusGained += () => { };
button.OnFocusLost   += () => { };
```

| Event | Fires when |
|-------|-----------|
| `OnClick` | Left mouse button released over the button, or Enter/Space while focused |
| `OnRightClick` | Right mouse button released over the button |
| `OnHoverEnter` | Mouse cursor enters the button's bounds |
| `OnHoverExit` | Mouse cursor leaves the button's bounds |
| `OnFocusGained` | Button receives keyboard focus |
| `OnFocusLost` | Button loses keyboard focus |

---

## State properties

| Property | Type | Description |
|----------|------|-------------|
| `IsHovered` | `bool` | The mouse is over the button. Read-only, and `false` while the button is disabled |
| `IsPressed` | `bool` | The mouse is holding the button down. Read-only, and `false` while the button is disabled |
| `IsFocused` | `bool` | The button has keyboard focus. Read-only |
| `ForcePressed` | `bool` | Draws the button as pressed (default `false`) |

`ForcePressed` is for showing a press that does not come from the mouse, such as a keyboard shortcut or a gamepad button mirrored onto the on-screen button. It draws the pressed texture, color and `PressedContentOffset`. It does not raise `OnClick`, mouse input does not clear it, it has no effect while the button is disabled, and it does not change `IsPressed`.

```csharp
protected override void OnUpdate(GameTime gameTime)
{
	_jumpButton.ForcePressed = Input.IsKeyDown(Key.Space);
}
```

---

## Text properties

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `Text` | `string` | `""` | Label text |
| `Font` | `IFont?` | `null` | Custom font; `null` uses the renderer default |
| `TextColor` | `Color` | White | Label color |
| `TextAlignment` | `TextAlignment` | `Center` | `Left`, `Center`, or `Right` |
| `TextPadding` | `float` | `8` | Pixels from the edge when aligned Left or Right |
| `CenterOnCapHeight` | `bool` | `true` | Centers single-line text vertically on the capital letters instead of the line box |

!!! note "Changed in 2.0"
	Button text is now centered vertically on the cap height, so text in fonts with uneven ascent and descent no longer sits high or low. Multi-line text, or a font that reports no cap height, still uses the line box. Set `CenterOnCapHeight = false` to get the 1.x placement back.

### Outline and shadow

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `OutlineThickness` | `float` | `0` | Outline width in pixels; `0` draws no outline |
| `OutlineColor` | `Color` | Black | Outline color, used when `OutlineThickness` is above `0` |
| `ShadowOffset` | `Vector2?` | `null` | Drop shadow offset in pixels; `null` draws no shadow |
| `ShadowColor` | `Color` | `(0, 0, 0, 128)` | Shadow color, used when `ShadowOffset` is set |

```csharp
button.OutlineThickness = 2f;
button.OutlineColor     = new Color(20, 20, 40);
button.ShadowOffset     = new Vector2(1, 2);
```

---

## Icons

A button can draw a texture before its text, or on its own when `Text` is empty. The icon and text are placed as one group, so `TextAlignment` and `TextPadding` position the pair together.

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `Icon` | `ITexture?` | `null` | Icon texture |
| `IconSourceRect` | `Rectangle?` | `null` | Region of the texture to draw, for icons packed into an atlas; `null` draws the whole texture |
| `IconSize` | `Vector2?` | `null` | Size to draw at; `null` uses the source region (or texture) size |
| `IconTint` | `Color` | White | Tint applied while the button is enabled. A disabled button draws the icon grey |
| `IconSpacing` | `float` | `8` | Pixels between the icon and the text |
| `IconFlip` | `SpriteFlip` | `None` | `Horizontal`, `Vertical` or `Both` mirrors the icon, so one arrow image serves both directions |

```csharp
var nextBtn = new UIButton("Next", new Vector2(300, 400), new Vector2(140, 40))
{
	Icon        = await _assets.GetOrLoadTextureAsync("assets/ui/arrow.png"),
	IconSize    = new Vector2(16, 16),
	IconSpacing = 6f,
};

var backBtn = new UIButton("Back", new Vector2(150, 400), new Vector2(140, 40))
{
	Icon     = nextBtn.Icon,
	IconSize = new Vector2(16, 16),
	IconFlip = SpriteFlip.Horizontal,
};
```

### Content offsets

Textured buttons often have art where the face sits above or below the middle of the texture, and a pressed texture that sits lower than the idle one. Offsets move the text and icon to match.

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `NormalContentOffset` | `Vector2` | `(0, 0)` | Offset applied while the button is idle, hovered or disabled |
| `PressedContentOffset` | `Vector2` | `(0, 0)` | Offset applied while the button is pressed. It replaces `NormalContentOffset`, it does not add to it |

```csharp
button.NormalContentOffset  = new Vector2(0, -2);
button.PressedContentOffset = new Vector2(0, 1); // 3 px lower than idle
```

---

## Color properties

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `NormalColor` | `Color` | `(70, 70, 70)` | Idle fill color |
| `HoverColor` | `Color` | `(90, 90, 90)` | Fill color while the mouse hovers |
| `PressedColor` | `Color` | `(50, 50, 50)` | Fill color while held down |
| `DisabledColor` | `Color` | `(60, 60, 60, 180)` | Fill color when `Enabled = false` |
| `FocusColor` | `Color` | `(120, 180, 255)` | Border ring color when focused |

```csharp
button.NormalColor  = new Color(30, 60, 120);
button.HoverColor   = new Color(50, 90, 160);
button.PressedColor = new Color(20, 45, 90);
button.TextColor    = Color.White;
```

---

## Nine-slice textures

Texture overrides replace the solid color fills for each state. All states share the same `TextureBorder` insets and `TextureTint`.

| Property | Type | Description |
|----------|------|-------------|
| `NormalTexture` | `ITexture?` | Base texture for the idle state |
| `HoverTexture` | `ITexture?` | Hover state texture; falls back to `NormalTexture` |
| `PressedTexture` | `ITexture?` | Pressed state texture; falls back to `NormalTexture` |
| `DisabledTexture` | `ITexture?` | Disabled state texture; falls back to `NormalTexture` |
| `TextureBorder` | `NineSliceBorder` | Texel insets for the nine-slice cut |
| `TextureTint` | `Color` | Tint applied to whichever texture is active |

```csharp
button.NormalTexture  = await _assets.GetOrLoadTextureAsync("assets/ui/btn_normal.png");
button.HoverTexture   = await _assets.GetOrLoadTextureAsync("assets/ui/btn_hover.png");
button.PressedTexture = await _assets.GetOrLoadTextureAsync("assets/ui/btn_pressed.png");
button.TextureBorder  = new NineSliceBorder(8, 8, 8, 8); // left, top, right, bottom
```

You only need to supply the states you want to differentiate. Any state texture that is `null` falls back to `NormalTexture`.

!!! note "Changed in 2.0"
	A textured button no longer gets the 2 px grey border that a solid-color button has, since the texture carries its own edge. The keyboard and gamepad focus ring (`FocusColor`) still draws over a textured button while it is focused. If you added a border to a textured button's art to hide the old one, you can remove it.

---

## Keyboard focus

Focus is managed automatically by `UICanvas` via the Tab key. Pressing Enter or Space while a button is focused fires `OnClick`.

```csharp
button.TabIndex = 0; // lower = focused earlier
bool hasFocus   = button.IsFocused;
```

Set `Focusable = false` to keep a button out of keyboard and gamepad navigation. It still draws, hovers and fires `OnClick` from the mouse. Use this for buttons that only make sense with a pointer, or that should not be reachable with the D-pad. Unlike `Enabled = false`, it does not block clicks.

---

## Anchoring

```csharp
var btn = new UIButton("Quit", Vector2.Zero, new Vector2(100, 36))
{
	Anchor       = UIAnchor.BottomRight,
	AnchorOffset = new Vector2(-20, -20),
};
```

See [Positioning & Anchoring](positioning.md) for the full anchor reference.

---

## Disabling

```csharp
button.Enabled = false; // renders with DisabledColor, ignores all input
```

---

## Common patterns

### Confirm / cancel dialog buttons

```csharp
var ok     = new UIButton("OK",     new Vector2(160, 260), new Vector2(80, 32));
var cancel = new UIButton("Cancel", new Vector2(260, 260), new Vector2(80, 32));

ok.OnClick     += () => { Confirm(); _canvas.Remove(_dialogPanel); };
cancel.OnClick += () => { _canvas.Remove(_dialogPanel); };

ok.TabIndex     = 0;
cancel.TabIndex = 1;
```

### Icon button (no text)

```csharp
var closeBtn = new UIButton(string.Empty, new Vector2(440, 10), new Vector2(24, 24))
{
	Icon     = await _assets.GetOrLoadTextureAsync("assets/ui/close.png"),
	IconSize = new Vector2(12, 12),
};
```

The icon is centered in the button. To skin the button itself, set the state textures as well:

```csharp
closeBtn.NormalTexture = await _assets.GetOrLoadTextureAsync("assets/ui/close_normal.png");
closeBtn.HoverTexture  = await _assets.GetOrLoadTextureAsync("assets/ui/close_hover.png");
closeBtn.TextureBorder = new NineSliceBorder(0, 0, 0, 0);
```
