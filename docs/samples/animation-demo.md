---
title: Animation Demo
description: Where to see Brine2D animation in a running game
---

# Animation Demo

There is no standalone animation demo. The animation system is used in the [Jump Start](jump-start.md) platformer, in the [Brine2D-Demos](https://github.com/CrazyPickleStudios/Brine2D-Demos/tree/main/JumpStart) repository.

## What Jump Start Shows

| Feature | Where to look |
|---|---|
| `AnimatorComponent` with clips built from atlas regions (`AnimationClip.FromAtlasRegions`) | `Services/LevelFactory.cs` |
| A state machine for the player's animation | `Services/LevelFactory.cs` |
| Clips for coins, slimes, bees and the checkpoint flag, with state transitions | `Services/LevelFactory.cs` |
| An atlas of separate PNGs packed into one texture | `Services/GameSprites.cs` |

## Running the Demo

```bash
git clone https://github.com/CrazyPickleStudios/Brine2D-Demos.git
cd Brine2D-Demos
dotnet run --project JumpStart
```

The controls are in the demo's README: Left/Right or A/D to walk, Space, W or Up to jump, P to pause.

---

## Further Reading

- [Animation System Overview](../animation/index.md)
- [State Machine](../animation/state-machine.md)
- [Blend Trees](../animation/blend-trees.md)
- [Layers](../animation/layers.md)
- [Aseprite Integration](../animation/aseprite.md)
- [Animation tutorial](../tutorials/animations.md)
