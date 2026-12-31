---
title: Feature Demos
description: Complete working examples demonstrating Brine2D features
---

# Feature Demos

The engine repository ships a `FeatureDemos` project that bundles twelve small demos behind a menu. Each demo shows one area of the engine and is meant to be read as well as run. For full game examples see the [Samples index](index.md).

## FeatureDemos

**Location:** `samples/FeatureDemos/` in the [Brine2D repository](https://github.com/CrazyPickleStudios/Brine2D)

The project opens on `MainMenuScene`, which lists every demo with a one-line description and a category.

| Demo | Category | What it shows |
|------|----------|---------------|
| Query System | ECS | Entity queries and cached queries |
| Particle System | ECS | Pooled particle emitters |
| Fixed Update | ECS | Deterministic fixed timestep |
| Texture Atlasing | Rendering | Sprite batching and texture atlases |
| Scissor Rects | Rendering | Clipping with scissor rectangles |
| Letterbox | Rendering | Fixed design resolution, scale modes, render phases |
| Box2D Physics | Physics | Rigid body simulation |
| Spatial Audio | Audio | 2D positional audio with panning |
| UI Components | UI | The UI component set |
| Scene Transitions | Transitions | Fade transitions and loading screens |
| Performance Benchmark | Performance | Sprite batching and culling under load |
| Background Loading | Performance | Async scene loading with a custom loading screen |

## Running the Demos

You need the .NET 10 SDK. SDL comes from NuGet, so there is nothing else to install.

From the repository root:

```bash
git clone https://github.com/CrazyPickleStudios/Brine2D.git
cd Brine2D
dotnet run --project samples/FeatureDemos
```

You can also open `Brine2D.slnx` in Visual Studio, set `FeatureDemos` as the startup project and press F5.

Asset paths in the demos are relative and resolve against the build output folder, so the project can be started from any working directory.

### Menu Controls

- Up, Down, Left and Right move the selection
- Enter or Space opens the selected demo
- Number keys 1 to 9 and 0 open the first ten demos directly. The last two are reached with the arrow keys
- Esc quits from the menu, and returns to the menu from inside a demo

---

## Demos

### Query System

Runs each advanced query feature against a set of spawned entities: spatial queries (`WithinRadius`, `WithinBounds`), component filters (`With<T>(filter)`), multi-tag queries (`WithAllTags`, `WithAnyTag`), sorting, pagination (`Take`, `Skip`), random selection and query cloning.

Keys: Tab, Space, WASD.

See [ECS Queries](../ecs/queries.md).

### Particle System

Particle effects with textures, rotation and trails.

Keys: 1 to 8 select an effect, Space, left mouse button.

### Fixed Update

Bouncing balls on the left use `OnFixedUpdate` (constant timestep) and balls on the right use `OnUpdate` (variable timestep). Hold Space to inject lag spikes and compare how each side recovers.

Keys: hold Space.

### Texture Atlasing

The texture atlas system.

Keys: Space, Up, Down, R.

### Scissor Rects

Three panels each clip a moving circle with a different call. No input apart from Esc.

- `Renderer.SetScissorRect(rect)` replaces the current clip
- `PushScissorRect`, `PushIntersectedScissorRect` and `PopScissorRect` nest clips
- `WithScissorRect(rect, action)` restores the clip when the callback returns

### Letterbox

Runs at a fixed 1280x720 design resolution that fits any window size. It shows the scale modes (`Fit`, `IntegerFit`, `Stretch`, `Fill`), the scale filters (`Linear`, `Nearest`), scene-only grayscale, and the difference between `OnRenderOverlay` (scaled with the game) and `OnRenderUI` (sharp at native resolution).

Keys: M cycles the scale mode, N toggles the scale filter, G toggles grayscale.

```csharp
// Program.cs
builder.Services.AddLetterbox(1280, 720);
builder.Services.AddGrayscaleEffect(1280, 720, enabled: false);
```

Resize the window while it runs. See [Viewport & Virtual Resolution](../rendering/viewport.md).

### Box2D Physics

Rigid bodies, a moving platform and a rope.

Keys: left click spawns an object, right click fires a cannonball, D toggles debug drawing, G flips gravity, R resets the scene.

See [Collision](../collision/index.md).

### Spatial Audio

2D spatial audio with distance attenuation and stereo panning.

Keys: WASD to move, 1 to 3.

### UI Components

A tabbed tour of the UI components. Mouse driven.

### Scene Transitions

Moves between three scenes with `FadeTransition` using different durations and colors.

Keys: 1, 2 and 3 pick the transition.

```csharp
_sceneManager.LoadScene<SceneB>(new FadeTransition(duration: 0.5f, color: Color.Black));
```

See [Scene Transitions](../scenes/transitions.md).

### Performance Benchmark

Draws a large number of sprites to measure batching and culling.

Keys: Up and Down add or remove sprites, WASD, Q and E move the camera, C, Space, R, F4.

### Background Loading

Loads through `OnLoadAsync` in five one-second steps, reporting progress to `CustomLoadingScreen`. Esc returns to the menu.

```csharp
protected override async Task OnLoadAsync(CancellationToken ct, IProgress<float>? progress = null)
{
    for (int i = 0; i < 5; i++)
    {
        await Task.Delay(1000, ct);
        progress?.Report((i + 1) / 5f);
    }
}
```

---

## Project Setup

`Program.cs` is a good reference for a project that uses most optional services:

```csharp
var builder = GameApplication.CreateBuilder(args);

builder.Configure(options =>
{
    options.Window.Title = "Brine2D - Feature Demos";
    options.Window.Width = 1280;
    options.Window.Height = 720;
    options.Rendering.VSync = true;
});

builder.Services.AddLetterbox(1280, 720);
builder.Services.AddGrayscaleEffect(1280, 720, enabled: false);
builder.Services.AddTextureAtlasing();
builder.Services.AddTilemapServices();
builder.Services.AddPhysics();
builder.Services.AddPerformanceMonitoring();

await using var game = builder.Build();
await game.RunAsync<MainMenuScene>();
```

Scene registration is optional: scenes that are not registered are created through `ActivatorUtilities`, so there is no `AddScene` call per demo. See [Builder Pattern](../fundamentals/builder-pattern.md) for the full list of builder members.

The demos draw the Performance Monitor overlay, with F1, F3 and F4 handled by the demo scenes. See [Performance Monitoring](../performance/monitoring.md).

---

## Using Demos as Templates

Copy a scene class, change the content, and keep the parts you need. Each scene derives from `Scene` and overrides the usual hooks (`OnEnter`, `OnUpdate`, `OnRender`), so they work as starting points for your own scenes.

## Next Steps

- [Tutorials](../tutorials/index.md) build complete games step by step
- [ECS Queries](../ecs/queries.md) covers the query API in detail
