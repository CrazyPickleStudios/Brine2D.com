---
title: Performance
description: Monitor, profile, and optimize your Brine2D games for maximum performance
---

# Performance

Learn how to measure, analyze, and optimize the performance of your Brine2D games.

---

## Quick Start

```csharp
var builder = GameApplication.CreateBuilder(args);

// Registers PerformanceMonitor, PerformanceOverlay and ScopedProfiler
builder.Services.AddPerformanceMonitoring();

await using var game = builder.Build();
await game.RunAsync<GameScene>();
```

The services only measure what a scene feeds them. See [Monitoring](monitoring.md) for the `BeginFrame`/`EndFrame` calls and for drawing the overlay.

---

## Topics

| Guide | Description |
|---|---|
| **[Monitoring](monitoring.md)** | Built-in performance overlay and metrics|
| **[Optimization](optimization.md)** | Improve performance and reduce lag|

---

## Key Concepts

### Performance Overlay

`PerformanceOverlay` draws FPS, frame time, draw calls, entity and sprite counts, and memory. Configure it through its properties:

```csharp
overlay.Position = OverlayPosition.TopRight;
overlay.ShowDetailedStats = true;   // min/max/avg FPS, rendering stats, memory, frame time graph
overlay.ShowSystemProfiling = true; // ScopedProfiler panel
```

Bind the toggles to whatever keys you like. The overlay's help text mentions F1, F3 and F4, but those keys are only wired up in code you write.

[:octicons-arrow-right-24: Learn more: Monitoring](monitoring.md)

---

### Performance Metrics

```mermaid
graph TB
    M["Performance Metrics"]
    
    FPS["FPS<br/>(Target: 60)"]
    FT["Frame Time<br/>(Target: <16.67ms)"]
    MEM["Memory<br/>(GC Pressure)"]
    DC["Draw Calls<br/>(Target: <100)"]
    EC["Entity Count"]
    
    M --> FPS
    M --> FT
    M --> MEM
    M --> DC
    M --> EC
    
    style M fill:#2d5016,stroke:#4ec9b0,stroke-width:3px,color:#fff
    style FPS fill:#1e3a5f,stroke:#569cd6,stroke-width:2px,color:#fff
    style FT fill:#1e3a5f,stroke:#569cd6,stroke-width:2px,color:#fff
    style MEM fill:#1e3a5f,stroke:#569cd6,stroke-width:2px,color:#fff
    style DC fill:#1e3a5f,stroke:#569cd6,stroke-width:2px,color:#fff
    style EC fill:#1e3a5f,stroke:#569cd6,stroke-width:2px,color:#fff
```

---

## Common Performance Issues

### Low FPS

**Symptom:** Game runs slower than 60 FPS

**Common causes:**
1. Too many draw calls
2. Heavy computation in OnUpdate()
3. Garbage collection pauses
4. Inefficient collision detection

**Solutions:**

```csharp
// 1. Reduce draw calls with texture atlasing
var atlas = await _atlasBuilder.AddFolder("assets/sprites").BuildAsync(ct);
// Sprites sharing an atlas texture batch into far fewer draw calls

// 2. Optimize update loop
protected override void OnUpdate(GameTime gameTime)
{
    // Use a cached query (no allocation per frame)
    var deltaTime = (float)gameTime.DeltaTime;
    foreach (var (entity, transform, mover) in _movingEntities)
    {
        transform.Position += mover.Velocity * deltaTime;
    }
}

// 3. Use object pooling
var bullet = _bulletPool.Get();  // Reuse instead of new
```

[:octicons-arrow-right-24: Full guide: Optimization](optimization.md)

---

### Stuttering/Hitching

**Symptom:** Occasional frame drops, choppy movement

**Common causes:**
1. Garbage collection
2. Loading assets during gameplay
3. Large scene transitions
4. Synchronous I/O

**Solutions:**

```csharp
// Preload assets
protected override async Task OnLoadAsync(CancellationToken ct, IProgress<float>? progress)
{
    // Load all assets upfront
    _sprites = await LoadAllSpritesAsync(ct);
    _sounds = await LoadAllSoundsAsync(ct);
}

// Use object pooling
private ObjectPool<Bullet> _bulletPool;

// Avoid allocations in update
private Vector2 _reusableVector;  // Reuse instead of new
```

---

### High Memory Usage

**Symptom:** Memory usage grows over time

**Common causes:**
1. Memory leaks (static references)
2. Not unloading assets
3. Too many entities
4. Large textures

**Solutions:**

```csharp
// Unload assets when scene ends
protected override Task OnUnloadAsync(CancellationToken ct)
{
    _audio.StopAllSounds();
    _audio.StopMusic();
    
    // Textures unloaded automatically with scene
    return Task.CompletedTask;
}

// Don't store entities in static fields
// ❌ Bad
public static Entity GlobalPlayer;

// ✅ Good
private Entity? _player;  // Instance field
```

---

## Optimization Strategies

### 1. Texture Atlasing

**Problem:** Each sprite = 1 draw call (expensive!)

**Solution:** Pack sprites into atlas = 1 draw call for all

```csharp
// Without atlas: 100 draw calls
for (int i = 0; i < 100; i++)
{
    Renderer.DrawTexture(_sprites[i], x[i], y[i]);
}

// With atlas: 1-2 draw calls
var atlas = await _atlasBuilder.AddFolder("assets/sprites").BuildAsync(ct);
var region = atlas.GetRegion("sprite0");
Renderer.DrawTexture(region.AtlasTexture, position, region.SourceRect);  // Same texture, batched
```

**Result:** far fewer texture switches and draw calls. Measure with your own scene to see the gain.

[:octicons-arrow-right-24: Learn more: Texture Atlasing](../rendering/texture-atlasing.md)

---

### 2. Cached Queries

**Problem:** Query allocates every frame

**Solution:** Create once, reuse

```csharp
// ❌ Bad - builds a new query every frame
protected override void OnUpdate(GameTime gameTime)
{
    foreach (var entity in World.Query().With<TransformComponent>().With<MoverComponent>().Execute())
    {
        // Allocates and re-evaluates the query each frame
    }
}

// ✅ Good - cached query
private CachedEntityQuery<TransformComponent, MoverComponent>? _movingEntities;

protected override void OnEnter()
{
    _movingEntities = World.CreateCachedQuery<TransformComponent, MoverComponent>().Build();
}

protected override void OnUpdate(GameTime gameTime)
{
    foreach (var (entity, transform, mover) in _movingEntities!)
    {
        // No allocation, rebuilt only when components change
    }
}

protected override void OnExit()
{
    _movingEntities?.Dispose();
}
```

Create the query with `Build()` and dispose it when you are done with it (in `OnExit` for a scene, in `Dispose` for a system). `MoverComponent` here is a component you define yourself.

[:octicons-arrow-right-24: Learn more: ECS Queries](../ecs/queries.md)

---

### 3. Object Pooling

**Problem:** Creating/destroying objects causes GC pressure

**Solution:** Reuse objects from pool

```csharp
public class BulletPool
{
    private Queue<Bullet> _pool = new();
    
    public Bullet Get()
    {
        if (_pool.Count > 0)
            return _pool.Dequeue();  // Reuse
        else
            return new Bullet();  // Create if needed
    }
    
    public void Return(Bullet bullet)
    {
        bullet.Reset();
        _pool.Enqueue(bullet);  // Return to pool
    }
}

// Usage
var bullet = _bulletPool.Get();  // ✅ Reuse
// ... use bullet ...
_bulletPool.Return(bullet);  // ✅ Return for reuse
```

---

### 4. Let the Physics World Find Pairs

**Problem:** Collision checks all vs all = O(n²)

**Solution:** Give entities a `PhysicsBodyComponent` and react to its events. Box2D does the broad phase.

```csharp
// ❌ Bad - O(n²)
foreach (var a in _allEntities)
{
    foreach (var b in _allEntities)
    {
        if (CheckCollision(a, b)) { }
    }
}

// ✅ Good - only touching pairs are reported
body.OnCollisionEnter += (other, contact) =>
{
    // Called for pairs that actually touched
};
```

For "what is near this point" questions, use `PhysicsWorld` queries such as `OverlapCircleAll`. See [Collision](../collision/system.md).

---

### 5. Limit Entity Count

**Problem:** Too many entities = slow update loop

**Solution:** Cull off-screen or distant entities

```csharp
protected override void OnUpdate(GameTime gameTime)
{
    // Only run expensive logic for enemies near the player
    foreach (var enemy in World.Query()
        .With<EnemyComponent>()
        .WithinRadius(_player.GetComponent<TransformComponent>()!.Position, 800f)
        .Execute())
    {
        enemy.GetComponent<EnemyComponent>()!.Think(gameTime);
    }
}
```

---

## Profiling Tools

### Built-In Performance Overlay

```csharp
// PerformanceOverlay (see Monitoring) shows:
// - FPS
// - Frame time
// - Draw calls
// - Memory (GC generations)
// - Entity count
```

---

### .NET Profilers

| Tool | Platform | Use For |
|---|---|---|
| **dotTrace** | Windows/macOS | CPU profiling |
| **dotMemory** | Windows/macOS | Memory profiling |
| **PerfView** | Windows | CPU/GC analysis (free) |
| **Rider Profiler** | Windows/macOS/Linux | Integrated profiling |

---

## Best Practices

### ✅ DO

1. **Monitor early** - Enable overlay from day 1
2. **Profile before optimizing** - Measure first
3. **Use texture atlasing** - Batch sprite rendering
4. **Cache queries** - Zero allocation
5. **Preload assets** - Don't load in OnUpdate()

```csharp
// ✅ Good performance pattern
protected override async Task OnLoadAsync(CancellationToken ct, IProgress<float>? progress)
{
    // Preload everything
    _sprites = await LoadSpritesAsync(ct);
    _atlas = await BuildAtlasAsync(_sprites, ct);
}

protected override void OnEnter()
{
    // Create cached queries
    _movingEntities = World.CreateCachedQuery<TransformComponent, MoverComponent>().Build();
}

protected override void OnUpdate(GameTime gameTime)
{
    // No allocation in the update loop
    foreach (var (entity, transform, mover) in _movingEntities!)
    {
        transform.Position += mover.Velocity * (float)gameTime.DeltaTime;
    }
}
```

---

### ❌ DON'T

1. **Don't optimize prematurely** - Measure first
2. **Don't allocate in update loop** - Use pooling/caching
3. **Don't load assets in OnUpdate()** - Preload in OnLoadAsync()
4. **Don't check all vs all** - Use physics events and queries
5. **Don't ignore the profiler** - Data beats intuition

```csharp
// ❌ Bad performance pattern
protected override void OnUpdate(GameTime gameTime)
{
    // Allocation every frame
    var query = World.Query().With<TransformComponent>().Execute();  // Allocates
    
    // Loading in update
    var texture = await _assets.GetOrLoadTextureAsync("sprite.png");  // Lag!
    
    // All vs all collision
    foreach (var a in _entities)
    {
        foreach (var b in _entities)  // O(n²) - very slow!
        {
            CheckCollision(a, b);
        }
    }
}
```

---

## Troubleshooting

### "FPS drops to 30"

**Cause:** V-Sync limiting to half refresh rate

**Solution:** Check V-Sync settings

```csharp
builder.Configure(options =>
{
    options.Rendering.VSync = true;
});
```

---

### "Memory keeps growing"

**Cause:** Memory leak (static references)

**Solution:** Check for static entity references

```csharp
// ❌ Prevents garbage collection
public static Entity Player;
public static List<Entity> AllEnemies;

// ✅ Instance fields - cleaned up with scene
private Entity? _player;
private List<Entity> _enemies = new();
```

---

### "Stuttering every few seconds"

**Cause:** Garbage collection pauses

**Solutions:**

1. Show detailed stats in the overlay (`ShowDetailedStats`) to see GC counts
2. Reduce allocations (object pooling)
3. Increase Gen0 threshold (advanced)

```csharp
// Check GC stats
Logger.LogInformation("Gen0: {Gen0}, Gen1: {Gen1}, Gen2: {Gen2}",
    GC.CollectionCount(0),
    GC.CollectionCount(1),
    GC.CollectionCount(2));
```

---

## Performance Targets

| Metric | Target | Acceptable | Poor |
|---|---|---|---|
| **FPS** | 60 | 45-60 | <45 |
| **Frame Time** | <16.67ms | <22ms | >22ms |
| **Draw Calls** | <50 | <100 | >100 |
| **Memory (GC)** | <100 MB | <200 MB | >500 MB |
| **Entity Count** | <1000 | <5000 | >5000 |

---

## Related Topics

- [Monitoring](monitoring.md) - Performance overlay
- [Optimization](optimization.md) - Optimization techniques
- [Texture Atlasing](../rendering/texture-atlasing.md) - Reduce draw calls
- [ECS Queries](../ecs/queries.md) - Cached queries
- [Multi-Threading](../ecs/multi-threading.md) - Parallel processing

---

**Ready to optimize?** Start with [Monitoring](monitoring.md) to measure current performance!
