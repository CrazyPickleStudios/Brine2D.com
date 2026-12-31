---
title: Sandbox Siege
description: Tower defense demo built with Brine2D
---

# Sandbox Siege

A tower defense on an open field, where the towers are also the walls. Enemies take the shortest way to the exit and re-route as you build, so the game is shaping the maze. Survive eight waves to win.

![Sandbox Siege being played](../images/samples/sandbox-siege.gif){ loading=lazy }

[:octicons-mark-github-16: View the source](https://github.com/CrazyPickleStudios/Brine2D-Demos/tree/main/SandboxSiege)

## Running the Demo

You need the .NET 10 SDK. See the [Samples overview](index.md#running-a-demo) for platform notes.

```bash
git clone https://github.com/CrazyPickleStudios/Brine2D-Demos.git
cd Brine2D-Demos
dotnet run --project SandboxSiege
```

## Controls

| Action | Keyboard and mouse | Gamepad |
|---|---|---|
| Move the cursor | Mouse | D-pad or left stick |
| Build, or pick a tower | Left click | A |
| Cancel | Right click | B |
| Choose a tower | `1` to `3` | Bumpers |
| Upgrade the picked tower | `U` | X |
| Sell it | `S` | Y |
| Restart | `R` |  |
| Pause | P | Start |
| Back to title, then quit | Esc | Back |

## Rules

You can build anywhere that would not seal the path or trap an enemy. Cannons are the only towers that hit planes, which fly over the maze. Tar slows ground enemies and Mortars deal splash damage.

## What's Demonstrated

| Feature | Where to look |
|---|---|
| A flow field, rebuilt when the maze changes | `Battlefield.Flood` |
| "Can I build here?" answered by trying it first | `Battlefield.CanPlace` |
| Data-driven towers, enemies and waves | `TowerDefinitions`, `CreepDefinitions`, `WaveDefinitions` |
| Rules reporting what happened through events | `Match` events, `GameScene.On*` |
| Custom render systems for health bars, range rings and the panel | `Rendering/` |
| Mouse input in design coordinates under a letterbox | `GameScene.HandleMouse` |
| A gamepad cursor on a grid | `Controls/GamepadCursor.cs` |
| `UICanvas` labels and buttons for the HUD and shop | `GameScene.BuildHud` |

---

## Further Reading

- [Mouse](../input/mouse.md)
- [Gamepad Support](../input/gamepad.md)
- [UI Button](../ui/button.md)
