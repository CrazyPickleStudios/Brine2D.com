---
title: Builder Pattern
description: Configure a Brine2D game with GameApplicationBuilder
---

# Builder Pattern

`GameApplicationBuilder` configures a Brine2D game in the same style as ASP.NET's `WebApplicationBuilder`. It wraps a .NET `HostApplicationBuilder`, so services, logging and the host environment work the way they do in any .NET host.

## Overview

```mermaid
graph LR
    A["GameApplication.CreateBuilder()"] --> B["GameApplicationBuilder"]
    B --> C["Configure options"]
    B --> D["Register services"]
    B --> E["Add scenes"]
    C --> F["builder.Build()"]
    D --> F
    E --> F
    F --> G["GameApplication"]
    G --> H["game.RunAsync&lt;Scene&gt;()"]

    style A fill:#1e3a5f,stroke:#569cd6,stroke-width:2px,color:#fff
    style B fill:#2d5016,stroke:#4ec9b0,stroke-width:2px,color:#fff
    style C fill:#3d3d2a,stroke:#dcdcaa,stroke-width:2px,color:#fff
    style D fill:#3d3d2a,stroke:#dcdcaa,stroke-width:2px,color:#fff
    style E fill:#3d3d2a,stroke:#dcdcaa,stroke-width:2px,color:#fff
    style F fill:#4a2d4a,stroke:#c586c0,stroke-width:2px,color:#fff
    style G fill:#4a3d1f,stroke:#ce9178,stroke-width:2px,color:#fff
    style H fill:#264f78,stroke:#4fc1ff,stroke-width:2px,color:#fff
```

---

## Basic Usage

```csharp
using Brine2D.Hosting;

var builder = GameApplication.CreateBuilder(args);

builder.Configure(options =>
{
    options.Window.Title = "My Game";
    options.Window.Width = 1280;
    options.Window.Height = 720;
});

builder.AddScene<GameScene>();

await using var game = builder.Build();
await game.RunAsync<GameScene>();
```

`Build()` registers the engine, the SDL3 window, rendering, input and audio backends, and validates your configuration. You do not call separate `AddRendering` or `AddInput` methods. Everything else is optional and added through `builder.Services`.

---

## Builder Members

| Member | Purpose |
|---|---|
| `Services` | The `IServiceCollection` for your own services and optional engine features |
| `Logging` | The `ILoggingBuilder`. Console logging at `Information` is on by default |
| `HostEnvironment` | The `IHostEnvironment`, for example `IsDevelopment()` |
| `Configure(Action<Brine2DOptions>)` | Window, rendering, ECS, audio, asset and save options |
| `AddScene<T>()` | Registers a scene as a transient service and validates its dependencies at `Build()` |
| `AddScenes(Action<SceneBuilder>)` | Registers several scenes with `.Add<T>()` calls |
| `ConfigureScene(Action<IEntityWorld>)` | Runs against every scene's world after the default systems are added |
| `AddDefaultSystem<T>()` | Adds a system to every scene's world |
| `ExcludeDefaultSystem<T>()` | Stops a default system from being added to any scene |
| `ConfigureBrine2D(Action<Brine2DBuilder>)` | Enables optional subsystems such as `UseInputLayers()` |
| `UseFallbackScene<T>()` | Replaces the scene shown when a scene fails to load |
| `Build()` | Validates everything and returns the `GameApplication` |

`GameApplicationBuilder` does not expose a `Configuration` property. Set options in code with `Configure`.

---

## Options

`Configure` receives the `Brine2DOptions` instance. Mutate the nested option objects instead of replacing them, because `Window`, `Rendering`, `ECS`, `Audio`, `Assets` and `Saves` are `init`-only.

```csharp
builder.Configure(options =>
{
    options.Window.Title = "My Game";
    options.Window.Width = 1920;
    options.Window.Height = 1080;
    options.Window.Resizable = true;

    options.Rendering.VSync = true;
    options.Rendering.TargetFPS = 0;               // 0 = no cap
    options.Rendering.PreferredGPUDriver = GPUDriver.Auto;

    options.Saves.ApplicationName = "MyGame";
});
```

| Property | Default |
|---|---|
| `Window.Title` | `"Brine2D Game"` |
| `Window.Width`, `Window.Height` | 1280, 720 |
| `Window.Resizable` | `true` |
| `Window.Fullscreen`, `Maximized`, `Borderless` | `false` |
| `Rendering.VSync` | `true` |
| `Rendering.PreferredGPUDriver` | `GPUDriver.Auto` |
| `Rendering.TargetFPS` | 0 (uncapped) |
| `Rendering.MaxDeltaTimeMs` | 100 |
| `Headless` | `false` |
| `ShutdownTimeoutSeconds` | 5 |
| `LoadingScreenMinimumDisplayMs` | 200 |

`Build()` validates the options and throws `GameConfigurationException` with every problem listed if any value is out of range.

!!! note "Changed in 2.0"
    `UICanvas` is registered and driven by the engine by default. You do not call `AddUICanvas()` or update and render the canvas yourself.

### Headless Mode

Set `Headless = true` to run with no window, input, audio or rendering. This is for dedicated servers and automated tests.

```csharp
builder.Configure(options => options.Headless = true);
```

---

## Registering Services

Register your own services on `builder.Services`. Use `AddScoped` for services that should live as long as one scene (a new instance per scene, disposed on exit) and `AddSingleton` for services that live as long as the game.

```csharp
using System.Numerics;
using Brine2D.Physics;
using Brine2D.Rendering.SDL;
using Brine2D.Tilemap;

builder.Services.AddLetterbox(1280, 720);
builder.Services.AddTextureAtlasing();
builder.Services.AddTilemapServices();
builder.Services.AddPhysics(options => options.Gravity = new Vector2(0f, 2000f));

builder.Services.AddSingleton<GameActions>();
builder.Services.AddScoped<GameSprites>();
```

Common optional features:

| Call | Adds |
|---|---|
| `AddLetterbox(width, height)` | A fixed design resolution scaled to the window with bars |
| `AddTextureAtlasing()` | Texture atlas building and loading |
| `AddTilemapServices()` | Tilemap loading |
| `AddPhysics(options => ...)` | Gravity, layers and thresholds for Box2D |
| `AddPerformanceMonitoring()` | The `PerformanceMonitor` service |

`AddPhysics` only configures physics. `PhysicsWorld` and `Box2DPhysicsSystem` are always registered. See [Dependency Injection](dependency-injection.md) for lifetimes and how scenes receive services.

---

## Scenes

```csharp
builder.AddScene<MenuScene>();
builder.AddScene<GameScene>();

// or
builder.AddScenes(scenes => scenes
    .Add<MenuScene>()
    .Add<GameScene>());
```

Registering a scene is optional, but it lets `Build()` check the scene's constructor dependencies before the window opens. A scene that needs a service nobody registered fails at startup with a message naming the scene and the missing service, instead of failing the first time you switch to it.

---

## Configuring Every Scene

Each scene gets its own `IEntityWorld` with the default systems already added. Use these builder methods to change that for the whole game:

```csharp
// Turn a default system off (it stays registered and can be re-enabled)
builder.ConfigureScene(world =>
    world.GetSystem<ParticleSystem>()!.IsEnabled = false);

// Never create a default system at all
builder.ExcludeDefaultSystem<ParticleSystem>();

// Add your own system to every scene
builder.AddDefaultSystem<FogOfWarSystem>();
builder.AddDefaultSystem<FogOfWarSystem>(s => s.Radius = 200f);
```

`ConfigureScene` delegates run in order and are additive. If one throws, the others still run and the errors are reported together in a `GameConfigurationException`.

---

## Optional Subsystems

`ConfigureBrine2D` exposes `Brine2DBuilder`, which carries `Use*()` extension methods for optional subsystems:

```csharp
builder.ConfigureBrine2D(b => b.UseInputLayers());
```

---

## Logging and Environment

```csharp
builder.Logging.SetMinimumLevel(LogLevel.Debug);
builder.Logging.AddFilter("Brine2D", LogLevel.Trace);

if (builder.HostEnvironment.IsDevelopment())
{
    builder.Logging.SetMinimumLevel(LogLevel.Debug);
}
```

The builder starts with the console provider at `Information`. Call `builder.Logging.ClearProviders()` first if you want to replace it.

The host environment comes from the `DOTNET_ENVIRONMENT` variable and is `Production` when the variable is not set:

```bash
# PowerShell
$env:DOTNET_ENVIRONMENT = "Development"

# Bash
export DOTNET_ENVIRONMENT=Development
```

---

## Grouping Registrations

Put related registrations in an extension method so `Program.cs` stays short:

```csharp
public static class MyGameExtensions
{
    public static IServiceCollection AddMyGame(this IServiceCollection services)
    {
        services.AddLetterbox(1280, 720);
        services.AddTextureAtlasing();
        services.AddSingleton<GameActions>();
        services.AddScoped<LevelState>();
        return services;
    }
}

// Program.cs
var builder = GameApplication.CreateBuilder(args);
builder.Services.AddMyGame();
builder.AddScene<GameScene>();

await using var game = builder.Build();
await game.RunAsync<GameScene>();
```

---

## Build and Run

`Build()` can be called once. It registers the engine, applies your `ConfigureBrine2D` delegates, registers the backend services, validates the options, your registrations and every registered scene, and builds the host. After that the builder is locked:

```csharp
var game = builder.Build();
builder.AddScene<NewScene>(); // throws InvalidOperationException
```

`RunAsync<TScene>()` starts the game on a dedicated thread and completes when the game exits. The first scene is loaded before the game loop starts, so a loading screen cannot be shown for it. To pass runtime data to the first scene, use the factory overload:

```csharp
await game.RunAsync<GameScene>(sp => new GameScene(sp.GetRequiredService<IRenderer>(), levelNumber: 5));
```

---

## ASP.NET Comparison

| ASP.NET | Brine2D |
|---|---|
| `WebApplication.CreateBuilder()` | `GameApplication.CreateBuilder()` |
| `builder.Services` | `builder.Services` |
| `builder.Logging` | `builder.Logging` |
| `builder.Environment` | `builder.HostEnvironment` |
| `builder.Build()` | `builder.Build()` |
| `app.Run()` | `game.RunAsync<Scene>()` |
| Controllers | Scenes |

---

## Troubleshooting

### Scene has unresolvable constructor dependencies

`Build()` throws a `GameConfigurationException` naming the scene and the service it cannot resolve. Register the service on `builder.Services` before calling `Build()`.

### Cannot modify GameApplicationBuilder after Build()

Move the registration above the `Build()` call.

---

## Next Steps

- [Dependency Injection](dependency-injection.md)
- [Scene Management](scenes.md)
- [Game Loop](game-loop.md)
