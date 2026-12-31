---
title: Snake
description: Grid-based Snake demo built with Brine2D
---

# Snake

Steer the snake around the grid, eat the animals, and don't hit a wall or yourself. The snake speeds up as it eats, and your best score is saved between runs.

![Snake being played](../images/samples/snake.gif){ loading=lazy }

[:octicons-mark-github-16: View the source](https://github.com/CrazyPickleStudios/Brine2D-Demos/tree/main/Snake)

## Running the Demo

You need the .NET 10 SDK. See the [Samples overview](index.md#running-a-demo) for platform notes.

```bash
git clone https://github.com/CrazyPickleStudios/Brine2D-Demos.git
cd Brine2D-Demos
dotnet run --project Snake
```

## Controls

| Action | Keyboard | Gamepad |
|---|---|---|
| Steer | Arrow keys or WASD | D-pad or left stick |
| Pause | P | Start |
| Start or play again | Enter or Space | A or Start |
| Back to title, then quit | Esc | Back |

## What's Demonstrated

| Feature | Where to look |
|---|---|
| Game rules in plain C#, separate from the engine | `Gameplay/SnakeBoard.cs` |
| A system that applies one rule to every matching entity | `Systems/GridPositionSystem.cs` |
| A render system that draws with no entities | `Rendering/BoardRenderSystem.cs` |
| Input buffering so quick turns are not dropped | `GameScene.QueueTurn` |
| Fixed-step logic driven by an accumulated timer | `GameScene.Advance` |
| Recycling entities instead of reallocating them | `GameScene.MoveBody` |
| A saved high score with `ISaveData` | `Services/HighScoreStore.cs` |
| A title menu built from `UIButton`, `UIPanel`, `UILabel` and `UIImage` | `UI/TitleMenu.cs` |

---

## Further Reading

- [ECS Systems](../ecs/systems.md)
- [Input Actions](../input/actions.md)
- [UICanvas](../ui/canvas.md)
