---
title: Off the Hook
description: River-crossing demo built with Brine2D
---

# Off the Hook

A river crossing, from the bottom up: guide five worms from the riverbed to the gaps at the surface. Dodge the fish, rest in the kelp, ride seaweed rafts through the current, and watch for dangling hooks.

![Off the Hook being played](../images/samples/off-the-hook.gif){ loading=lazy }

[:octicons-mark-github-16: View the source](https://github.com/CrazyPickleStudios/Brine2D-Demos/tree/main/OffTheHook)

## Running the Demo

You need the .NET 10 SDK. See the [Samples overview](index.md#running-a-demo) for platform notes.

```bash
git clone https://github.com/CrazyPickleStudios/Brine2D-Demos.git
cd Brine2D-Demos
dotnet run --project OffTheHook
```

## Controls

| Action | Keyboard and mouse | Gamepad |
|---|---|---|
| Hop | Arrow keys or WASD | D-pad or left stick |
| Pause | P | Start |
| Start or play again | Enter or Space | A or Start |
| Back to title, then quit | Esc | Back |

## What's Demonstrated

| Feature | Where to look |
|---|---|
| Game rules in plain C#, separate from the engine | `Gameplay/River.cs` |
| Movement as a function of time, with nothing to spawn or update | `Gameplay/Lane.cs`, `Gameplay/Hook.cs` |
| A custom render system that draws a whole scene without entities | `Rendering/RiverRenderSystem.cs` |
| `DrawTexture` with origin, rotation, scale, tint and flipping | `RiverRenderSystem.Draw` |
| Shapes and lines for the current, rafts and hooks | `RiverRenderSystem.DrawRaft`, `DrawHook` |
| Sound effects chosen from game events | `Services/GameSounds.cs`, `GameScene.React` |
| Input buffering | `GameScene.HandleMovement` |
| A saved high score with `ISaveData` | `Services/HighScoreStore.cs` |

---

## Further Reading

- [Drawing Primitives](../rendering/primitives.md)
- [Input Actions](../input/actions.md)
- [Save Data](../fundamentals/save-data.md)
