---
title: What's New in Brine2D
description: Release history, changelogs, and version information for Brine2D
---

# What's New in Brine2D

Release history and version information for Brine2D.

---

## Latest Release

### [v2.0](v-2.0.md), 2026-12-31

Engine-managed UI canvases, world pause, save data, timers, curves and parallax backgrounds, aligned and outlined UI text, icon buttons, asset paths that resolve against the output folder, texture atlases in manifests and in headless mode.

[:octicons-arrow-right-24: Release notes](v-2.0.md)

---

## Release History

| Version | Release Date | Highlights |
|---------|--------------|------------|
| **[v2.0](v-2.0.md)** | 2026-12-31 | Engine-managed UI canvas, world pause, save data, timers, curves, parallax, asset base path, headless atlases |
| **[v1.3](v-1.3.md)** | 2026-12-26 | Unicode text, font fallback, fixed resolution viewport, overlay and UI render phases |
| **[v1.2](v-1.2.md)** | 2026-12-19 | Fluent UI helpers, continuous collision crash fix, texture atlas fixes |
| **[v1.1.1](v-1.1.1.md)** | 2026-09-05 | Fix: default camera respects letterbox design resolution |
| **[v1.1](v-1.1.md)** | 2026-09-04 | Physics on by default, lazy sprite loading, letterbox effect |
| **[v1.0](v-1.0.md)** | 2026-07-09 | Entity persistence, AOT serialization, Brine2D.Build, cross-platform CI |

---

## Version Support

| Version | Status | .NET |
|---------|--------|------|
| **v2.0** | ✅ Latest (stable) | .NET 10 |
| **v1.3** | ⚠️ Maintenance | .NET 10 |
| **v1.2** | ⚠️ Maintenance | .NET 10 |
| **v1.1** | ⚠️ Maintenance | .NET 10 |
| **v1.0** | ⚠️ Maintenance | .NET 10 |

---

## Breaking Changes Log

### v2.0

See the [v2.0 release notes](v-2.0.md#behavior-changes) for details and the [migration checklist](v-2.0.md#migrating-from-1x).

- **The engine updates and renders each scene's `UICanvas`.** Remove your own `Update` and `Render` calls, or set `AutoWireUICanvas = false` while you migrate. The option is obsolete and is removed in 3.0
- **Relative asset paths** resolve against `AppContext.BaseDirectory` (or `AssetOptions.BasePath`) instead of the working directory. Copy assets to the output folder
- **Asset paths keep their case** when passed to loaders. Only the cache key is lowercased
- **Button and label text** is centred on the capital letters. Set `CenterOnCapHeight = false` for the old placement
- **Atlas region names** from `AddFolder(path, recursive: true)` include the sub-folder, such as `enemies/slime`
- **`TilemapRenderer.TilesetExtrude`** defaults to `1`. Set it to `0` for tilesets you padded by hand
- **`FadeTransition`** fades the old scene out, and transitions draw after the UI phase
- **New interface members:** `IEntityWorld.IsPaused`, `IAudioPlayer.SuspendSounds` and `ResumeSuspendedSounds`. Custom implementations must add them
- **Removed:** `VelocityComponent`
- **Deprecated:** `Brine2DOptions.AutoWireUICanvas`

### v1.3

Most changes apply only to projects that use `AddLetterbox`. See the [v1.3 release notes](v-1.3.md#behavior-changes) for details.

- **Mouse input is in design space** under `AddLetterbox`. `MousePosition`, `MouseDelta` and the mouse events no longer report window coordinates. Use `WindowMousePosition` for the raw value
- **`IRenderer.Width` and `Height`** report the design size under `AddLetterbox`
- **Letterbox is the presentation step.** Drawing after `ApplyPostProcessing()` now lands on the design-resolution image instead of the swapchain. Use `OnRenderOverlay` or `OnRenderUI`
- **Scene transitions** render in the overlay phase with the camera cleared. Custom `ISceneTransition` implementations should use `Renderer.Width` and `Height` instead of `Renderer.Camera`
- **Default font** is Noto Sans instead of Roboto
- **`UITextInput.MaxLength`** counts whole characters instead of UTF-16 code units, and `CharacterFilter` must accept every code unit of a character
- **`SpriteComponent.Offset`** is no longer written by the animator. Per-frame `DrawOffset` goes to `FrameOffset`
- **Deprecated:** `FontAtlas` and `FontGlyph`

### v1.2

Small source and behavior changes, each fixing a bug found in real project use. See the [v1.2 release notes](v-1.2.md#behavior-changes) for details.

- **`IUIComponent.Name`** now has a setter. Custom components implementing the interface must add `set`
- **`ScrollView`** sizes itself to its content by default (`AutoFitContent = true`)
- **`UITextInput.MaskChar`** defaults to `'*'` instead of `'●'`, which rendered as a missing glyph
- **Tab order:** components with the same `TabIndex` are focused in the order they were added
- **Default systems:** `ShapeRenderSystem` is now registered, so a new `EntityWorld` has eight

### v1.1

Two narrowly-scoped exceptions to the "no breaking changes without a major bump" policy — see [Release Philosophy](#release-philosophy) below for why, and the [v1.1 release notes](v-1.1.md#breaking-changes) for migration details.

- **UI anchors:** `UIAnchorResolver` is now size-aware for `Center`/`Right`/`Bottom` anchors — remove any manual compensating `AnchorOffset`
- **Behavior:** `Behavior.Entity` is now non-nullable and throws `InvalidOperationException` instead of returning `null` after detachment

### v1.0

No breaking changes. v1.0 is the first stable release.

---

## Release Philosophy

Brine2D follows **Semantic Versioning**:

- **Major (1.0, 2.0)** — Breaking changes
- **Minor (1.1, 1.2)** — New features, no breaking changes (with rare, narrowly-scoped exceptions — see below)
- **Patch (1.1.1, 1.1.2)** — Bug fixes only, no breaking changes

### Stable Phase (Current — v1.0+)

- **No breaking changes** without a major version bump, *except* for small, mechanical fixes to
  genuine bugs discovered during real project use (e.g. v1.1's `UIAnchorResolver`/`Behavior.Entity`
  fixes) — these are called out explicitly in the Breaking Changes Log above with a migration note,
  rather than held until a major release
- Deprecations announced one minor version before removal
- Long-term support for each major version
- Predictable release schedule
- Production-ready stability

---

## Get Notified

- 🔔 **Watch on GitHub** — [Star the repo](https://github.com/CrazyPickleStudios/Brine2D) for notifications
- 💡 **Request features** — [Open an issue](https://github.com/CrazyPickleStudios/Brine2D/issues/new)
- 🐛 **Report bugs** — [Bug report template](https://github.com/CrazyPickleStudios/Brine2D/issues/new?template=bug_report.md)
- 💬 **Discussions** — [GitHub Discussions](https://github.com/CrazyPickleStudios/Brine2D/discussions)