---
title: Fundamentals
description: Brine2D architecture, dependency injection, the game loop and the ECS
---

# Fundamentals

This section explains how Brine2D is put together: the builder, dependency injection, scene scoping, the game loop and the entity-component-system. It is for developers who have built a small game with Brine2D and want to understand the engine's structure.

!!! info "New to Brine2D?"
    Start with [Get Started](../getting-started/index.md). This section assumes you have already run a scene and registered a service.

---

## In This Section

| Topic | Description |
|---|---|
| [Why No Editor?](no-editor.md) | Why Brine2D reads Aseprite and Tiled files instead of shipping an editor |
| [Architecture](architecture.md) | System design, ASP.NET-inspired patterns and service scoping |
| [Dependency Injection](dependency-injection.md) | Service lifetimes and registration patterns |
| [Game Loop](game-loop.md) | Frame timing, update and render order |
| [Builder Pattern](builder-pattern.md) | `GameApplicationBuilder` options and configuration methods |
| [ECS Deep Dive](entity-component-system.md) | Entities, components, systems, behaviors and queries |
| [Save Data](save-data.md) | Saving and loading game state with `ISaveData` |
| [Timers & Cooldowns](timers.md) | Timers and cooldowns for game logic |
| [Curves & Paths](curves.md) | Curves and paths for movement and tweening |

For scenes, see [Scenes](../scenes/index.md). For the entity-component-system API, see [ECS](../ecs/index.md).

---

## Key Concepts

### Service Lifetimes

Each scene gets its own DI scope. Scoped services are created when the scene loads and disposed when it unloads.

```mermaid
graph TB
    subgraph Application["Application lifetime"]
        SINGLETON["Singleton services<br/><small>IRenderer, IInputContext, IAudioService, EventBus</small>"]
    end

    subgraph Scene1["Scene 1 scope"]
        SCOPED1["Scoped services<br/><small>IEntityWorld, IAssetLoader, UICanvas</small>"]
        TRANS1["Transient<br/><small>MenuScene instance</small>"]
    end

    subgraph Scene2["Scene 2 scope (new)"]
        SCOPED2["Scoped services<br/><small>New IEntityWorld, IAssetLoader, UICanvas</small>"]
        TRANS2["Transient<br/><small>GameScene instance</small>"]
    end

    SINGLETON --> SCOPED1
    SINGLETON --> SCOPED2
    SCOPED1 --> TRANS1
    SCOPED2 --> TRANS2

    style SINGLETON fill:#2d5016,stroke:#4ec9b0,stroke-width:3px,color:#fff
    style SCOPED1 fill:#1e3a5f,stroke:#569cd6,stroke-width:2px,color:#fff
    style SCOPED2 fill:#1e3a5f,stroke:#569cd6,stroke-width:2px,color:#fff
    style TRANS1 fill:#3d3d2a,stroke:#dcdcaa,stroke-width:2px,color:#fff
    style TRANS2 fill:#3d3d2a,stroke:#dcdcaa,stroke-width:2px,color:#fff
```

Because every scene has an isolated scope, a scene's entities and loaded assets are released when it unloads.

See [Dependency Injection](dependency-injection.md#service-lifetimes-in-brine2d).

---

### ASP.NET Core Parallels

| ASP.NET Core | Brine2D |
|---|---|
| `WebApplication.CreateBuilder()` | `GameApplication.CreateBuilder()` |
| Controllers | Scenes |
| `ILogger<T>` | `ILogger<T>` |
| Request scope | Scene scope |
| Middleware pipeline | System pipeline |

See [Architecture](architecture.md).

---

### Scene Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Loading: LoadScene()

    Loading --> Active: OnLoadAsync() then OnEnter()
    note right of Loading
        - DI resolves the scene
        - Framework properties are set
        - Load assets in OnLoadAsync
    end note

    Active --> Active: OnUpdate() and OnRender()
    note right of Active
        - Systems and behaviors run
        - Rendering happens
    end note

    Active --> Unloading: Scene transition
    Unloading --> [*]: OnExit() then OnUnloadAsync()
    note right of Unloading
        - Scene scope disposed
        - World disposed
        - Assets released
    end note
```

`OnLoadAsync` is for I/O. By the time `OnEnter` runs, the default systems are already in the scene's world. See [Scenes](scenes.md).

---

## Scene-Specific Services

```csharp
// Program.cs
builder.Services.AddScoped<ILevelManager, LevelManager>();

public class GameScene : Scene
{
    private readonly ILevelManager _levelManager; // new instance for each scene load

    public GameScene(ILevelManager levelManager)
    {
        _levelManager = levelManager;
    }
}
```

---

## Memory Management

Entities belong to the scene's world, which is disposed when the scene unloads:

```csharp
public class GameScene : Scene
{
    protected override void OnEnter()
    {
        for (int i = 0; i < 1000; i++)
        {
            World.CreateEntity($"Entity_{i}");
        }
    }

    // No cleanup needed. All 1000 entities are destroyed when the scene unloads.
}
```

---

## Practice

- Use scoped services for scene-specific state and singletons for state that must survive scene changes.
- Do not block in `OnUpdate`. Load files and other slow resources in `OnLoadAsync`.
- Inject the specific services you need instead of `IServiceProvider`.
- Mock dependencies in unit tests by registering fakes in the service collection.

---

## Related Resources

- [Get Started](../getting-started/index.md)
- [Tutorials](../tutorials/index.md)
- [API Reference](../api/index.md)
- [Samples](../samples/index.md)
- [ASP.NET Core Fundamentals](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/)
- [Dependency Injection in .NET](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection)
- [Entity-Component-System](https://en.wikipedia.org/wiki/Entity_component_system)

---

## Feedback

Found an issue or have a question about Brine2D's internals?

- [Open an issue](https://github.com/CrazyPickleStudios/Brine2D/issues)
- [Start a discussion](https://github.com/CrazyPickleStudios/Brine2D/discussions)
