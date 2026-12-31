---
title: Performance Monitoring
description: Frame timing, the performance overlay and the scoped profiler in Brine2D
---

# Performance Monitoring

Brine2D includes a frame timer (`PerformanceMonitor`), an on-screen stats overlay (`PerformanceOverlay`) and a scoped profiler (`ScopedProfiler`). They are ordinary services in the `Brine2D.Performance` namespace. You register them, then call them from your scene.

```mermaid
graph LR
    A[Your scene] -->|BeginFrame / EndFrame / UpdateRenderStats| B[PerformanceMonitor]
    A -->|BeginScope| P[ScopedProfiler]
    B --> G[PerformanceOverlay]
    P --> G
    G --> H[On-screen display]
```

---

## Setup

Register the services:

```csharp
using Brine2D.Hosting;
using Brine2D.Performance;

var builder = GameApplication.CreateBuilder(args);

builder.Services.AddPerformanceMonitoring();

await using var game = builder.Build();
await game.RunAsync<GameScene>();
```

`AddPerformanceMonitoring()` takes no options. It registers `PerformanceMonitor`, `PerformanceOverlay` and `ScopedProfiler` as singletons.

The engine does not feed the monitor or draw the overlay for you. A scene has to do three things:

1. Call `BeginFrame()` and `EndFrame()` on the monitor around each frame.
2. Optionally push rendering stats with `UpdateRenderStats(...)`.
3. Call the overlay's render methods.

```csharp
using Brine2D.Engine;
using Brine2D.Input;
using Brine2D.Performance;

public class GameScene : Scene
{
    private readonly PerformanceMonitor _monitor;
    private readonly PerformanceOverlay _overlay;

    public GameScene(PerformanceMonitor monitor, PerformanceOverlay overlay)
    {
        _monitor = monitor;
        _overlay = overlay;
    }

    protected override void OnUpdate(GameTime gameTime)
    {
        _monitor.BeginFrame();

        if (Input.IsKeyPressed(Key.F1))
            _overlay.IsVisible = !_overlay.IsVisible;

        if (Input.IsKeyPressed(Key.F3))
            _overlay.ShowDetailedStats = !_overlay.ShowDetailedStats;
    }

    protected override void OnRenderUI(GameTime gameTime)
    {
        _overlay.Render(Renderer);
        _overlay.RenderFrameTimeGraph(Renderer);

        _monitor.EndFrame();
    }
}
```

The overlay draws its own help text ("F1: Visibility | F3: Details", "F4: System Profiling"), but the key handling is yours. The engine does not bind F1, F3 or F4. `OnRenderUI` is a good place to draw the overlay because the text stays sharp at any window size and is not post-processed.

!!! note
    `AddPerformanceOverlay()` also exists. It registers the overlay only if it is not registered yet and needs `AddPerformanceMonitoring()` first. You do not need it when you call `AddPerformanceMonitoring()`.

---

## Frame Metrics

`PerformanceMonitor` keeps a rolling 60-frame history. Min and max values ignore the first 60 frames so start-up hitches do not skew them.

| Property | Meaning |
|---|---|
| `CurrentFPS`, `MinFPS`, `MaxFPS`, `AverageFPS` | Frames per second. The average comes from the rolling history |
| `CurrentFrameTime`, `MinFrameTime`, `MaxFrameTime` | Milliseconds between `BeginFrame()` and `EndFrame()` |
| `FrameTimeHistory` | The last 60 frame times, in milliseconds |
| `TotalMemoryMB` | Managed heap size |
| `Gen0Collections`, `Gen1Collections`, `Gen2Collections` | Garbage collection counts |

```csharp
Logger.LogInformation("FPS: {Current:F1} (min {Min:F0}, max {Max:F0}, avg {Avg:F1})",
    _monitor.CurrentFPS, _monitor.MinFPS, _monitor.MaxFPS, _monitor.AverageFPS);
```

Frequent Gen 2 collections mean memory pressure. See [Optimization](optimization.md) for ways to cut allocations.

Call `Reset()` to clear the history and min/max values, for example before a benchmark run.

---

## Rendering Stats

The monitor does not read these from the renderer. Pass them in each frame:

```csharp
monitor.UpdateRenderStats(
    drawCalls: drawCalls,
    entityCount: World.Entities.Count,
    spriteCount: rendered,
    culledSprites: culled,
    batchCount: drawCalls);
```

`SpriteRenderingSystem` exposes the numbers you need:

```csharp
var sprites = World.GetSystem<SpriteRenderingSystem>();
if (sprites != null)
{
    var (rendered, drawCalls) = sprites.GetBatchStats();
    var culled = sprites.GetTotalSpriteCount() - rendered;

    _monitor.UpdateRenderStats(drawCalls, World.Entities.Count, rendered, culled, drawCalls);
}
```

`GetBatchStats()` returns the number of rendered sprites and an estimate of the draw calls. The monitor derives `BatchEfficiency` (sprites per batch) from the values you pass. As a rough guide, 10 or more sprites per batch is good and under 5 means you should look at [texture atlasing](../rendering/texture-atlasing.md).

---

## Overlay Options

| Property | Default | Purpose |
|---|---|---|
| `IsVisible` | `true` | Show or hide everything the overlay draws |
| `ShowDetailedStats` | `false` | Adds min/max/avg FPS, rendering stats and memory. Also enables the frame time graph |
| `ShowSystemProfiling` | `false` | Enables the profiling panel drawn by `RenderSystemProfiling` |
| `Position` | `OverlayPosition.TopRight` | `TopLeft`, `TopRight`, `BottomLeft` or `BottomRight` |
| `DisplayUpdateInterval` | `0.1` | Seconds between text refreshes. Values below `0.016` are clamped |

```csharp
_overlay.Position = OverlayPosition.BottomLeft;
_overlay.DisplayUpdateInterval = 0.25;
_overlay.ShowDetailedStats = true;
```

The overlay methods turn the camera off while they draw, so the overlay stays in screen space.

| Method | Draws |
|---|---|
| `Render(renderer)` | The FPS panel (plus detailed stats when enabled) |
| `RenderFrameTimeGraph(renderer)` | The 60-frame graph, only when `ShowDetailedStats` is on |
| `RenderSystemProfiling(renderer)` | The profiler panel, only when `ShowSystemProfiling` is on |

---

## Scoped Profiler

`ScopedProfiler` times named blocks of code. `BeginScope` returns a disposable that records the elapsed milliseconds when it is disposed.

```csharp
public class GameScene : Scene
{
    private readonly ScopedProfiler _profiler;

    public GameScene(ScopedProfiler profiler) => _profiler = profiler;

    protected override void OnUpdate(GameTime gameTime)
    {
        using (_profiler.BeginScope("AI"))
        {
            UpdateEnemies(gameTime);
        }
    }
}
```

Read the results with `GetScopeTiming("AI")` (a `ScopedTimingData` with `CurrentMs`, `MinMs`, `MaxMs`, `AverageMs` and `FrameHistory`) or through `ScopedTimings`. When `ShowSystemProfiling` is on, the profiling panel lists the 15 slowest scopes. Call `Reset()` to forget all scopes.

---

## Troubleshooting

**Everything reads 0.** `BeginFrame()` and `EndFrame()` were never called. The monitor only measures what you tell it to.

**The overlay does not appear.** `PerformanceOverlay.Render` has to be called from a render method each frame, and `IsVisible` must be `true`.

**Detailed stats show 0 draw calls.** `UpdateRenderStats` was not called, or was called before the frame's sprites were queued.

**The graph is missing.** `RenderFrameTimeGraph` draws nothing unless `ShowDetailedStats` is `true`.

For finding the cause of a slow frame, see [Optimization](optimization.md).
