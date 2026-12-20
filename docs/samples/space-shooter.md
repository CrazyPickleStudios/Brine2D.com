---
title: Space Shooter
description: Galaga-inspired arcade shooter built with Brine2D
---

# Space Shooter

A Galaga-inspired arcade shooter with enemy formations, diving attacks, two-hit bosses and capture orbs that can steal your ship. The largest of the demo games.

[:octicons-mark-github-16: View the source](https://github.com/CrazyPickleStudios/Brine2D-Demos/tree/main/SpaceShooter)

## Running the Demo

You need the .NET 10 SDK.

```bash
git clone https://github.com/CrazyPickleStudios/Brine2D-Demos.git
cd Brine2D-Demos
dotnet run --project SpaceShooter
```

## Controls

| Action | Keyboard | Gamepad |
|---|---|---|
| Move | Left / Right | Left stick |
| Fire | Space | A |
| Start | Any key | Any button |

## Rules

Bosses take two hits. If a capture orb catches you, you lose a life and the boss keeps your ship. Destroy that boss to get the ship back as an extra life.

## What's Demonstrated

| Feature | Where to look |
|---|---|
| Services registered as scoped and singleton | `Program.cs` |
| Systems and behaviors working together | `Scenes/GameScene.cs` |
| Curved flight paths | `Movement/` |
| Enemy AI and formation management | `Enemies/` |
| Entity prefabs | `Weapons/BulletSpawnerService.cs`, `Capture/CaptureOrbSpawnerService.cs` |
| Multi-frame state such as capture, rescue and respawn | `Player/PlayerLifecycleService.cs` |
| Drawing without sprites | `Capture/CaptureOrbRenderSystem.cs` |
| Particle explosions | `Effects/` |
| Saved high score | `Scoring/` |

---

## Further Reading

- [ECS Queries](../ecs/queries.md)
- [ECS Systems](../ecs/systems.md)
- [Particles](../rendering/particles.md)
