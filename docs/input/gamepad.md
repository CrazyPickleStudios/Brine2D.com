---
title: Gamepad Support
description: Controller and gamepad input in Brine2D
---

# Gamepad Support

Handle gamepad input using the `Input` framework property (`IInputContext`) available in every scene.

---

## Quick Start

```csharp
protected override void OnUpdate(GameTime gameTime)
{
    if (!Input.IsGamepadConnected()) return;

    if (Input.IsGamepadButtonPressed(GamepadButton.A)) Jump();

    var leftStick = Input.GetGamepadLeftStick(); // Radial deadzone applied automatically
    _position += leftStick * _speed * (float)gameTime.DeltaTime;
}
```

---

## Connection

```csharp
// Check default gamepad (index 0)
if (Input.IsGamepadConnected())
    HandleGamepadInput();

// Specific slot
if (Input.IsGamepadConnected(gamepadIndex: 1))
    HandlePlayer2();

// How many gamepads are currently connected
int count = Input.ConnectedGamepadCount;
```

`GamepadConnectedEvent` and `GamepadDisconnectedEvent` are raised when a controller is plugged in or removed while the game runs. A controller that was already connected at launch does not raise `GamepadConnectedEvent`, so check `IsGamepadConnected` and `ConnectedGamepadCount` when a scene starts instead of waiting for the event.

---

## Buttons

```csharp
// Just pressed (one-shot)
if (Input.IsGamepadButtonPressed(GamepadButton.A)) Jump();

// Held down (continuous)
if (Input.IsGamepadButtonDown(GamepadButton.RightShoulder)) Sprint();

// Just released
if (Input.IsGamepadButtonReleased(GamepadButton.X)) ReleaseCharge();

// Any button pressed on a specific gamepad
if (Input.IsAnyGamepadButtonPressed(gamepadIndex: 0)) ConfirmSelection();

// Any button on any gamepad (multiplayer join)
if (Input.IsAnyGamepadButtonPressedOnAny(out int joinedIndex))
    RegisterPlayer(joinedIndex);
```

**Available buttons:**

| GamepadButton | Xbox | PlayStation | Nintendo |
|---------------|------|-------------|----------|
| `A` | A | Cross | B |
| `B` | B | Circle | A |
| `X` | X | Square | Y |
| `Y` | Y | Triangle | X |
| `LeftShoulder` | LB | L1 | L |
| `RightShoulder` | RB | R1 | R |
| `Back` | Back | Select | - |
| `Start` | Start | Options | + |
| `LeftStick` | LS Click | L3 | LS Click |
| `RightStick` | RS Click | R3 | RS Click |
| `DPadUp/Down/Left/Right` | D-Pad | D-Pad | D-Pad |

To move with the D-pad through an action, bind it as an axis with `GamepadButtonAxisBinding.DPadX()` and `DPadY()`. See [Input Actions](actions.md#gamepadbuttonaxisbinding-two-gamepad-buttons-as-an-axis-1-to-1).

### Button prompts

`GamepadButton` names buttons by position, as on an Xbox pad. `GamepadButton.A` is the bottom face button on every controller, so a hint that says "Press A" is wrong for a player holding a Switch or PlayStation pad. Ask the input context for the label printed on the controller in a given slot:

```csharp
GamepadButtonLabel label = Input.GetGamepadButtonLabel(GamepadButton.A, gamepadIndex: 0);

string hint = label == GamepadButtonLabel.Unknown
	? "A"
	: label.ToString();

_prompt.Text = $"Press {hint} to jump";
```

`GamepadButtonLabel` has `A`, `B`, `X`, `Y`, `Cross`, `Circle`, `Square` and `Triangle`. On a Switch pad the bottom button reports `B`, and on a PlayStation pad it reports `Cross`. Only the four face buttons have a label. Shoulders, sticks, the D-pad, Start and Back return `Unknown`, as does any slot with no controller, so fall back to your own text or art for those. The label is read from the controller each time, so call it when you build a prompt, not once at startup, since the player can switch controllers.

---

## Analog Sticks

`GetGamepadLeftStick()` and `GetGamepadRightStick()` return a `Vector2` in the range -1 to 1 with a **radial deadzone already applied** (default 0.2). Values inside the deadzone are reported as `Vector2.Zero`; the remaining range is rescaled smoothly to 0--1.

```csharp
var leftStick  = Input.GetGamepadLeftStick();   // Movement
var rightStick = Input.GetGamepadRightStick();  // Camera/aim

_position += leftStick * _speed * deltaTime;
```

### Adjusting the Deadzone

```csharp
Input.GamepadDeadzone = 0.25f; // Default is 0.2
```

### Digital Press Threshold

The deadzone shapes analog movement. A stick used as a button, such as menu navigation through `GamepadStickDirectionBinding`, needs a deliberate push instead. `GamepadPressThreshold` sets how far a stick must travel before `IsGamepadAxisPressed`, `IsGamepadAxisDirectionPressed` and the stick bindings' `IsDown` report it.

```csharp
Input.GamepadPressThreshold = 0.6f; // Default is 0.5
```

Analog values keep using the deadzone, so a gentle push still moves a character while a menu ignores it. The effective threshold is never lower than the deadzone. Triggers always use the deadzone.

---

## Triggers

```csharp
// 0.0 (not pressed) to 1.0 (fully pressed)
var leftTrigger  = Input.GetGamepadTrigger(GamepadAxis.LeftTrigger);
var rightTrigger = Input.GetGamepadTrigger(GamepadAxis.RightTrigger);

// One-shot: trigger just crossed the deadzone threshold this frame
if (Input.IsGamepadTriggerPressed(GamepadAxis.RightTrigger)) Fire();

// One-shot: trigger just dropped below the deadzone threshold
if (Input.IsGamepadTriggerReleased(GamepadAxis.RightTrigger)) StopFire();
```

---

## Raw Axes

Use `GetGamepadAxis` for raw access to any axis without the stick helpers' radial deadzone:

```csharp
var leftX  = Input.GetGamepadAxis(GamepadAxis.LeftX);
var leftY  = Input.GetGamepadAxis(GamepadAxis.LeftY);

// Edge detection on raw axes
if (Input.IsGamepadAxisPressed(GamepadAxis.LeftX))  StartMoving();
if (Input.IsGamepadAxisReleased(GamepadAxis.LeftX)) StopMoving();
```

!!! note
    `GetGamepadAxis` returns the raw hardware value without rescaling. For consistent 2D
    directional input prefer `GetGamepadLeftStick()` / `GetGamepadRightStick()`.

**Available axes:** `LeftX`, `LeftY`, `RightX`, `RightY`, `LeftTrigger`, `RightTrigger`

---

## Rumble / Haptic Feedback

```csharp
// Low-frequency (left, thud) and high-frequency (right, buzz) motors
// Intensity: 0.0 (off) -- 1.0 (max)
Input.RumbleGamepad(lowFrequency: 0.5f, highFrequency: 0.8f,
    duration: TimeSpan.FromMilliseconds(200));

// Stop rumble immediately
Input.RumbleGamepad(0f, 0f, TimeSpan.Zero);

// Trigger motors (Xbox impulse triggers)
Input.RumbleGamepadTriggers(leftTrigger: 0.3f, rightTrigger: 1.0f,
    duration: TimeSpan.FromMilliseconds(100));
```

Rumble is enabled by default. Configure it at startup via `InputOptions`:

```csharp
services.Configure<InputOptions>(opts =>
{
    opts.EnableRumble = false; // Disable globally
    opts.MaxGamepads  = 4;     // Default
});
```

---

## Multiple Gamepads

```csharp
for (int i = 0; i < Input.ConnectedGamepadCount; i++)
{
    if (!Input.IsGamepadConnected(i)) continue;

    var stick = Input.GetGamepadLeftStick(i);
    if (Input.IsGamepadButtonPressed(GamepadButton.A, i))
        PlayerJump(i);
}
```

---

## Combined Keyboard + Gamepad

```csharp
protected override void OnUpdate(GameTime gameTime)
{
    var direction = Vector2.Zero;

    // Keyboard
    if (Input.IsKeyDown(Key.W)) direction.Y -= 1;
    if (Input.IsKeyDown(Key.S)) direction.Y += 1;
    if (Input.IsKeyDown(Key.A)) direction.X -= 1;
    if (Input.IsKeyDown(Key.D)) direction.X += 1;

    // Gamepad (add to keyboard so either works)
    if (Input.IsGamepadConnected())
        direction += Input.GetGamepadLeftStick();

    if (direction != Vector2.Zero)
        direction = Vector2.Normalize(direction);

    _position += direction * _speed * (float)gameTime.DeltaTime;
}
```

---

## Gamepad and the UI

The scene's `UICanvas` moves focus with the D-pad and left stick and activates controls with A and B, so those presses also reach game code. `UIConsumedGamepad` is true on a frame where the canvas handled one of them. Check it in scenes that show UI, so a press that drives a menu does not also drive the game:

```csharp
if (_menuOpen && UIConsumedGamepad)
    return;
```

The canvas only takes a press when it does something with it: moving focus to a control, activating the focused control, or handling a dialog. In a scene whose canvas has nothing to navigate, such as a HUD of labels, `UIConsumedGamepad` stays false and your gameplay buttons work as usual. Controls with `Focusable = false` do not count as something to navigate to. While a dialog is open, the canvas takes every navigation press. See [Input Layers](layers.md).

---

## Troubleshooting

### Gamepad Not Detected

1. Verify the controller is connected and recognized by your OS.
2. Check `Input.IsGamepadConnected()` returns `true`.
3. Test with keyboard first to verify game logic works.

### Stick Drift

The built-in radial deadzone handles this. If drift is still noticeable, increase it slightly:

```csharp
Input.GamepadDeadzone = 0.25f;
```

---

## Summary

| Component | API | Notes |
|-----------|-----|-------|
| **Left Stick** | `GetGamepadLeftStick()` | -1 to 1, radial deadzone applied |
| **Right Stick** | `GetGamepadRightStick()` | -1 to 1, radial deadzone applied |
| **Triggers** | `GetGamepadTrigger(axis)` | 0 to 1 |
| **Buttons** | `IsGamepadButton{Down/Pressed/Released}()` | bool |
| **Button prompts** | `GetGamepadButtonLabel(button, index)` | Printed face label for the controller in a slot |
| **Rumble** | `RumbleGamepad()` | 0.0--1.0 intensity |
| **Deadzone** | `GamepadDeadzone` | Default 0.2 |
| **Press threshold** | `GamepadPressThreshold` | Default 0.5, digital stick presses |

---

## Next Steps

- **[Keyboard Input](keyboard.md)**
- **[Mouse Input](mouse.md)**
- **[Input Actions](actions.md)** -- Rebindable logical actions
- **[Input Layers](layers.md)**