---
title: Samples
description: Complete demo games and feature examples for Brine2D
---

# Samples

Learn by reading and running real code.

## Demo Games

Small, complete games, each in its own folder of the [Brine2D-Demos](https://github.com/CrazyPickleStudios/Brine2D-Demos) repository. There are nine, each small enough to read in a sitting.

<div class="grid cards" markdown>

-   [![Brick Breaker being played](../images/samples/brick-breaker.gif){ loading=lazy }](brick-breaker.md)

    **[Brick Breaker](brick-breaker.md)**

-   [![Snake being played](../images/samples/snake.gif){ loading=lazy }](snake.md)

    **[Snake](snake.md)**

-   [![Crate Expectations being played](../images/samples/crate-expectations.gif){ loading=lazy }](crate-expectations.md)

    **[Crate Expectations](crate-expectations.md)**

-   [![Off the Hook being played](../images/samples/off-the-hook.gif){ loading=lazy }](off-the-hook.md)

    **[Off the Hook](off-the-hook.md)**

-   [![Rock Bottom being played](../images/samples/rock-bottom.gif){ loading=lazy }](rock-bottom.md)

    **[Rock Bottom](rock-bottom.md)**

-   [![Sandbox Siege being played](../images/samples/sandbox-siege.gif){ loading=lazy }](sandbox-siege.md)

    **[Sandbox Siege](sandbox-siege.md)**

-   [![Jump Start being played](../images/samples/jump-start.gif){ loading=lazy }](jump-start.md)

    **[Jump Start](jump-start.md)**

-   [![Space Rocks being played](../images/samples/space-rocks.gif){ loading=lazy }](space-rocks.md)

    **[Space Rocks](space-rocks.md)**

-   [![Space Shooter being played](../images/samples/space-shooter.gif){ loading=lazy }](space-shooter.md)

    **[Space Shooter](space-shooter.md)**

</div>

| Game | What it is | Good for learning | Source |
|---|---|---|---|
| [Brick Breaker](brick-breaker.md) | Paddle, ball and bricks | Box2D physics and behaviors. Start here | [GitHub](https://github.com/CrazyPickleStudios/Brine2D-Demos/tree/main/BrickBreaker) |
| [Snake](snake.md) | Grid-based classic | Fixed-step game logic and input buffering | [GitHub](https://github.com/CrazyPickleStudios/Brine2D-Demos/tree/main/Snake) |
| [Crate Expectations](crate-expectations.md) | A warehouse puzzle | Keeping game rules apart from the engine, undo, saving progress | [GitHub](https://github.com/CrazyPickleStudios/Brine2D-Demos/tree/main/CrateExpectations) |
| [Off the Hook](off-the-hook.md) | A river crossing, from the riverbed up | Drawing a whole scene with a custom render system | [GitHub](https://github.com/CrazyPickleStudios/Brine2D-Demos/tree/main/OffTheHook) |
| [Rock Bottom](rock-bottom.md) | A bomb-laying arena brawler | Events, chain reactions and computer opponents | [GitHub](https://github.com/CrazyPickleStudios/Brine2D-Demos/tree/main/RockBottom) |
| [Sandbox Siege](sandbox-siege.md) | A tower defense where the towers are the walls | Pathfinding, data-driven design and mouse input | [GitHub](https://github.com/CrazyPickleStudios/Brine2D-Demos/tree/main/SandboxSiege) |
| [Jump Start](jump-start.md) | A platformer | Tiled maps, a character controller, animation and a following camera | [GitHub](https://github.com/CrazyPickleStudios/Brine2D-Demos/tree/main/JumpStart) |
| [Space Rocks](space-rocks.md) | Rotate, thrust and shoot | Factories, parent and child entities, particles | [GitHub](https://github.com/CrazyPickleStudios/Brine2D-Demos/tree/main/SpaceRocks) |
| [Space Shooter](space-shooter.md) | Galaga-inspired shooter | Entity prefabs, curved flight paths, multi-frame state | [GitHub](https://github.com/CrazyPickleStudios/Brine2D-Demos/tree/main/SpaceShooter) |

Each demo has its own README in the repository with its controls and a table of the engine features it uses.

## Running a Demo

You need the .NET 10 SDK. Brine2D comes from NuGet, so on Windows there is nothing else to install. Linux and macOS also need the system HarfBuzz and FreeType libraries, which Brine2D uses to draw text.

```bash
git clone https://github.com/CrazyPickleStudios/Brine2D-Demos.git
cd Brine2D-Demos
dotnet run --project Snake
```

Relative asset paths resolve against the build output folder, so a demo runs the same from any working directory. You can also open `Brine2D-Demos.slnx` and pick a startup project.

## Feature Demos

Small scenes that each show one engine feature. They live in the main Brine2D repository.

[Overview and controls](feature-demos.md)
