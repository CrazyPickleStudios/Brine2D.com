# Roadmap

Brine2D 2.0 is released. The core engine is feature-complete, the API is stable, and CI runs on Windows, macOS, and Linux.

## What Brine2D Is

Brine2D is a code-first 2D game engine for C#, built on SDL3 and the .NET hosting model. There is no editor and no content pipeline. Levels come from [Tiled](https://www.mapeditor.org/) (JSON maps) and animations from [Aseprite](https://www.aseprite.org/) (JSON sprite sheets), and both load directly at runtime. Games are plain C# that you, or an AI assistant, can read, write and refactor.

It runs on Windows, macOS and Linux today, with other platforms planned but not scheduled.

It is also opinionated. It is built around dependency injection and an ECS, and it favors clear APIs over visual tooling. It has a single maintainer who builds it in spare time, so the direction stays focused and consistent.

- Games, demos, tools and packages built on Brine2D are very welcome. Share what you make in [Discussions](https://github.com/CrazyPickleStudios/Brine2D/discussions).
- Bug reports are the most useful thing you can send.
- Changes to the engine's design or direction are rarely accepted. If you want it to go somewhere else, it is MIT licensed, so you are free to fork it.

## Priorities

### NativeAOT / Trimmed Publishing -- Built-in Components

`RegisterBrineComponents()` in `ComponentTypeRegistry` uses reflection. A fully AOT-safe registration path for built-in engine components (supplying source-generated `JsonTypeInfo<T>` for each) is the highest-priority item for the persistence system.

### Platform Runtime Validation

Windows is fully tested. macOS and Linux build and test clean in CI. Community runtime testing and bug reports are welcome to close out any platform-specific rough edges.

### Web, Android and iOS

Web, Android and iOS support are planned, in no particular order, with no set date or target release. Additional console targets are also planned but not scheduled, and depend on SDL3 platform availability.

## After 2.0

Feature additions and API extensions follow semantic versioning:

- **Minor versions (2.1, 2.2):** New features; no breaking changes
- **Patch versions (2.0.1, 2.0.2):** Bug fixes only
- **Major versions (3.0):** Breaking changes, announced well in advance. 3.0 removes the obsolete `Brine2DOptions.AutoWireUICanvas`

!!! note
	This roadmap reflects current intent and is subject to change. Follow the [GitHub repository](https://github.com/CrazyPickleStudios/Brine2D) for the latest updates.
