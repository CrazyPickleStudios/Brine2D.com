---
title: Jump Start
description: Platformer demo built with Brine2D
---

# Jump Start

A platformer in three levels. Your ship is out of power, and a crystal to jump-start it lies at the end of each one. Run, jump and stomp past pits, spikes and bees, ride springs, and save your place at the flags.

![Jump Start being played](../images/samples/jump-start.gif){ loading=lazy }

[:octicons-mark-github-16: View the source](https://github.com/CrazyPickleStudios/Brine2D-Demos/tree/main/JumpStart)

## Running the Demo

You need the .NET 10 SDK. See the [Samples overview](index.md#running-a-demo) for platform notes.

```bash
git clone https://github.com/CrazyPickleStudios/Brine2D-Demos.git
cd Brine2D-Demos
dotnet run --project JumpStart
```

## Controls

| Action | Keyboard and mouse | Gamepad |
|---|---|---|
| Walk | Left / Right or A / D | D-pad or left stick |
| Jump (hold to go higher) | Space, W or Up | A |
| Show collision shapes | F1 |  |
| Pause | P | Start |
| Start, or continue | Enter or Space | A or Start |
| Back to title, then quit | Esc | Back |

## What's Demonstrated

| Feature | Where to look |
|---|---|
| Levels made in Tiled: tile layers, object layers and map properties | `assets/maps/` |
| Turning a map into entities: merged colliders and objects by type | `Services/LevelFactory.cs` |
| A character controller with `KinematicCharacterBody` | `Behaviors/PlayerBehavior.cs` |
| Coyote time, jump buffering and variable jump height | `Gameplay/PlatformerMovement.cs` |
| One-way platforms and trigger sensors | `Services/LevelFactory.cs`, `Services/ContactService.cs` |
| Animation clips and state machines | `Services/LevelFactory.cs` |
| Separate PNGs packed into one texture, declared in an `AssetManifest` | `Services/GameSprites.cs` |
| A following camera and a letterboxed 1280x720 picture | `CameraFollowComponent`, `Program.cs` |
| Parallax scrolling with a custom render system | `Rendering/BackdropRenderSystem.cs` |
| Looping music and sound effects | `Services/GameSounds.cs` |

---

## Further Reading

- [Loading Tilemaps](../tilemaps/loading.md)
- [Kinematic Character](../collision/kinematic-character.md)
- [Animation State Machine](../animation/state-machine.md)
- [Cameras](../rendering/cameras.md)
