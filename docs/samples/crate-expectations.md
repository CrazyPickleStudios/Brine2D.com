---
title: Crate Expectations
description: Warehouse puzzle demo built with Brine2D
---

# Crate Expectations

A warehouse puzzle: push every crate onto a goal. Crates can only be pushed, one at a time, so think before you shove. There are ten levels, and your fewest moves for each is saved between runs.

![Crate Expectations being played](../images/samples/crate-expectations.gif){ loading=lazy }

[:octicons-mark-github-16: View the source](https://github.com/CrazyPickleStudios/Brine2D-Demos/tree/main/CrateExpectations)

## Running the Demo

You need the .NET 10 SDK. See the [Samples overview](index.md#running-a-demo) for platform notes.

```bash
git clone https://github.com/CrazyPickleStudios/Brine2D-Demos.git
cd Brine2D-Demos
dotnet run --project CrateExpectations
```

## Controls

| Action | Keyboard and mouse | Gamepad |
|---|---|---|
| Walk | Arrow keys or WASD | D-pad or left stick |
| Undo | Z or Backspace | B |
| Restart the level | R | Y |
| Start a level, or continue | Enter or Space | A or Start |
| Back to title, then quit | Esc | Back |

## What's Demonstrated

| Feature | Where to look |
|---|---|
| Game rules in plain C#, separate from the engine | `Gameplay/Warehouse.cs` |
| Undo, by keeping a history of moves | `Warehouse.Undo` |
| Levels as plain text | `Gameplay/LevelLibrary.cs` |
| Smooth grid movement with `PositionTweenComponent` | `GameScene.Slide` |
| Draw order with `SpriteComponent.Layer` | `GameScene.CreateTile` |
| Rebuilding a level without reloading the scene | `GameScene.BuildLevel` |
| Saved progress with `ISaveData` | `Services/ProgressStore.cs` |
| A title menu with mouse, Tab and gamepad focus | `UI/TitleMenu.cs` |

---

## Further Reading

- [Save Data](../fundamentals/save-data.md)
- [Input Actions](../input/actions.md)
- [UICanvas](../ui/canvas.md)
