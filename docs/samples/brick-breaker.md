---
title: Brick Breaker
description: Paddle-and-ball demo built with Brine2D
---

# Brick Breaker

Clear the bricks with a bouncing ball, keep it in play with the paddle, and survive as many levels as you can. A good first demo to read.

![Brick Breaker being played](../images/samples/brick-breaker.gif){ loading=lazy }

[:octicons-mark-github-16: View the source](https://github.com/CrazyPickleStudios/Brine2D-Demos/tree/main/BrickBreaker)

## Running the Demo

You need the .NET 10 SDK. See the [Samples overview](index.md#running-a-demo) for platform notes.

```bash
git clone https://github.com/CrazyPickleStudios/Brine2D-Demos.git
cd Brine2D-Demos
dotnet run --project BrickBreaker
```

## Controls

| Action | Keyboard | Gamepad |
|---|---|---|
| Move | Left / Right or A / D | D-pad or left stick |
| Launch the ball | Space | A |
| Pause | P | Start |
| Start or play again | Enter or Space | A or Start |
| Back to title, then quit | Esc | Back |

## What's Demonstrated

| Feature | Where to look |
|---|---|
| App setup, DI and scene registration | `Program.cs` |
| Entities built from components | `Scenes/GameScene.cs` |
| Behaviors as per-entity logic, with no custom systems | `Behaviors/PaddleBehavior.cs`, `Behaviors/BallBehavior.cs` |
| Box2D static, kinematic and dynamic bodies, collision events | `Scenes/GameScene.cs`, `Behaviors/BallBehavior.cs` |
| Input actions | `Controls/GameActions.cs` |
| Scoped services for per-session state | `Services/GameSession.cs` |
| Asset manifest, generated `Assets.*` paths and preloading in `OnLoadAsync` | `Services/GameSprites.cs`, `Services/GameSounds.cs` |
| `UICanvas` HUD | `Scenes/` |
| A title menu built from `UIButton`, `UIPanel`, `UILabel` and `UIImage` | `UI/TitleMenu.cs` |
| Pausing with `World.IsPaused` | `Scenes/GameScene.cs` |

---

## Further Reading

- [Collision](../collision/index.md)
- [Input Actions](../input/actions.md)
- [Asset Manifests](../assets/manifests.md)
