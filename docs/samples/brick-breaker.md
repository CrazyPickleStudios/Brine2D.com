---
title: Brick Breaker
description: Paddle-and-ball demo built with Brine2D
---

# Brick Breaker

Clear the bricks with a bouncing ball, keep it in play with the paddle, and survive as many levels as you can. A good first demo to read.

[:octicons-mark-github-16: View the source](https://github.com/CrazyPickleStudios/Brine2D-Demos/tree/main/BrickBreaker)

## Running the Demo

You need the .NET 10 SDK.

```bash
git clone https://github.com/CrazyPickleStudios/Brine2D-Demos.git
cd Brine2D-Demos
dotnet run --project BrickBreaker
```

## Controls

| Action | Keyboard | Gamepad |
|---|---|---|
| Move | Left / Right or A / D | Left stick |
| Launch the ball | Space | A |
| Back to title | Esc | - |

## What's Demonstrated

| Feature | Where to look |
|---|---|
| App setup, DI and scene registration | `Program.cs` |
| Entities built from components | `Scenes/GameScene.cs` |
| Behaviors as per-entity logic | `Gameplay/PaddleBehavior.cs`, `Gameplay/BallBehavior.cs` |
| Box2D static, kinematic and dynamic bodies, collision events | `Scenes/GameScene.cs`, `Gameplay/BallBehavior.cs` |
| Input actions | `Controls/GameActions.cs` |
| Scoped services for per-session state | `Services/GameSession.cs` |
| Asset manifest and generated `Assets.*` paths | `Services/GameSounds.cs` |
| `UICanvas` HUD | `Scenes/`, `UI/UICanvasRenderSystem.cs` |

---

## Further Reading

- [Collision](../collision/index.md)
- [Input Actions](../input/actions.md)
- [Asset Manifests](../assets/manifests.md)
