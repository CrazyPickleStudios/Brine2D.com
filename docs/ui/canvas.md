---
title: UICanvas
description: Central manager for UI components, input routing, and rendering
---

# UICanvas

`UICanvas` is the root of every Brine2D UI scene. It owns the component list, routes input to the correct control, manages focus, and coordinates overlays such as tooltips, toasts, dialogs, context menus, and drag-and-drop.

---

## Setup

### Dependency Injection (recommended)

`AddBrine2D()` registers a scoped `UICanvas`, so a scene gets one by asking for it in its constructor. No extra setup is needed:

```csharp
public class MenuScene : Scene
{
	private readonly UICanvas _canvas;

	public MenuScene(UICanvas canvas)
	{
		_canvas = canvas;
	}
}
```

The canvas starts with a `ScreenSize` taken from the renderer, or from `WindowOptions` when the renderer has no size yet. `AddUICanvas()` does the same registration and is only needed when you do not call `AddBrine2D()`.

The canvas does not follow window resizes until you opt in:

```csharp
_canvas.AutoResizeToWindow = true;
```

This needs an `IEventBus`, which the registered canvas has.

### Manual construction

```csharp
// Minimal
var canvas = new UICanvas(inputContext);

// Able to track window resizes (set AutoResizeToWindow = true to subscribe)
var canvas = new UICanvas(inputContext, eventBus);
```

!!! warning
	The engine only drives the canvas that DI provides to the scene. A canvas you create with `new` is not updated, rendered or fed input for you.

---

## Game-loop integration

The engine drives the scene's canvas. Each frame `SceneManager` calls `canvas.Update` after the scene's `OnUpdate`, passes the canvas mouse and input-layer state, and renders it during the UI phase before `OnRenderUI`. `Update` advances animations and tween state; `Render` draws every visible component in `ZOrder` order.

There is nothing to call from your scene. Add components in `OnLoadAsync` or `OnEnter` and the engine does the rest.

!!! note "Changed in 2.0"
	In 1.x every scene called `_canvas.Update(...)` and `_canvas.Render(...)` itself. In 2.0 that code runs a second time next to the engine's, so the canvas updates and renders twice and handles every click twice. Delete these calls:

	```csharp
	// 1.x: remove from your scene
	protected override void OnUpdate(GameTime gameTime)
	{
		_canvas.Update((float)gameTime.DeltaTime);
	}

	protected override void OnRenderUI(GameTime gameTime)
	{
		_canvas.Render(Renderer);
	}
	```

	If you cannot remove them yet, turn the engine wiring off while you migrate. The option is obsolete and is removed in 3.0:

	```csharp
	builder.Configure(options => options.AutoWireUICanvas = false);
	```

	See [What's New in 2.0](../whats-new/v-2.0.md) for the full migration checklist.

---

## Screen size

```csharp
// Set it yourself whenever the window resizes
_canvas.ScreenSize = new Vector2(1920, 1080);

// Or let the canvas follow window resizes
_canvas.AutoResizeToWindow = true;
```

`ScreenSize` drives anchor resolution, dialog centering, and dropdown flip logic. A canvas created with `new` starts at 1280x720. `AutoResizeToWindow` defaults to `false`.

Under a [fixed design resolution](../rendering/viewport.md) (`AddLetterbox`), `AutoResizeToWindow` keeps `ScreenSize` at the design size instead of following the window. Mouse input arrives in design coordinates, so the canvas needs no conversion at any window size.

---

## Adding and removing components

```csharp
var button = new UIButton("Play", new Vector2(100, 200), new Vector2(120, 40));
_canvas.Add(button);

// Later…
_canvas.Remove(button);

// Remove everything
_canvas.Clear();
```

`Add` automatically:

- Centers `UIDialog` on screen
- Propagates the current `ScreenSize` into nested dropdowns, tab containers, panels, and scroll views
- Registers `UIMenuBar` instances

---

## Finding components by name

```csharp
var btn = new UIButton("OK", new Vector2(0, 0), new Vector2(80, 32)) { Name = "OkButton" };
_canvas.Add(btn);

// Anywhere later
var found = _canvas.FindByName("OkButton");          // IUIComponent?
var typed = _canvas.FindByName<UIButton>("OkButton"); // UIButton?
```

`FindByName` searches recursively through panels, stack panels, grids, scroll views, tab containers, and dialogs.

---

## Input layers and priority

`UICanvas` implements `IInputLayer` with `Priority = 1000`. The engine registers the scene's canvas with the `InputLayerManager` and removes it when the scene unloads, so you do not register it yourself.

The canvas consumes the input when an enabled UI component handles it. A scene can check the result to avoid click-through:

```csharp
protected override void OnUpdate(GameTime gameTime)
{
	if (!UIConsumedMouse && Input.IsMouseButtonPressed(MouseButton.Left))
	{
		Fire();
	}
}
```

`UIConsumedMouse`, `UIConsumedKeyboard` and `UIConsumedGamepad` are available in `OnUpdate` and `OnFixedUpdate`. See [Input Layers](../input/layers.md).

A mouse press counts as consumed when a context menu, menu bar or dialog is open, when the press lands on a button, slider, checkbox, dropdown or other interactive control, or when it lands on a panel with `BlocksInput = true`.

---

## Keyboard focus

```csharp
// Read
IUIComponent? focused = _canvas.FocusedWidget;

// Move focus programmatically (returns false if the component is not focusable)
_canvas.SetFocus(_nameInput);
```

**Tab** cycles focus forward through components sorted by `TabIndex` (ascending). Components with equal `TabIndex` are ordered by add order. **Shift+Tab** cycles in reverse.

Focusable component types: `UIButton`, `UISlider`, `UISpinBox`, `UITextInput`, `UITextArea`, `UIDropdown`, `UICheckbox`, `UIRadioButton`, `UITabContainer`, `UIScrollView`.

Set `Focusable = false` on any of these to keep it out of Tab and gamepad navigation. The component stays visible and still responds to the mouse, and `SetFocus` returns `false` for it. This is the way to keep a purely pointer-driven button, such as a corner icon, from being reachable with the D-pad. Setting it on a component that already has focus does not remove that focus, it only stops navigation from landing there again.

```csharp
var helpIcon = new UIButton("?", new Vector2(10, 10), new Vector2(32, 32))
{
	Focusable = false
};
```

---

## ZOrder

Higher `ZOrder` components render on top and receive input first. Components with equal `ZOrder` fall back to add order (last added = on top).

```csharp
var hud     = new UIPanel(...) { ZOrder = 0 };
var overlay = new UIPanel(...) { ZOrder = 10 };
```

---

## Toasts

```csharp
_canvas.ShowToast(new UIToast { Text = "Settings saved" });
_canvas.ShowToast(new UIToast { Text = "Connection lost", Duration = 5f, TextColor = Color.Red });

// Read active toasts
IReadOnlyList<UIToast> toasts = _canvas.ActiveToasts;

// Dismiss early
_canvas.DismissToast(toast);
```

See [Tooltip & Toast](tooltip-toast.md) for full styling options.

---

## Context menus

```csharp
var menu = new UIContextMenu();
menu.AddItem("Copy");
menu.AddItem("Paste");
menu.AddSeparator();
menu.AddItem("Delete", enabled: false);

menu.OnItemSelected += (index, label) =>
{
	if (label == "Copy") Copy();
	else if (label == "Paste") Paste();
};

_canvas.ShowContextMenu(menu, mousePosition);
```

The canvas closes the menu automatically on selection, outside click, or Escape.

---

## Tweens

```csharp
float alpha = 1f;
var tween = new UITween(1f, 0f, 0.4f, v => alpha = v, UIEasing.CubicOut);

_canvas.StartTween(tween);

// Stop early
_canvas.StopTween(tween);
_canvas.StopAllTweens();

// Inspect
IReadOnlyList<UITween>         active    = _canvas.ActiveTweens;
IReadOnlyList<UITweenSequence> sequences = _canvas.ActiveTweenSequences;
```

See [Animation & Tweens](animation.md) for sequences, loop modes, and easing reference.

---

## Drag and drop

```csharp
_canvas.RegisterDraggable(sourceComponent, payload);
_canvas.RegisterDropTarget(dropTarget);

// Query
bool dragging          = _canvas.IsDragging;
IUIComponent? dragSrc  = _canvas.DragSource;

// Events
_canvas.OnDragStarted   += (src, payload) => { };
_canvas.OnDragCancelled += (src, payload) => { };
```

See [Drag & Drop](drag-drop.md) for a complete walk-through.

---

## World-space labels

```csharp
var worldLabel = new UIWorldLabel
{
	WorldPosition = new Vector2(10f, 5f),
	Text          = "Enemy",
	TextColor     = Color.Red,
};
_canvas.AddWorldComponent(worldLabel);

// Remove later
_canvas.RemoveWorldComponent(worldLabel);

// Assign the camera so projection works
_canvas.WorldCamera = myCamera;
```

See [World Labels](world-labels.md) for projection details and culling options.

---

## Canvas lifecycle

| Method | Description |
|--------|-------------|
| `Add(component)` | Add a component to the canvas |
| `Remove(component)` | Remove a specific component |
| `Clear()` | Remove all components and reset all canvas state |
| `Dispose()` | Release any event-bus subscriptions |

`Clear()` resets all internal state: focus, active slider, active dropdown, active dialog, hovered controls, toasts, tweens, drag state, and the drag registry.
