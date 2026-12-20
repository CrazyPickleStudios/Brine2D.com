---
title: Space Rocks
description: Rock-shooter demo built with Brine2D
---

# Space Rocks

A classic rock shooter: rotate, thrust and blast your way through waves of drifting rocks while a saucer takes pot-shots at you.

[:octicons-mark-github-16: View the source](https://github.com/CrazyPickleStudios/Brine2D-Demos/tree/main/SpaceRocks)

## Running the Demo

You need the .NET 10 SDK.

```bash
git clone https://github.com/CrazyPickleStudios/Brine2D-Demos.git
cd Brine2D-Demos
dotnet run --project SpaceRocks
```

## Controls

| Action | Keyboard | Gamepad |
|---|---|---|
| Turn | Left / Right or A / D | Left stick |
| Thrust | Up or W | A |
| Fire | Space | X |
| Start or restart | Enter | Start |
| Back to title, or quit from it | Esc | Back |

## Rules

Large rocks split into medium ones, then small ones, and smaller rocks are worth more. A new ship is shielded for three seconds. You get an extra life every 10,000 points.

## What's Demonstrated

| Feature | Where to look |
|---|---|
| Components, systems and cached queries | `Components/`, `Systems/` |
| Behaviors with constructor injection | `Behaviors/` |
| Factories that build entities, services that hold the rules | `Services/` |
| Parent and child entities | `Services/ShipFactory.cs` |
| Box2D triggers, layers, masks and teleporting | `Common/CollisionLayers.cs`, `Systems/ScreenWrapSystem.cs` |
| Particle bursts that clean themselves up | `Services/EffectsService.cs` |
| A custom render system | `Rendering/StarfieldRenderSystem.cs` |
| Input actions and gamepad rumble | `Controls/GameActions.cs`, `Scenes/GameScene.cs` |
| Texture atlas built at load time | `Services/GameSprites.cs` |
| Fade transitions between scenes | `Scenes/` |

---

## Further Reading

- [ECS Systems](../ecs/systems.md)
- [Particles](../rendering/particles.md)
- [Texture Atlasing](../rendering/texture-atlasing.md)
- [Scene Transitions](../scenes/transitions.md)
