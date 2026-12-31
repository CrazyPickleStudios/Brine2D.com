---
title: Input Layers
description: Priority-based input routing for UI and game input in Brine2D
---

# Input Layers

Input layers let you control which part of your game receives input first. When a dialog is open, it should consume input before the game logic sees it.

The scene's `UICanvas` is already a layer (priority 1000), and the engine registers and removes it for you. You only write a layer of your own for input that is not part of the canvas.

---

## Is the UI using the click?

A scene does not need to touch `InputLayerManager` to avoid click-through. These properties are true when the scene's canvas, or another input layer, took that input this frame:

| Property | True when |
|----------|-----------|
| `UIConsumedMouse` | A click landed on a button, slider or other control, on a panel with `BlocksInput`, or a dialog, menu bar or context menu is open |
| `UIConsumedKeyboard` | A text box has focus, a focused control handled the key (Tab, Enter, arrows), or a dialog, menu bar or context menu is open |
| `UIConsumedGamepad` | The UI moved focus or activated a control with the D-pad, left stick, A or B |

```csharp
protected override void OnUpdate(GameTime gameTime)
{
    if (!UIConsumedMouse && Input.IsMouseButtonPressed(MouseButton.Left))
    {
        Shoot();
    }
}
```

There is no setup. They work from `OnUpdate` and `OnFixedUpdate`. If no `InputLayerManager` is registered, they report the canvas result directly.

The canvas takes Tab only when it has a control to focus, and takes the D-pad, left stick, A and B only when they move focus or activate the focused control. A canvas with nothing focusable, such as a HUD of labels, leaves those inputs to your game. While a dialog is open, the canvas takes all of them. Use `UIConsumedKeyboard` and `UIConsumedGamepad` in scenes that show interactive UI.

!!! note "Changed in 2.0"
    In 1.x a scene had to register the canvas with the layer manager itself, or hit-test the UI by position, to keep a click on a button from also firing a game action. Check `UIConsumedMouse` instead and delete the position test.

---

## Setup

`InputLayerManager` is registered by default, in windowed and headless hosts alike, so there is nothing to call at startup. `UseInputLayers()` is optional. It only makes sure the manager is registered and does not add a second one.

```csharp
var builder = Brine2DApp.CreateBuilder(args);
builder.UseInputLayers(); // optional
```

To register a layer of your own, inject `InputLayerManager` into your scene:

```csharp
public class GameScene : Scene
{
    private readonly InputLayerManager _layerManager;

    public GameScene(InputLayerManager layerManager)
    {
        _layerManager = layerManager;
    }
}
```

---

## Implementing a Layer

Create a class that implements `IInputLayer`:

```csharp
public class UiInputLayer : IInputLayer
{
    public int Priority => 1000; // Higher = processed first

    public bool ProcessKeyboardInput(IInputContext input, bool consumed)
    {
        if (consumed) return false; // Already handled by a higher layer

        if (input.IsKeyPressed(Key.Escape))
        {
            CloseMenu();
            return true; // Consume -- game layer won't see this
        }

        return false;
    }

    public bool ProcessMouseInput(IInputContext input, bool consumed)
    {
        if (consumed) return false;

        if (input.IsMouseButtonPressed(MouseButton.Left) && HitTestUi(input.MousePosition))
        {
            HandleUiClick(input.MousePosition);
            return true; // Consume
        }

        return false;
    }

    // Override only when this layer needs to intercept gamepad input (e.g. modal dialogs)
    public bool ProcessGamepadInput(IInputContext input, bool consumed) => false;
}
```

---

## Registering and Unregistering

Register layers in `OnEnter` and unregister in `OnExit`:

```csharp
private readonly UiInputLayer _uiLayer = new();

protected override void OnEnter()
{
    _layerManager.RegisterLayer(_uiLayer);
}

protected override void OnExit()
{
    _layerManager.UnregisterLayer(_uiLayer);
}
```

---

## Processing Input Each Frame

The game loop calls `ProcessInput()` once per frame, after the input state is updated and before any scene runs. Do not call it yourself: that runs every layer, including the canvas, a second time. In `OnUpdate`, read the consumed flags:

```csharp
protected override void OnUpdate(GameTime gameTime)
{
    if (!_layerManager.KeyboardConsumed)
        HandleGameKeyboard();

    if (!_layerManager.MouseConsumed)
        HandleGameMouse();

    if (!_layerManager.GamepadConsumed)
        HandleGameGamepad();
}
```

---

## How It Works

1. **Layers are sorted by `Priority`** -- highest processes first.
2. **Every layer is always called** -- the `consumed` parameter tells a layer whether a higher-priority layer already claimed that category. Layers receiving `consumed: true` should skip gameplay logic but may still perform cleanup (e.g. cancel a drag, reset hover state).
3. **Return `true` to consume** -- prevents lower-priority layers from acting on that input category.
4. **Check `KeyboardConsumed` / `MouseConsumed` / `GamepadConsumed`** in your scene to skip raw polling when a layer already handled it.

**Typical priority values:**

| Layer | Priority | Purpose |
|-------|----------|---------|
| Dialog/Modal | 2000 | Critical UI |
| Normal UI | 1000 | Menus, HUD |
| Game | 0 | Player input |
| Background | -1000 | Ambient input |

---

## Best Practices

1. **Use `UIConsumedMouse`, `UIConsumedKeyboard` and `UIConsumedGamepad`** to skip game input the canvas took
2. **Leave `ProcessInput()` to the game loop**
3. **Check consumption flags** before raw polling in the scene
4. **Return `true` only when your layer truly handled the input**
5. **Unregister layers in `OnExit`** to avoid stale handlers

---

## Next Steps

- **[Keyboard Input](keyboard.md)**
- **[Mouse Input](mouse.md)**
- **[UI](../ui/index.md)**