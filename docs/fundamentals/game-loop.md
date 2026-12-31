---
title: Game Loop
description: Understanding Brine2D's game loop architecture and frame timing
---

# Game Loop

The **game loop** is the heart of every game engine. It's the endless cycle that keeps your game running, processing input, updating game logic, and rendering graphics at a consistent rate.

## Game Loop Overview

```mermaid
sequenceDiagram
    participant GL as GameLoop
    participant IN as InputService
    participant ILM as InputLayerManager
    participant SM as SceneManager
    participant S as Scene
    participant R as Renderer
    
    Note over GL: Start Loop
    
    loop Every Frame
        GL->>GL: Calculate Delta Time
        GL->>IN: Update() - Poll SDL Events
        IN->>GL: Input Ready
        
        GL->>ILM: ProcessInput()
        ILM->>ILM: UI consumes first?
        ILM->>GL: Input Layers Processed
        
        Note over GL: Check for Quit Event
        
        GL->>GL: Create GameTime
        GL->>SM: Update(gameTime)
        SM->>S: OnUpdate(gameTime)
        S->>S: Game Logic
        
        GL->>SM: Render(gameTime)
        SM->>S: OnRender(gameTime)
        S->>R: Draw Calls
        R->>R: Present Frame
        
        GL->>GL: Frame Limiting
        Note over GL: Sleep + SpinWait for precision
    end
```

---

## Game Loop Phases

### Phase 1: Input Processing

**Purpose:** Poll hardware devices and prepare input state

```csharp
// Update input (polls SDL events)
_inputService.Update();

// Process input layers (like middleware)
_inputLayerManager.ProcessInput();

// Check for quit event from window close
if (_inputService.IsQuitRequested)
{
    _gameContext.RequestExit();
}
```

**What happens:**
1. SDL events are polled (keyboard, mouse, gamepad, window events)
2. Input layers process in priority order (UI first, then game)
3. Quit events are detected (window close, Alt+F4, etc.)

---

### Phase 2: Time Calculation

**Purpose:** Track elapsed time for frame-rate independent gameplay

```csharp
var currentTime = _stopwatch.Elapsed;
var elapsedTime = currentTime - lastFrameTime;
lastFrameTime = currentTime;
totalTime += elapsedTime;

var gameTime = new GameTime(totalTime, elapsedTime);
```

**GameTime Structure:**

```csharp
public readonly struct GameTime
{
    public TimeSpan TotalTime { get; init; }    // Total elapsed since start
    public TimeSpan ElapsedTime { get; init; }  // Time since last frame
    public double DeltaTime => ElapsedTime.TotalSeconds;  // Seconds as double
    public double TotalSeconds => TotalTime.TotalSeconds; // Total as seconds
}
```

**Usage in scenes:**

```csharp
protected override void OnUpdate(GameTime gameTime)
{
    var deltaTime = (float)gameTime.DeltaTime;  // ~0.0166 at 60 FPS
    
    // Frame-rate independent movement
    position += velocity * speed * deltaTime;
    
    // Animation timing
    _animator.Update(deltaTime);
}
```

---

### Phase 3: Update Logic

**Purpose:** Execute game logic, physics, AI, etc.

```csharp
// Update game context time
if (_gameContext is GameContext context)
{
    context.GameTime = gameTime;
}

// Update current scene
_sceneManager.Update(gameTime);
```

**Scene Update Flow:**

```mermaid
graph TD
    A["GameLoop.Run()"] --> B["SceneManager.Update(gameTime)"]
    B --> C["CurrentScene.Update(gameTime)"]
    C --> D["OnUpdate(gameTime)"]
    
    D --> E["Process Input"]
    D --> F["Update Physics"]
    D --> G["Update Animations"]
    D --> H["Update AI"]
    D --> I["Check Collisions"]

    style A fill:#1e3a5f,stroke:#569cd6,stroke-width:2px,color:#fff
style B fill:#2d5016,stroke:#4ec9b0,stroke-width:2px,color:#fff
style C fill:#2d5016,stroke:#4ec9b0,stroke-width:2px,color:#fff
style D fill:#3d3d2a,stroke:#dcdcaa,stroke-width:2px,color:#fff
style E fill:#4a3d1f,stroke:#ce9178,stroke-width:2px,color:#fff
style F fill:#4a3d1f,stroke:#ce9178,stroke-width:2px,color:#fff
style G fill:#4a3d1f,stroke:#ce9178,stroke-width:2px,color:#fff
style H fill:#4a3d1f,stroke:#ce9178,stroke-width:2px,color:#fff
style I fill:#4a3d1f,stroke:#ce9178,stroke-width:2px,color:#fff
```

The scene's `OnUpdate` is followed by `World.Update`, which runs the update systems and then the behaviors. Fixed steps run `OnFixedUpdate` and `World.FixedUpdate`. While a scene transition is active, none of this runs for the scene. While `World.IsPaused` is `true`, the world skips its update and fixed-update systems and behaviors except those that set `RunsWhenPaused`, but the scene's own `OnUpdate` and `OnFixedUpdate` still run and rendering continues. See [Pausing the World](../ecs/systems.md#pausing-the-world).

---

### Phase 4: Rendering

**Purpose:** Draw all visual elements to the screen

```csharp
// Render current scene
_sceneManager.Render(gameTime);
```

**Rendering Flow:**

```mermaid
graph TD
    A["GameLoop.Run()"] --> B["SceneManager.Render(gameTime)"]
    B --> C["CurrentScene.Render(gameTime)"]
    C --> D["OnRender(gameTime)"]
    
    D --> E["_renderer.Clear(color)"]
    D --> F["_renderer.BeginFrame()"]
    D --> G["Draw Background"]
    D --> H["Draw Game Objects"]
    D --> I["Draw UI"]
    D --> J["_renderer.EndFrame()"]
    
    J --> K["SDL.RenderPresent()"]
    K --> L["Display on Screen"]

    style A fill:#1e3a5f,stroke:#569cd6,stroke-width:2px,color:#fff
style B fill:#2d5016,stroke:#4ec9b0,stroke-width:2px,color:#fff
style C fill:#2d5016,stroke:#4ec9b0,stroke-width:2px,color:#fff
style D fill:#3d3d2a,stroke:#dcdcaa,stroke-width:2px,color:#fff
style E fill:#4a2d4a,stroke:#c586c0,stroke-width:2px,color:#fff
style F fill:#4a2d4a,stroke:#c586c0,stroke-width:2px,color:#fff
style G fill:#4a3d1f,stroke:#ce9178,stroke-width:2px,color:#fff
style H fill:#4a3d1f,stroke:#ce9178,stroke-width:2px,color:#fff
style I fill:#4a3d1f,stroke:#ce9178,stroke-width:2px,color:#fff
style J fill:#4a2d4a,stroke:#c586c0,stroke-width:2px,color:#fff
style K fill:#4a2d4a,stroke:#c586c0,stroke-width:2px,color:#fff
style L fill:#264f78,stroke:#4fc1ff,stroke-width:2px,color:#fff
```

Since 1.3 the render step has more stages than the diagram shows. In order, a frame runs `World.Render` and `OnRender`, scene post-processing, `OnRenderOverlay`, the scene canvas and `OnRenderUI`, any scene transition, and then `EndFrame`. `OnRenderOverlay` and `OnRenderUI` draw after post-processing, and under a fixed design resolution `OnRenderUI` draws at the window's native resolution. The transition draws last, so it covers the UI. See [Render Phases](../rendering/viewport.md#render-phases) and [Scene Transitions](../scenes/transitions.md#draw-order).

---

### Phase 5: Frame Limiting

**Purpose:** Maintain a consistent frame rate when a target is set

```csharp
var targetFrameTime = TimeSpan.FromSeconds(1.0 / TargetFramesPerSecond);

// Frame limiting
var frameTime = _stopwatch.Elapsed - currentTime;
if (frameTime < targetFrameTime)
{
    var sleepTime = targetFrameTime - frameTime;
    
    // Sleep for most of the time (OS scheduler)
    if (sleepTime > TimeSpan.FromMilliseconds(1))
    {
        Thread.Sleep(sleepTime - TimeSpan.FromMilliseconds(1));
    }
    
    // Spin for precision timing on the last millisecond
    while (_stopwatch.Elapsed - currentTime < targetFrameTime)
    {
        Thread.SpinWait(100);
    }
}
```

**Why two-phase timing?**
1. **`Thread.Sleep()`** - Efficient but imprecise (~15ms resolution on Windows)
2. **`Thread.SpinWait()`** - Precise but burns CPU (~1ms precision)

**Hybrid approach:**
- Sleep for most of the time (save CPU)
- Spin-wait for the last millisecond (precision)

---

## Frame Timing

### Target Frame Rate

Default: **uncapped** (`TargetFPS = 0`). Set a target to limit the frame rate:

```csharp
builder.Configure(options => options.Rendering.TargetFPS = 60);
```

**Frame budgets:**

| FPS | Frame Time | Use Case |
|-----|------------|----------|
| 30 | 33.33ms | Low-power devices, slow games |
| 60 | 16.67ms | **Standard** (smooth gameplay) |
| 120 | 8.33ms | High-refresh displays |
| 144 | 6.94ms | Competitive gaming |
| Uncapped | Variable | Benchmarking, menu screens |

---

### Frame Budget Breakdown

At 60 FPS (16.67ms per frame):

```mermaid
graph LR
    A["Frame Budget: 16.67ms"] --> B["Input: <1ms"]
    A --> C["Update: ~10ms"]
    A --> D["Render: ~5ms"]
    A --> E["Frame Limit: ~1ms"]

    style A fill:#1e3a5f,stroke:#569cd6,stroke-width:3px,color:#fff
style B fill:#2d5016,stroke:#4ec9b0,stroke-width:2px,color:#fff
style C fill:#3d3d2a,stroke:#dcdcaa,stroke-width:2px,color:#fff
style D fill:#4a3d1f,stroke:#ce9178,stroke-width:2px,color:#fff
style E fill:#4a2d4a,stroke:#c586c0,stroke-width:2px,color:#fff
```

| Phase | Time Budget | What Can Go Wrong |
|-------|-------------|-------------------|
| **Input** | <1ms | Rare, unless reading massive controller DB |
| **Update** | ~10ms | Complex physics, AI, too many entities |
| **Render** | ~5ms | Draw calls, texture uploads, shader compilation |
| **Frame Limiting** | ~1ms | Precision timing overhead |

---

## Delta Time

**Frame-rate independent gameplay** requires delta time:

### Without Delta Time (Bad)

```csharp
// BAD: Speed depends on frame rate
position += velocity;  // Faster at 120 FPS, slower at 30 FPS
```

### With Delta Time (Good)

```csharp
// GOOD: Speed is consistent at any frame rate
var deltaTime = (float)gameTime.DeltaTime;
position += velocity * speed * deltaTime;
```

**Example:**

| FPS | Delta Time | Movement per Frame | Movement per Second |
|-----|------------|--------------------|--------------------|
| 30 | 0.0333s | 200 * 0.0333 = 6.67 | 200 pixels |
| 60 | 0.0166s | 200 * 0.0166 = 3.33 | 200 pixels |
| 120 | 0.0083s | 200 * 0.0083 = 1.67 | 200 pixels |

Speed is **always 200 pixels/second** regardless of frame rate!

---

## Game Loop Lifecycle

The game loop is internal to the engine. You start it with `GameApplication.RunAsync<TScene>()`, configure it through options, and stop it with `IGameContext.RequestExit()`.

```mermaid
stateDiagram-v2
    [*] --> Created: Build()
    Created --> Starting: RunAsync() called
    Starting --> Running: First scene loaded
    Running --> Running: Every frame
    Running --> Stopping: RequestExit() or cancel
    Stopping --> Stopped: Cleanup
    Stopped --> [*]
```

### Startup Sequence

```csharp
await using var game = builder.Build();
await game.RunAsync<GameScene>();
```

`RunAsync<TScene>()` starts a dedicated game thread, which:

1. Starts the host and initializes the engine, including SDL
2. Loads the first scene
3. Runs the game loop until you exit

The returned task completes when the game exits.

---

### Shutdown Sequence

```csharp
// From a scene
Game.RequestExit();
```

You can also cancel the `CancellationToken` you passed to `RunAsync`.

**Cleanup:**

1. The loop finishes the current frame and exits
2. The active scene is torn down
3. Audio, the engine and the host are shut down
4. The `RunAsync` task completes

---

## Thread Safety

**Important:** The game loop is **single-threaded** by design.

### The Game Thread

SDL requires window and event operations to stay on one thread. `RunAsync` creates a dedicated game thread for this: SDL is initialized, events are polled and every frame is updated and rendered on that thread. It is not the thread that called `RunAsync`.

The loop itself is synchronous, because code after an `await` can resume on a different thread.

---

### Async Loading

You can still use async for loading:

```csharp
protected override async Task OnLoadAsync(CancellationToken ct, IProgress<float>? progress = null)
{
    // CPU-bound work (parsing JSON) - can run on the thread pool
    var data = await Task.Run(() => LoadHeavyData(), ct);

    // The asset loader handles the GPU upload for you
    _texture = await _assets.GetOrLoadTextureAsync("sprite.png", cancellationToken: ct);
}
```

**Rule:** Code after an `await` may resume on a thread-pool thread, so don't call SDL directly from it.

---

## Customizing the Game Loop

### Change Target FPS

```csharp
builder.Configure(options => options.Rendering.TargetFPS = 120); // High refresh rate
```

### Uncapped Frame Rate

The default is `0`, which means no frame limit. VSync, if enabled, still applies.

```csharp
builder.Configure(options => options.Rendering.TargetFPS = 0);
```

**Use cases:**
- Benchmarking
- Letting VSync pace the game
- High-refresh displays (120Hz, 144Hz)

---

## Performance Monitoring

### Measuring Frame Time

```csharp
protected override void OnUpdate(GameTime gameTime)
{
    var deltaTime = gameTime.DeltaTime;
    var fps = 1.0 / deltaTime;
    
    Logger.LogDebug("Frame time: {Ms}ms, FPS: {Fps}", 
        deltaTime * 1000, fps);
}
```

### Profiling Phases

```csharp
var stopwatch = Stopwatch.StartNew();

// Measure update time
var updateStart = stopwatch.Elapsed;
_sceneManager.Update(gameTime);
var updateTime = stopwatch.Elapsed - updateStart;

// Measure render time
var renderStart = stopwatch.Elapsed;
_sceneManager.Render(gameTime);
var renderTime = stopwatch.Elapsed - renderStart;

_logger.LogDebug("Update: {U}ms, Render: {R}ms", 
    updateTime.TotalMilliseconds,
    renderTime.TotalMilliseconds);
```

---

## Common Patterns

### Fixed Time Step (Physics)

For deterministic physics:

```csharp
private double _accumulator;
private const double FixedTimeStep = 1.0 / 60.0; // 60 Hz physics

protected override void OnUpdate(GameTime gameTime)
{
    _accumulator += gameTime.DeltaTime;
    
    // Run physics at fixed 60 Hz
    while (_accumulator >= FixedTimeStep)
    {
        UpdatePhysics(FixedTimeStep);
        _accumulator -= FixedTimeStep;
    }
    
    // Render uses variable delta time
    UpdateAnimations((float)gameTime.DeltaTime);
}
```

**Why?**
- Physics needs consistent timestep for stability
- Rendering can vary without issues

---

### Interpolation

Smooth rendering between physics steps:

```csharp
var alpha = _accumulator / FixedTimeStep;
var renderPosition = Vector2.Lerp(_previousPosition, _currentPosition, (float)alpha);
```

---

## Best Practices

### DO

1. **Always use delta time** for movement/animation
   ```csharp
   position += velocity * deltaTime;  // Good
   ```

2. **Keep Update and Render separate**
   ```csharp
   OnUpdate(gameTime) { /* Logic only */ }
   OnRender(gameTime) { /* Drawing only */ }
   ```

3. **Profile performance** regularly
   ```csharp
   var fps = 1.0 / gameTime.DeltaTime;
   ```

4. **Exit gracefully**
   ```csharp
   _gameContext.RequestExit(); // Clean shutdown
   ```

### DON'T

1. **Don't use fixed values**
   ```csharp
   position += velocity; // Bad - frame-rate dependent
   ```

2. **Don't do expensive work in Update**
   ```csharp
   // Bad - loads every frame!
   OnUpdate(gameTime)
   {
       var texture = LoadTexture("sprite.png");
   }
   
   // Good - load once
   OnLoadAsync(ct)
   {
       _texture = await LoadTextureAsync("sprite.png", ct);
   }
   ```

3. **Don't render in Update**
   ```csharp
   OnUpdate(gameTime)
   {
       _renderer.DrawRectangle(...); // Wrong phase!
   }
   ```

4. **Don't block the game thread**
   ```csharp
   Thread.Sleep(1000); // Freezes entire game!
   ```

---

## Troubleshooting

### Low Frame Rate

**Symptom:** Game runs below target FPS

**Causes:**
- Too many draw calls
- Complex physics calculations
- Unoptimized collision detection
- Large Update logic

**Solutions:**
1. Profile with `Stopwatch` to find bottleneck
2. Reduce entity count
3. Use spatial partitioning for collisions
4. Batch draw calls

---

### Stuttering

**Symptom:** Inconsistent frame times

**Causes:**
- Garbage collection spikes
- Asset loading during gameplay
- VSync disabled
- Background processes

**Solutions:**
1. Enable VSync
2. Pre-load assets
3. Object pooling (reduce GC)
4. Close background apps

---

### Input Lag

**Symptom:** Delayed response to inputs

**Causes:**
- Triple buffering
- High frame time
- Input polling after rendering

**Solutions:**
1. Disable triple buffering
2. Optimize Update phase
3. Input is polled first (Brine2D already does this)

---

## Summary

| Concept | Key Point |
|---------|-----------|
| **Loop Structure** | Input, Update, Render, Limit |
| **Frame Rate** | Uncapped by default; set `TargetFPS` to limit |
| **Delta Time** | Essential for frame-rate independence |
| **Threading** | Single-threaded (SDL3 requirement) |
| **Phase Budget** | Input (1ms), Update (10ms), Render (5ms) |
| **Precision** | Sleep + SpinWait hybrid timing |

---

## Next Steps

- **[Scene Management](scenes.md)** - Understand scene lifecycle
- **[Input System](../input/index.md)** - Keyboard, mouse and gamepad input
- **[Rendering](../rendering/index.md)** - Sprites, text, particles and cameras
- **[Performance](../performance/index.md)** - Profile and optimize

---

Master the game loop and you master game development!