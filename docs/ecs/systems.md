---
title: Systems
description: Update, render, and fixed-update system base classes, ordering constants, and registration in Brine2D
---

# Systems

Systems process all entities matching a given component profile each frame. They are the batch-processing layer of the ECBS — while Behaviors handle per-entity logic with DI and lifecycle hooks, a System iterates many entities efficiently in a single pass.

Systems are optional. Most game logic fits naturally in Behaviors. Reach for a System when you need to process large numbers of entities at once, want to centralize cross-cutting logic (e.g., all physics bodies in one place), or need fine-grained control over execution order relative to other systems.

---

## The Three System Types

| Base Class | Override | Signature |
|------------|----------|-----------|
| `UpdateSystemBase` | `Update` | `void Update(IEntityWorld world, GameTime gameTime)` |
| `RenderSystemBase` | `Render` | `void Render(IEntityWorld world, IRenderer renderer, GameTime gameTime)` |
| `FixedUpdateSystemBase` | `FixedUpdate` | `void FixedUpdate(IEntityWorld world, GameTime fixedTime)` |

All three share the same optional hooks and the same `IsEnabled` toggle.

---

## UpdateSystemBase

```csharp
using System.Numerics;
using Brine2D.Core;
using Brine2D.ECS;
using Brine2D.ECS.Query;
using Brine2D.ECS.Systems;
using Brine2D.ECS.Components;

public class DriftComponent : Component
{
	public Vector2 Velocity { get; set; }
}

public class DriftSystem : UpdateSystemBase
{
	private CachedEntityQuery<TransformComponent, DriftComponent>? _query;

	public override int UpdateOrder => SystemUpdateOrder.Update;

	public override void OnStart(IEntityWorld world)
	{
		_query = world.CreateCachedQuery<TransformComponent, DriftComponent>().Build();
	}

	public override void Update(IEntityWorld world, GameTime gameTime)
	{
		float dt = (float)gameTime.DeltaTime;
		_query!.ForEach((entity, transform, drift) =>
		{
			transform.Translate(drift.Velocity * dt);
		});
	}

	protected override void Dispose(bool disposing)
	{
		if (disposing) _query?.Dispose();
		base.Dispose(disposing);
	}
}
```

---

## RenderSystemBase

```csharp
using Brine2D.Core;
using Brine2D.ECS;
using Brine2D.ECS.Query;
using Brine2D.ECS.Systems;
using Brine2D.Rendering;

public class SpriteRenderSystem : RenderSystemBase
{
	private CachedEntityQuery<TransformComponent, SpriteComponent>? _query;

	public override int RenderOrder => SystemRenderOrder.Sprites;

	public override void OnStart(IEntityWorld world)
	{
		_query = world.CreateCachedQuery<TransformComponent, SpriteComponent>().Build();
	}

	public override void Render(IEntityWorld world, IRenderer renderer, GameTime gameTime)
	{
		_query!.ForEach((entity, transform, sprite) =>
		{
			renderer.DrawSprite(sprite.Texture, transform.Position);
		});
	}

	protected override void Dispose(bool disposing)
	{
		if (disposing) _query?.Dispose();
		base.Dispose(disposing);
	}
}
```

---

## FixedUpdateSystemBase

```csharp
using Brine2D.Core;
using Brine2D.ECS;
using Brine2D.ECS.Systems;

public class PhysicsSystem : FixedUpdateSystemBase
{
	public override int FixedUpdateOrder => SystemFixedUpdateOrder.Physics;

	public override void FixedUpdate(IEntityWorld world, GameTime fixedTime)
	{
		// fixedTime.DeltaTime is always the configured fixed timestep
		world.Query()
			 .With<RigidBodyComponent>()
			 .ForEach<RigidBodyComponent>((entity, rb) => rb.Step());
	}
}
```

---

## OnStart

All three base classes call `OnStart(IEntityWorld)` once, before the first tick. Use it to create cached queries and other one-time setup that needs the world to be ready:

```csharp
public override void OnStart(IEntityWorld world)
{
	_query = world.CreateCachedQuery<HealthComponent>().Build();
}
```

If `OnStart` throws, the system sets `StartFailed = true` and skips every subsequent tick. Call `ResetStart()` to allow a retry on the next frame.

---

## IsEnabled

```csharp
World.GetSystem<DriftSystem>()!.IsEnabled = false; // skip this system
World.GetSystem<DriftSystem>()!.IsEnabled = true;  // run it again
```

To stop every update system and behavior at once, pause the world instead (see below).

---

## Pausing the World

`World.IsPaused` stops update and fixed-update systems and behaviors without touching their `IsEnabled` flags. Render systems and behaviors keep drawing, so a paused game still shows its last state.

```csharp
protected override void OnUpdate(GameTime gameTime)
{
	if (Input.IsKeyPressed(Key.Escape))
		World.IsPaused = !World.IsPaused;
}
```

The scene's own `OnUpdate` and `OnFixedUpdate` are not part of the world and keep running, which is what lets the code above unpause.

A system or behavior can opt in to running while the world is paused by overriding `RunsWhenPaused`. It is `false` by default.

```csharp
public class PauseMenuSystem : UpdateSystemBase
{
	public override bool RunsWhenPaused => true;

	public override void Update(IEntityWorld world, GameTime gameTime) { /* ... */ }
}
```

`UpdateSystemBase`, `FixedUpdateSystemBase` and `Behavior` expose `RunsWhenPaused` as a virtual property. `ISystem.RunsWhenPaused` is a default interface member, so a system that implements `ISystem` directly can override it the same way. `AudioSystem` runs while paused; see [Sound Effects](../audio/sound-effects.md#pausing-with-the-world) for pausing its sounds with the world. `LifetimeSystem` and `PositionTweenSystem` pause with the world like any other update system.

!!! note "Custom worlds"
	A custom `IEntityWorld` implementation must implement `IsPaused`.

Timers you advance yourself pause with the world only if you advance them from a system or behavior. See [Timers & Cooldowns](../fundamentals/timers.md).

---

## Built-in Update Systems

Two small update systems are [default systems](index.md#default-systems), so they run in every scene without registration. Both use `SystemUpdateOrder.Update` and pause with the world.

| System | Component | What it does |
|--------|-----------|--------------|
| `LifetimeSystem` | `LifetimeComponent` | Adds the frame time to `Elapsed` and destroys the entity once it reaches `Duration`. |
| `PositionTweenSystem` | `PositionTweenComponent` | Moves `TransformComponent.LocalPosition` from `From` to `To` with easing, delay, looping and `OnComplete`. Skips entities with no `TransformComponent`. |

```csharp
using Brine2D.Systems.Lifetime;
using Brine2D.Systems.Tween;
using Brine2D.UI;

// A damage number that rises for half a second, then removes itself
World.CreateEntity("DamageNumber")
	.AddComponent<TransformComponent>(t => t.Position = hitPoint)
	.AddComponent<PositionTweenComponent>(t =>
	{
		t.To = hitPoint + new Vector2(0f, -40f);
		t.Duration = 0.5f;
		t.Easing = UIEasing.CubicOut;
		t.DestroyOnComplete = true;
	});
```

Use `LifetimeComponent` when an entity should expire without moving, such as a hit effect or a pickup that despawns. Properties are listed under [Components](components.md#lifetimecomponent). Both systems can be removed with `builder.ExcludeDefaultSystem<T>()` if a project never uses them.

---

## Execution Order Constants

### SystemUpdateOrder

| Constant | Value | Typical Use |
|----------|-------|-------------|
| `PreInput` | -200 | Input buffering, replay |
| `Input` | -100 | Keyboard/mouse/gamepad reading |
| `PostInput` | -50 | Input smoothing, dead zones |
| `EarlyUpdate` | -25 | Pre-frame setup |
| `Update` | **0** | Default — most game logic |
| `PostUpdate` | 50 | Post-logic, pre-physics |
| `PrePhysics` | 90 | Force accumulation |
| `Physics` | 100 | Velocity integration |
| `PostPhysics` | 150 | Physics cleanup |
| `Collision` | 200 | Collision detection |
| `PostCollision` | 250 | Damage, triggers |
| `Animation` | 400 | Skeletal/sprite animation |
| `Particles` | 500 | Visual effects |
| `Audio` | 600 | 3-D audio positioning |
| `LateUpdate` | 800 | Camera follow, UI |
| `VeryLateUpdate` | 900 | Final position adjustments |
| `PreRender` | 1000 | Frustum culling |

Use offsets for fine-grained control:

```csharp
public override int UpdateOrder => SystemUpdateOrder.Physics + 10; // just after physics
```

### SystemRenderOrder

| Constant | Value |
|----------|-------|
| `Background` | -100 |
| `Tilemap` | -50 |
| `Sprites` | **0** |
| `Particles` | 100 |
| `Lighting` | 500 |
| `UI` | 900 |
| `Debug` | 1000 |

### SystemFixedUpdateOrder

| Constant | Value |
|----------|-------|
| `EarlyFixedUpdate` | -100 |
| `PrePhysics` | -50 |
| `Physics` | **0** |
| `PostPhysics` | 50 |
| `Collision` | 100 |
| `PostCollision` | 150 |
| `LateFixedUpdate` | 200 |

---

## Registering Systems

Register systems in your scene's `OnLoadAsync`:

```csharp
protected override async Task OnLoadAsync(CancellationToken ct, IProgress<float>? progress = null)
{
	World.AddSystem<DriftSystem>();
	World.AddSystem<SpriteRenderSystem>();
	World.AddSystem<PhysicsSystem>();
}
```

Systems are instantiated via DI, so constructor injection works:

```csharp
public class AudioPositioningSystem : UpdateSystemBase
{
	private readonly IAudioService _audio;

	public AudioPositioningSystem(IAudioService audio)
	{
		_audio = audio;
	}

	public override void Update(IEntityWorld world, GameTime gameTime) { /* ... */ }
}
```

---

## Removing Systems

```csharp
World.RemoveSystem<DriftSystem>();
```

The system's `Dispose` method is called automatically when it is removed or when the world is torn down.

---

## [Sequential] Attribute

By default, cached query iteration inside a system can run in parallel when `ECSOptions.EnableMultiThreading` is `true`. Apply `[Sequential]` to force a single-threaded pass for systems with ordering dependencies or non-thread-safe state:

```csharp
[Sequential]
public class SaveStateSystem : UpdateSystemBase
{
	public override void Update(IEntityWorld world, GameTime gameTime)
	{
		// writes to a shared file — must be single-threaded
	}
}
```

`[Sequential]` is **not inherited**: derived classes must re-apply it if needed.

---

## Disposing Cached Queries

Every `CachedEntityQuery<...>` you create registers itself in the world's invalidation index. You must dispose it when the system is disposed, or it will remain registered until the entire world is torn down:

```csharp
protected override void Dispose(bool disposing)
{
	if (disposing)
	{
		_movementQuery?.Dispose();
		_renderQuery?.Dispose();
	}
	base.Dispose(disposing);
}
```

---

## Related Topics

- [Queries](queries.md) — full filter reference for both one-shot and cached queries
- [Multi-threading](multi-threading.md) — parallel query execution and `ECSOptions`
- [Getting Started](getting-started.md) — end-to-end walkthrough
