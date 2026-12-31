---
title: Rock Bottom
description: Arena brawler demo built with Brine2D
---

# Rock Bottom

A grid-based arena brawler: dwarves lay powder kegs to blast through the rock, grab potions, and try to be the last one standing against one to three computer dwarves.

![Rock Bottom being played](../images/samples/rock-bottom.gif){ loading=lazy }

[:octicons-mark-github-16: View the source](https://github.com/CrazyPickleStudios/Brine2D-Demos/tree/main/RockBottom)

## Running the Demo

You need the .NET 10 SDK. See the [Samples overview](index.md#running-a-demo) for platform notes.

```bash
git clone https://github.com/CrazyPickleStudios/Brine2D-Demos.git
cd Brine2D-Demos
dotnet run --project RockBottom
```

## Controls

| Action | Keyboard and mouse | Gamepad |
|---|---|---|
| Walk | Arrow keys or WASD | D-pad or left stick |
| Light a keg | Space | A |
| Restart | R | Y |
| Pause | P | Start |
| Start or play again | Enter or Space | A or Start |
| Back to title, then quit | Esc | Back |

## Rules

Blasts reach in a cross, break rock and set off any keg they touch. Green potions give one more keg at a time, red ones make blasts reach further and blue ones make you faster. If a match drags on, the cave roof collapses from the edges inward.

## What's Demonstrated

| Feature | Where to look |
|---|---|
| Game rules in plain C#, separate from the engine | `Gameplay/Arena.cs` |
| Rules reporting what happened through events | `Arena` events, `GameScene.On*` |
| Chain reactions and blast propagation | `Arena.Detonate`, `Arena.BlastCells` |
| A computer opponent: danger map and breadth-first search | `Gameplay/Brain.cs` |
| Custom components and systems | `Components/`, `Systems/` |
| Frame animation and pulsing a sprite's scale and tint | `Systems/BlastSystem.cs`, `Systems/BombPulseSystem.cs` |
| Carrying settings between scenes | `Services/MatchSettings.cs` |

---

## Further Reading

- [ECS Systems](../ecs/systems.md)
- [ECS Components](../ecs/components.md)
- [Sound Effects](../audio/sound-effects.md)
