---
title: Configuration
description: Configure Brine2D with code-based options
---

# Configuration

Brine2D uses a **code-based configuration** model via `GameApplicationBuilder.Configure()`. Options are organized into nested groups for window, rendering, assets, audio, ECS, and save data settings.

## Quick Example

```csharp
var builder = GameApplication.CreateBuilder(args);

builder.Configure(options =>
{
    options.Window.Title = "My Game";
    options.Window.Width = 1920;
    options.Window.Height = 1080;
    options.Window.Fullscreen = false;
    options.Rendering.VSync = true;
    options.Rendering.PreferredGPUDriver = GPUDriver.Auto;
});

builder.AddScene<GameScene>();

await using var game = builder.Build();
await game.RunAsync<GameScene>();
```

---

## Option Groups

### Window Options

Controls window appearance and behavior.

```csharp
builder.Configure(options =>
{
    options.Window.Title = "My Game";
    options.Window.Width = 1280;
    options.Window.Height = 720;
    options.Window.Fullscreen = false;
    options.Window.Resizable = true;
    options.Window.Maximized = false;
    options.Window.Borderless = false;
});
```

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `Title` | `string` | `"Brine2D Game"` | Window title text |
| `Width` | `int` | `1280` | Window width in pixels (1–7680) |
| `Height` | `int` | `720` | Window height in pixels (1–4320) |
| `Fullscreen` | `bool` | `false` | Start in fullscreen mode |
| `Resizable` | `bool` | `true` | Allow window resizing |
| `Maximized` | `bool` | `false` | Start maximized |
| `Borderless` | `bool` | `false` | Remove window decorations |

---

### Rendering Options

Controls GPU rendering and frame timing.

```csharp
builder.Configure(options =>
{
    options.Rendering.VSync = true;
    options.Rendering.PreferredGPUDriver = GPUDriver.Auto;
    options.Rendering.TargetFPS = 0;          // 0 = uncapped (use VSync)
    options.Rendering.MaxDeltaTimeMs = 100;
    options.Rendering.MaxVerticesPerFrame = 50_000;
    options.Rendering.MaxParticlesPerFrame = 20_000;
    options.Rendering.PixelSnapping = true;
    options.Rendering.ClearColor = Color.FromArgb(255, 52, 78, 65);
    options.Rendering.FallbackFontPaths.Add("assets/fonts/NotoSansJP-Regular.otf");
    options.Rendering.Language = "ja";
});
```

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `VSync` | `bool` | `true` | Sync with display refresh rate |
| `PreferredGPUDriver` | `GPUDriver` | `Auto` | GPU driver: `Auto`, `Vulkan`, `Metal`, `D3D11`, `D3D12` |
| `TargetFPS` | `int` | `0` | Target FPS (0 = uncapped, max 240) |
| `MaxDeltaTimeMs` | `int` | `100` | Max delta time per frame in ms |
| `MaxVerticesPerFrame` | `int` | `50,000` | Vertex buffer capacity (1,000 to 1,000,000) |
| `MaxParticlesPerFrame` | `int` | `20,000` | Particle instance buffer capacity (100 to 1,000,000) |
| `PixelSnapping` | `bool` | `true` | Snap sprite and primitive positions to whole pixels, which removes sub-pixel jitter in pixel art |
| `MsaaSamples` | `int` | `1` | Reserved. Only `1` (no MSAA) is supported; larger values are ignored with a warning |
| `ClearColor` | `Color` | Dark green (52, 78, 65) | Default screen clear color |
| `FallbackFontPaths` | `List<string>` | empty | Fonts tried in order, before system fonts, for characters the default font lacks. Relative paths resolve against `Assets.BasePath` |
| `UseSystemFallbackFonts` | `bool` | `true` | Also use fonts installed on the operating system as fallbacks |
| `Language` | `string?` | `null` | BCP 47 tag (`ja`, `ko`, `zh-Hans`, `zh-Hant`) for shaping and regional CJK glyph forms |
| `InlineImeComposition` | `bool` | `true` | Draw IME composition inside text fields instead of leaving it to the system |

See [Text & Unicode](../rendering/text.md) for how the fallback chain works.

---

### Asset Options

Controls where asset paths resolve and how manifests preload.

```csharp
builder.Configure(options =>
{
    options.Assets.BasePath = "Content";
    options.Assets.MaxPreloadParallelism = 8;
});
```

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `BasePath` | `string?` | `null` | Folder that relative asset paths resolve against. `null` uses `AppContext.BaseDirectory`, the build output folder. A relative value is resolved against that folder, and an absolute value is used as given |
| `MaxPreloadParallelism` | `int?` | `null` | Maximum parallel loads in `PreloadAsync` (1 to 128). `null` uses twice the processor count, capped at 32 |

Rooted asset paths ignore `BasePath`. See [Asset Paths](../assets/loading.md#asset-paths).

!!! note "Changed in 2.0"
    Relative asset paths used to resolve against the current working directory. They now resolve against `BasePath`, so a game that loaded files from the working directory must copy its assets to the output folder.

---

### Audio Options

```csharp
builder.Configure(options =>
{
    options.Audio.MasterVolume = 0.8f;
    options.Audio.MaxTracks = 16;
});
```

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `Enabled` | `bool` | `true` | Set to `false` to disable all audio |
| `MaxTracks` | `int` | `8` | Concurrent sound-effect tracks (1 to 32). Music uses up to two more, which do not count against this limit |
| `MasterVolume` | `float` | `1.0` | Master volume (0.0 to 1.0) |
| `MusicVolume` | `float` | `0.7` | Default music volume (0.0 to 1.0) |
| `SoundVolume` | `float` | `1.0` | Default sound effect volume (0.0 to 1.0) |

---

### ECS Options

Controls entity capacity, parallel query iteration, and the fixed timestep.

```csharp
builder.Configure(options =>
{
    options.ECS.InitialEntityCapacity = 5000;
    options.ECS.FixedTimeStepMs = 1000.0 / 120.0;
    options.ECS.PropagateExceptions = true;
    options.ECS.OnExceptionSwallowed = (ex, context) => Console.Error.WriteLine($"{context}: {ex}");
});
```

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `InitialEntityCapacity` | `int` | `1000` | Pre-allocated entity slots (16 to 1,000,000) |
| `EnableMultiThreading` | `bool` | `true` | Run cached query iteration in parallel for queries above `ParallelEntityThreshold`. System dispatch stays sequential |
| `WorkerThreadCount` | `int?` | `null` | Worker threads for parallel iteration (1 to 128). `null` uses the processor count |
| `ParallelEntityThreshold` | `int` | `100` | Entity count below which iteration stays sequential |
| `FixedTimeStepMs` | `double` | `16.667` | Fixed timestep in milliseconds (1 to 200), 60 steps per second by default |
| `MaxFixedStepsPerFrame` | `int` | `8` | Caps the fixed-step catch-up loop after a long frame (1 to 60). Excess time is discarded |
| `PropagateExceptions` | `bool` | `true` in Debug, `false` in Release | Rethrow exceptions from systems and behaviors after logging them instead of swallowing them |
| `OnExceptionSwallowed` | `Action<Exception, string>?` | `null` | Called with the exception and where it came from when one is swallowed |
| `OnFixedStepsDiscarded` | `Action<double>?` | `null` | Called with the milliseconds of simulation time discarded when the catch-up loop is capped |

---

### Save Options

Controls where `ISaveData` writes its files. See [Save Data](../fundamentals/save-data.md).

```csharp
builder.Configure(options =>
{
    options.Saves.ApplicationName = "MyGame";
});
```

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `Directory` | `string?` | `null` | Folder for save files. `null` uses a per-user folder named after `ApplicationName` inside the platform's application data folder |
| `ApplicationName` | `string?` | `null` | Name of the default save folder. `null` uses the entry assembly name. Ignored when `Directory` is set |
| `SerializerOptions` | `JsonSerializerOptions?` | `null` | JSON settings for reading and writing saves. `null` uses indented output with public fields included |

---

### Engine Options

Controls engine-level behavior.

```csharp
builder.Configure(options =>
{
    options.Headless = false;
    options.ShutdownTimeoutSeconds = 5;
    options.ForceShutdownGracePeriodSeconds = 2;
    options.GameThreadPriority = ThreadPriority.Normal;
    options.LoadingScreenMinimumDisplayMs = 200;
});
```

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `Headless` | `bool` | `false` | No window, input, or audio (for servers/tests) |
| `ShutdownTimeoutSeconds` | `int` | `5` | Graceful shutdown wait time (1 to 60) |
| `ForceShutdownGracePeriodSeconds` | `int` | `2` | Extra wait for the game thread to finish after a forced shutdown (0 to 30). Must be less than `ShutdownTimeoutSeconds` |
| `GameThreadPriority` | `ThreadPriority` | `Normal` | Game thread priority |
| `LoadingScreenMinimumDisplayMs` | `int` | `200` | Minimum loading screen display time. `0` disables it |
| `AutoWireUICanvas` | `bool` | `true` | Obsolete. See below |

!!! note "Changed in 2.0"
    The engine always updates each scene's `UICanvas`, renders it before `OnRenderUI`, and feeds it input. `AutoWireUICanvas` is obsolete, and only exists so a scene that already does this itself can set it to `false` while migrating. It is removed in 3.0. Delete the manual canvas update, render and input code instead.

---

## Logging

Brine2D uses Microsoft.Extensions.Logging. Configure via the builder:

```csharp
builder.Logging.SetMinimumLevel(LogLevel.Debug);
builder.Logging.AddConsole();
```

Default: Console logging at `Information` level.

---

## Scene Configuration

### Register Scenes

```csharp
builder.AddScene<MenuScene>();
builder.AddScene<GameScene>();

// Or use the fluent builder
builder.AddScenes(scenes => scenes
    .Add<MenuScene>()
    .Add<GameScene>()
    .Add<SettingsScene>());
```

### Configure ECS World (All Scenes)

```csharp
builder.ConfigureScene(world =>
    world.GetSystem<ParticleSystem>()!.IsEnabled = false);

builder.ConfigureScene(world =>
    world.AddSystem<MyDebugOverlaySystem>());
```

### Exclude Default Systems

Ten systems are registered into every scene by default: `AnimationSystem`, `SpriteRenderingSystem`, `ShapeRenderSystem`, `ParticleSystem`, `Box2DPhysicsSystem`, `AudioSystem`, `CameraSystem`, `LifetimeSystem`, `PositionTweenSystem`, and `DebugRenderer` (disabled by default). `ExcludeDefaultSystem<T>()` removes one project-wide, avoiding its construction cost entirely:

```csharp
builder.ExcludeDefaultSystem<ParticleSystem>();
builder.ExcludeDefaultSystem<Box2DPhysicsSystem>();
```

To conditionally disable a system at runtime instead (keeping the option to re-enable it later), use `ConfigureScene` with `IsEnabled = false`:

```csharp
builder.ConfigureScene(world =>
    world.GetSystem<ParticleSystem>()!.IsEnabled = false);
```

### Add Custom Default Systems

```csharp
builder.AddDefaultSystem<FogOfWarSystem>();
builder.AddDefaultSystem<FogOfWarSystem>(s => s.Radius = 200f);
```

### Custom Fallback Scene

```csharp
builder.UseFallbackScene<MyErrorScene>();
```

---

## Common Patterns

### Pattern 1: Debug vs Release Settings

```csharp
builder.Configure(options =>
{
    options.Window.Title = "My Game";
    options.Window.Width = 1280;
    options.Window.Height = 720;

#if DEBUG
    options.Window.Title += " [DEBUG]";
    options.Rendering.VSync = false;
#endif
});
```

### Pattern 2: Dynamic Resolution

```csharp
builder.Configure(options =>
{
    if (args.Contains("--720p"))
    {
        options.Window.Width = 1280;
        options.Window.Height = 720;
    }
    else if (args.Contains("--1080p"))
    {
        options.Window.Width = 1920;
        options.Window.Height = 1080;
    }
});
```

### Pattern 3: Headless Testing

```csharp
builder.Configure(options =>
{
    options.Headless = true; // No window, input, or audio
});
```

---

## Validation

All options are validated automatically when you call `builder.Build()`. Invalid values throw a `GameConfigurationException` with detailed error messages:

```
Game application configuration is invalid:
  • Window: Width must be between 1 and 7680
  • Window: Title cannot exceed 100 characters

Fix: Check your builder.Configure(options => ...) calls in Program.cs
```

---

## Best Practices

### **DO: Use Configure for All Settings**

```csharp
builder.Configure(options =>
{
    options.Window.Title = "My Game";
    options.Window.Width = 1280;
    options.Window.Height = 720;
    options.Rendering.VSync = true;
});
```

### **DO: Use Strongly-Typed Options for Game Settings**

```csharp
builder.Services.Configure<GameplayOptions>(
    builder.Configuration.GetSection("Gameplay"));
```

### **DON'T: Reload Configuration Mid-Frame**

If you need to apply new settings (like resolution), do it between scenes, not during rendering.

---

## Next Steps

- [Your First Game](first-game.md) - Build a complete game
- [Project Structure](project-structure.md) - Understanding the architecture
- [Scenes](../scenes/index.md) - Deep dive into scenes

---

Configuration in Brine2D keeps things simple - configure once, validate automatically, and focus on your game!
