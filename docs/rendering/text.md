---
title: Text & Unicode
description: Draw text in any script with font fallback, color emoji, bold and italic faces, and IME input in Brine2D
---

# Text & Unicode

Brine2D shapes and rasterizes text with SDL_ttf's GPU text engine, which uses HarfBuzz for shaping and FreeType for glyphs. Any script a font covers draws correctly, at any size, without a pre-built glyph atlas.

```csharp
Renderer.DrawText("Hello, 世界, مرحبا, Привет 🎮", 10, 10, Color.White);
```

---

## What Draws Correctly

- Chinese, Japanese, Korean, Cyrillic, Greek, accented Latin, and characters outside the Basic Multilingual Plane.
- Arabic and Hebrew, drawn right to left.
- Indic scripts, with their ligatures and joined forms.
- Color emoji, when a color emoji font is available.

A line that mixes scripts is split into runs, and each run is shaped by its own rules. Glyphs are rasterized at the size you ask for instead of scaling a bitmap atlas, so text stays crisp at every size.

The font still has to contain the characters. When it does not, the renderer falls back to the next font in the chain.

---

## Fallback Fonts

The default font covers Latin, Greek and Cyrillic. Characters it lacks (CJK, Arabic, Hebrew, Thai, other Indic scripts, symbols, emoji) are drawn from a fallback chain. Fonts you list come first, then fonts installed on the operating system.

```csharp
builder.Configure(options =>
{
	options.Rendering.FallbackFontPaths.Add("assets/fonts/NotoSansJP-Regular.otf");
	options.Rendering.UseSystemFallbackFonts = true;
	options.Rendering.Language = "ja";
});
```

| Option | Default | Description |
|--------|---------|-------------|
| `FallbackFontPaths` | empty | Fonts to bundle with your game, tried in order before system fonts. Use it to guarantee coverage or to pick a regional CJK variant. A path that cannot be loaded is skipped with a warning |
| `UseSystemFallbackFonts` | `true` | Appends fonts installed on Windows, macOS and Linux. Turn it off when the output must be identical on every machine |
| `Language` | `null` | A BCP 47 tag such as `ja`, `ko`, `zh-Hans` or `zh-Hant`. Sets the shaping language and puts the matching system CJK font first, so shared Han characters use the regional glyph forms |
| `InlineImeComposition` | `true` | Draw the input method's in-progress composition inside text fields. See [IME](#ime-composition) |

A relative path in `FallbackFontPaths` resolves against `AssetOptions.BasePath`, which defaults to `AppContext.BaseDirectory`, so it finds fonts copied to the output folder whatever the working directory is. A rooted path is used as given.

!!! note "Changed in 2.0"
	Relative fallback font paths used to resolve against the working directory. A game that relied on that must copy its fonts to the output folder or set `AssetOptions.BasePath`.

`IRenderer.SetDefaultFont` updates the fallback chain along with the default font.

!!! tip "Bundling fonts"
	System fonts differ between machines, and a Linux install may have no CJK font at all. If your game needs a script, ship a font that covers it and list it in `FallbackFontPaths`.

---

## Color Emoji

Emoji draw in color when a color emoji font is installed or listed in `FallbackFontPaths`.

---

## Bold and Italic

The built-in font is Noto Sans. Regular, Bold, Italic and Bold Italic are embedded, so `[b]`, `[i]`, `[b][i]` and `TextStyle` use real faces instead of slanting or thickening the regular one.

For a font you load yourself, supply the faces with `SDL3Font.SetStyleVariants`:

```csharp
var regular = (SDL3Font)await _assets.GetOrLoadFontAsync("assets/fonts/ui.ttf", size: 16, ct);
var bold    = (SDL3Font)await _assets.GetOrLoadFontAsync("assets/fonts/ui-bold.ttf", size: 16, ct);
var italic  = (SDL3Font)await _assets.GetOrLoadFontAsync("assets/fonts/ui-italic.ttf", size: 16, ct);

regular.SetStyleVariants(bold, italic);
```

The parameters are `bold`, `italic` and `boldItalic`, and any of them can be omitted. A style without a face is synthesized from the regular font.

---

## Choosing a Font Per Draw

`TextRenderOptions.Font` and `TextRun.Font` are honored when drawing and measuring. A different font for one string does not need `SetDefaultFont`:

```csharp
Renderer.DrawText("Score", 10, 10, new TextRenderOptions
{
	Font = _headingFont,
	Color = Color.Gold
});
```

---

## Wrapping

Set `TextRenderOptions.MaxWidth` to wrap. Wrapping understands CJK text:

- Chinese and Japanese break between characters.
- Closing punctuation and opening brackets stay with their neighbors.
- Korean and Latin wrap at spaces.
- A word wider than `MaxWidth` is split instead of overflowing.

---

## Outlines

`OutlineThickness` and `OutlineColor` draw an outline around text, including shadows and markup runs.

```csharp
Renderer.DrawText("Boss Fight", 100, 100, new TextRenderOptions
{
	FontSize = 32f,
	OutlineThickness = 2f,
	OutlineColor = Color.Black
});
```

Before 1.3 these properties had no effect.

---

## Text Metrics

`IRenderer.GetTextMetrics(TextRenderOptions)` returns a `TextMetrics` with the font's `Ascent`, `CapHeight` and `LineHeight` in pixels at the size in the options. It returns `null` from a renderer that cannot measure fonts, and `CapHeight` is zero when the font does not report one.

`TextMetrics.CapCenteredTop(centerY)` gives the top of a single line that puts the middle of the capital letters at `centerY`. [Buttons](../ui/button.md) and [labels](../ui/label.md) use it to centre text on the capitals instead of the line box.

---

## Performance

- Drawing and measuring plain text does not allocate per call. Layout storage is reused.
- Shaped text is cached. The cache evicts the least recently used entries, so text that changes every frame, such as a live counter or a timer, does not force the whole cache to be rebuilt.

---

## Text Input and IME

`UITextInput` and `UITextArea` edit whole characters. Arrow keys, Backspace, Delete, click placement, selection, undo and password masking treat an emoji, a surrogate pair or a letter with combining marks as one unit.

- `MaxLength` counts those units, so a limit of 10 means ten visible characters.
- `CharacterFilter` accepts a character only if it accepts every code unit in it.

See [Text Input & Area](../ui/text-input.md).

### IME Composition

When a player types Chinese, Japanese or Korean, the input method builds the character in steps. Both text fields draw that in-progress composition underlined at the caret, with the caret inside it. The candidate list is still drawn by the operating system.

A focused field tells the platform where its caret is through `IInputContext.SetTextInputArea(Rectangle, float)`, so the candidate window appears next to the text. It is a default interface member, so a custom `IInputContext` keeps compiling.

For a custom text widget, read the composition yourself:

```csharp
string composing = Input.ImeComposition;
int cursor       = Input.ImeCompositionCursor;   // UTF-16 code units into ImeComposition
```

Set `RenderingOptions.InlineImeComposition = false` to let the system draw the composition instead. `ImeComposition` is only filled while the option is on.

---

## Platform Requirements

Windows needs nothing extra. Linux and macOS need the system HarfBuzz and FreeType libraries. See [Installation](../getting-started/installation.md#platform-setup) for the package names.

---

## Known Limitations

- Bidirectional reordering is applied within one text run, not across `[color]` or `[size]` boundaries. It is also simplified: there are no nested embedding levels and no bracket pairing.
- Color emoji edges can show a faint dark fringe because the glyph bitmaps are premultiplied.
- The IME candidate list is drawn by the operating system.
- Ctrl+Arrow word movement in text fields breaks at whitespace only, and in right-to-left text the caret follows logical order rather than visual order.

---

## FontAtlas and FontGlyph

`FontAtlas` and `FontGlyph` are obsolete. The engine no longer builds font atlases, and both types will be removed in a future release.

---

## Related Topics

- [GPU Renderer](gpu-renderer.md#text-rendering)
- [Label](../ui/label.md)
- [Text Input & Area](../ui/text-input.md)
- [Configuration](../getting-started/configuration.md)
- [v1.3 Release Notes](../whats-new/v-1.3.md)
