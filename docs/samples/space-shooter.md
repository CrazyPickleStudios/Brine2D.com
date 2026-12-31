---
title: Space Shooter
description: Galaga-inspired arcade shooter built with Brine2D
---

# Space Shooter

A Galaga-inspired arcade shooter with enemy formations, diving attacks, two-hit bosses and capture orbs that can steal your ship. The largest of the demo games.

![Space Shooter being played](../images/samples/space-shooter.gif){ loading=lazy }

[:octicons-mark-github-16: View the source](https://github.com/CrazyPickleStudios/Brine2D-Demos/tree/main/SpaceShooter)

## Running the Demo

You need the .NET 10 SDK. See the [Samples overview](index.md#running-a-demo) for platform notes.

```bash
git clone https://github.com/CrazyPickleStudios/Brine2D-Demos.git
cd Brine2D-Demos
dotnet run --project SpaceShooter
```

## Controls

| Action | Keyboard | Gamepad |
|---|---|---|
| Move | Left / Right or A / D | D-pad or left stick |
| Fire | Space | A |
| Start or play again | Enter or Space | A or Start |
| Pause | P | Start |
| Back to title, then quit | Esc | Back |

## Rules

Enemies fly in and sway in formation, then peel off to dive at you, alone or in small groups (never more than four at once). Bosses take two hits, and are worth more while diving. If a capture orb catches you, you lose a life and the boss keeps your ship. Destroy that boss to get the ship back as an extra life.

## What's Demonstrated

| Feature | Where to look |
|---|---|
| Services registered as scoped and singleton, named physics layers | `Program.cs`, `Common/CollisionLayers.cs` |
| Systems and behaviors working together | `Systems/`, `Behaviors/`, `Scenes/GameScene.cs` |
| Curved flight paths (`CurvePath`) | `Systems/PathFollowSystem.cs`, `Common/DiveCurveLibrary.cs` |
| Enemy AI and formation management | `Behaviors/EnemyDiveBehavior.cs`, `Services/FormationService.cs` |
| Entity prefabs | `Services/ShotFactory.cs`, `Services/CaptureOrbFactory.cs` |
| Multi-frame state such as capture, rescue and respawn | `Services/PlayerLifecycleService.cs`, `Behaviors/` |
| Drawing without sprites | `Rendering/CaptureOrbRenderSystem.cs` |
| Particle explosions | `Services/EffectsService.cs` |
| Saved high score with `ISaveData` | `Services/HighScoreStore.cs` |

---

## Further Reading

- [ECS Queries](../ecs/queries.md)
- [ECS Systems](../ecs/systems.md)
- [Particles](../rendering/particles.md)
