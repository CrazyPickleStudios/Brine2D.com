---
title: Scene Transitions
description: Smooth visual effects and loading screens when transitioning between scenes
---

# Scene Transitions

Scene transitions provide **visual feedback** during scene changes, making your game feel polished and professional. Brine2D supports **fade transitions** and **custom loading screens**.

## Overview

| Feature | Purpose | Use For |
|---------|---------|---------|
| **ISceneTransition** | Visual effect during transition | Fade in/out, wipes, crossfades |
| **LoadingScene** | Progress indication | Long loads, asset loading |
| **Combined** | Transition + loading screen | Best user experience |

---

## Basic Scene Transitions

### Without Transition (Instant)

```csharp
// Instant scene change (no transition)
_sceneManager.LoadScene<GameScene>();
```

---

### With Fade Transition

```csharp
using Brine2D.Engine.Transitions;

// Fade to black and back (1 second)
_sceneManager.LoadScene<GameScene>(
    new FadeTransition(duration: 1f));

// Fade to white (2 seconds)
_sceneManager.LoadScene<GameScene>(
    new FadeTransition(duration: 2f, color: Color.White));
```

`FadeTransition` fades the old scene out. The old scene stays on screen, frozen and without input, while the color fades in over the first half of the duration. The scenes swap while the screen is covered, and the new scene fades in over the second half. The new scene's `OnUpdate` and `OnFixedUpdate` start once the transition completes.

!!! note "Changed in 2.0"
    Before 2.0 the old scene was dropped as soon as a load started, and the first half of the fade was solid color, so every scene change cut to black before it faded in. Transitions are also drawn after the UI phase now, so the scene canvas and `OnRenderUI` fade with the world instead of staying at full brightness until the swap.

The transition runs on its own clock. If the new scene is still loading when the first half is over, the loading screen is drawn beneath the fade, or nothing if you did not pass one. Pass a loading screen for loads that can outlast the transition.

Render systems you add in `OnEnter` are re-sorted by `RenderOrder` when they are committed on the scene's first update, even if the scene already rendered a frame during the fade. In versions before 1.2 those late systems were appended unsorted, so a background system could paint over sprites.

---

## The ISceneTransition Interface

```csharp
public interface ISceneTransition
{
    float Duration { get; }
    bool IsComplete { get; }
    float Progress { get; }
    bool ShowsOutgoingScene => false;   // default interface member
    void Begin();
    void Update(GameTime gameTime);
    void Render(IRenderer renderer);
}
```

| Member | Description |
|--------|-------------|
| `Duration` | Length of the transition in seconds |
| `IsComplete` | `true` once the transition is finished; the manager then drops it |
| `Progress` | 0 to 1 |
| `ShowsOutgoingScene` | While `true`, the previous scene stays on screen (frozen) and is not torn down. Defaults to `false`, which hides it immediately |
| `Begin()` | Called when the load starts |
| `Update(GameTime)` | Called every frame while the transition is active |
| `Render(IRenderer)` | Called after the scene has been drawn, to draw the effect on top |

### Draw Order

Each frame is drawn in this order:

1. The world (`World.Render`) and `OnRender` of the scene that is visible
2. Post-processing
3. `OnRenderOverlay`
4. The UI phase: the scene canvas, then `OnRenderUI`
5. The transition's `Render`

The transition is drawn last, with `IRenderer.Camera` cleared, so it covers the world, the overlay and the UI. A fade drawn there is not grayscaled or blurred by a scene effect. `OnRenderOverlay` draws beneath the transition.

While any transition is active, the scene's `OnUpdate` and `OnFixedUpdate` do not run, in either half.

`FadeTransition` covers `IRenderer.Width` x `Height`, plus a large margin so letterbox bars are covered too. A custom transition should size itself from `renderer.Width` and `renderer.Height` instead of reading `renderer.Camera`, which is null while it renders.

### Writing a Custom Transition

A transition that only draws over the new scene needs nothing beyond the original members. To fade or wipe the old scene out first, return `true` from `ShowsOutgoingScene` until the transition has covered the screen, then `false`. The manager waits for that moment before it swaps scenes.

```csharp
public class WipeTransition : ISceneTransition
{
    private readonly Color _color;
    private float _elapsed;

    public WipeTransition(float duration = 0.8f, Color? color = null)
    {
        Duration = duration;
        _color = color ?? Color.Black;
    }

    public float Duration { get; }
    public bool IsComplete => _elapsed >= Duration;
    public float Progress => Math.Clamp(_elapsed / Duration, 0f, 1f);

    // The old scene stays visible until the bar covers the whole screen
    public bool ShowsOutgoingScene => !IsComplete && Progress < 0.5f;

    public void Begin() => _elapsed = 0f;

    public void Update(GameTime gameTime) => _elapsed += (float)gameTime.DeltaTime;

    public void Render(IRenderer renderer)
    {
        if (IsComplete)
            return;

        var width = renderer.Width;
        var height = renderer.Height;

        if (Progress < 0.5f)
        {
            // Grow from the left edge
            renderer.DrawRectangleFilled(0, 0, width * Progress * 2f, height, _color);
        }
        else
        {
            // Shrink toward the right edge
            var x = width * (Progress - 0.5f) * 2f;
            renderer.DrawRectangleFilled(x, 0, width - x, height, _color);
        }
    }
}
```

```csharp
_sceneManager.LoadScene<GameScene>(new WipeTransition(duration: 1f));
```

The swap waits until `ShowsOutgoingScene` is `false` or `IsComplete` is `true`, so a transition that never reports either one stalls the load. The manager checks every few milliseconds.

A transition that leaves `ShowsOutgoingScene` at its default of `false` behaves as before: the old scene is hidden as soon as the transition starts, and the effect draws over the loading screen or the new scene. Existing custom transitions keep working unchanged.

---

## Loading Screens

### The LoadingScene Class

`LoadingScene` extends `SceneBase` (not `Scene`) - it does NOT have a `World`. Loading screens are visual-only and render between scene scopes.

```csharp
public abstract class LoadingScene : SceneBase
{
    protected float LoadingProgress { get; }
    protected string LoadingMessage { get; }
    public void UpdateProgress(float progress, string? message = null);
    protected virtual void OnRenderLoading(GameTime gameTime);
}
```

**Key features:**
- :white_check_mark: Progress tracking (0.0 to 1.0)
- :white_check_mark: Status messages
- :white_check_mark: Thread-safe progress updates
- :white_check_mark: No EntityWorld - visual-only

---

### Using Loading Screens

```csharp
// Load with custom loading screen
_sceneManager.LoadScene<GameScene, MyLoadingScreen>();

// With transition AND loading screen
_sceneManager.LoadScene<GameScene, MyLoadingScreen>(
    new FadeTransition(1f));
```

---

### Basic Loading Screen

```csharp
public class SimpleLoadingScreen : LoadingScene
{
    // Default implementation shows:
    // - "Loading..." text
    // - Progress bar
    // - Percentage
    // No need to override anything!
}
```

---

### Custom Loading Screen

```csharp
public class CustomLoadingScreen : LoadingScene
{
    protected override void OnRenderLoading(GameTime gameTime)
    {
        var centerX = Renderer.Width / 2f;
        var centerY = Renderer.Height / 2f;

        Renderer.DrawText("Loading Game...", centerX - 80, centerY - 100, Color.Cyan);

        // Progress bar
        var barWidth = 400f;
        var barHeight = 30f;
        var barX = centerX - barWidth / 2f;
        var barY = centerY + 20;

        Renderer.DrawRectangleFilled(barX, barY, barWidth, barHeight, Color.FromArgb(40, 40, 40));
        Renderer.DrawRectangleFilled(barX, barY, barWidth * LoadingProgress, barHeight, Color.FromArgb(50, 150, 255));
        Renderer.DrawRectangleOutline(barX, barY, barWidth, barHeight, Color.White, 2f);

        Renderer.DrawText(LoadingMessage, centerX - 60, centerY + 70, Color.FromArgb(200, 200, 200));
        Renderer.DrawText($"{(int)(LoadingProgress * 100)}%", centerX - 20, centerY - 10, Color.White);
    }
}
```

---

## Scene with Loading Screen

```csharp
public class GameScene : Scene
{
    private readonly IAssetLoader _assets;

    public GameScene(IAssetLoader assets)
    {
        _assets = assets;
    }

    protected override async Task OnLoadAsync(CancellationToken ct, IProgress<float>? progress = null)
    {
        progress?.Report(0.2f);

        _playerTexture = await _assets.GetOrLoadTextureAsync("assets/images/player.png", cancellationToken: ct);
        progress?.Report(0.5f);

        _bgMusic = await _assets.GetOrLoadMusicAsync("assets/audio/theme.ogg", ct);
        progress?.Report(0.8f);

        // Or use AssetManifest for parallel preloading:
        // await _assets.PreloadAsync(_manifest, progress: ..., cancellationToken: ct);

        progress?.Report(1.0f);
    }
}
```

---

## Transition from Any Scene

```csharp
public class MenuScene : Scene
{
    private readonly ISceneManager _sceneManager;

    public MenuScene(ISceneManager sceneManager)
    {
        _sceneManager = sceneManager;
    }

    protected override void OnUpdate(GameTime gameTime)
    {
        if (Input.IsKeyPressed(Key.Enter))
        {
            // Simple transition
            _sceneManager.LoadScene<GameScene>(
                new FadeTransition(duration: 0.5f));
        }

        if (Input.IsKeyPressed(Key.Space))
        {
            // With loading screen
            _sceneManager.LoadScene<GameScene, CustomLoadingScreen>(
                new FadeTransition(duration: 0.5f));
        }
    }
}
```

---

## ISceneManager API

```csharp
public interface ISceneManager
{
    Scene? CurrentScene { get; }
    event EventHandler<SceneLoadFailedEventArgs>? SceneLoadFailed;

    // Fire-and-forget transitions (void return)
    void LoadScene<TScene>(ISceneTransition? transition = null, CancellationToken ct = default)
        where TScene : Scene;

    void LoadScene<TScene, TLoadingScene>(ISceneTransition? transition = null, CancellationToken ct = default)
        where TScene : Scene
        where TLoadingScene : LoadingScene;

    void LoadScene(Type sceneType, ISceneTransition? transition = null, LoadingScene? loadingScreen = null, CancellationToken ct = default);

    void LoadScene<TScene>(Func<IServiceProvider, TScene> sceneFactory, ISceneTransition? transition = null, LoadingScene? loadingScreen = null, CancellationToken ct = default)
        where TScene : Scene;
}
```

**Important:** `LoadScene` is fire-and-forget. It queues a transition for the end of the current frame. React to the transition in the target scene's `OnEnter()` or handle failures via the `SceneLoadFailed` event.

---

## Best Practices

1. **Use transitions for all player-visible scene changes**
2. **Use loading screens for scenes with heavy asset loading**
3. **Report progress** via the `IProgress<float>?` parameter in `OnLoadAsync`
4. **Use `AssetManifest`** for parallel asset preloading in complex scenes

---

## Next Steps

- **[Scene Lifecycle](../fundamentals/scenes.md)** - Scene lifecycle in depth
- **[Scenes Overview](index.md)** - Scene concepts
