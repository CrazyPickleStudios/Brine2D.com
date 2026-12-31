---
title: Tutorials
description: Step-by-step tutorials to master Brine2D game development
---

# Tutorials

Welcome to the Brine2D tutorials! These hands-on guides will take you from basic concepts to building complete game systems. Each tutorial includes working code examples and explains the "why" behind each step.

## Learning Path

We recommend following these tutorials in order, but feel free to jump to topics that interest you most.

```mermaid
graph LR
    A["Moving Sprites"] --> B["Animation System"]
    B --> C["Collision Detection"]
    C --> D["Platformer"]

    style A fill:#1e3a5f,stroke:#569cd6,stroke-width:2px,color:#fff
style B fill:#2d5016,stroke:#4ec9b0,stroke-width:2px,color:#fff
style C fill:#2d5016,stroke:#4ec9b0,stroke-width:2px,color:#fff
style D fill:#2d5016,stroke:#4ec9b0,stroke-width:2px,color:#fff
```

---

## Available Tutorials

### [Moving Sprites](moving-sprites.md)
**Difficulty:** Beginner | **Time:** 15 minutes

Learn the fundamentals of sprite rendering in Brine2D. You'll load textures, draw sprites, and create smooth movement with delta time.

**What you'll learn:**

- Loading textures with `IAssetLoader`
- Drawing sprites at screen positions
- Handling keyboard input for movement
- Using delta time for frame-rate independent motion
- Working with `Vector2` for positions

**Prerequisites:** Completed [Quick Start](../getting-started/quickstart.md)

---

### [Animation System](animations.md)

**Difficulty:** Beginner | **Time:** 20 minutes

Master Brine2D's sprite animation system. Create walking, running, and action animations from sprite sheets.

**What you'll learn:**

- Loading sprite sheets or Aseprite exports
- Creating `AnimationClip` objects
- Using `AnimatorComponent` to play animations
- Switching between animations with a state machine
- Controlling animation speed and looping

**Prerequisites:** [Moving Sprites](moving-sprites.md)

**Key Concepts:**

- Sprite sheets and frame extraction
- Animation clips with multiple frames
- Frame duration and timing
- Looping vs one-shot animations

---

### [Collision Detection](collision.md)
**Difficulty:** Intermediate | **Time:** 30 minutes

Implement collision detection and response using Brine2D's collision system. Build interactive objects and solid walls.

**What you'll learn:**

- Understanding `Box2DPhysicsSystem` and `PhysicsBodyComponent`
- Creating box, circle and capsule shapes
- Reacting to collisions and triggers
- Using collision layers
- Attaching extra sensor shapes to a body

**Prerequisites:** [Animation System](animations.md)

**Key Concepts:**

- Collision shapes (boxes, circles and capsules)
- Static, dynamic and kinematic bodies
- Contact events and triggers
- Collision layers and masks

---

### [Building a Platformer](platformer.md)
**Difficulty:** Intermediate | **Time:** 45 minutes

Create a 2D platformer with a kinematic character controller, jumping, terrain, one-way platforms and moving platforms.

**What you'll learn:**

- Moving a `KinematicCharacterBody` with `MoveAndSlide`
- Gravity and jumping
- Static terrain, including chain shapes for curved ground
- One-way and moving platforms
- Landing and airborne events

**Prerequisites:** [Collision Detection](collision.md)

**Covers:**

- `Box2DPhysicsSystem` and the kinematic character systems
- Collision layers for terrain, platforms and the player
- Fixed-timestep movement in `OnFixedUpdate`

---

## Tutorial Code

The engine repository includes runnable projects you can compare against:

- `samples/GettingStarted` has four small projects: HelloBrine, SceneBasics, DependencyInjection and InputAndText
- `samples/FeatureDemos` is a menu of twelve demos, described in [FeatureDemos](../samples/feature-demos.md)

Run a project from the repository root with `dotnet run --project <path>`.

---

## Tips for Learning

### 1. **Run the Code First**
Before reading each tutorial, run the demo scene to see what you're building. Understanding the end goal helps you learn faster.

### 2. **Experiment and Break Things**
After completing a tutorial, modify the code:
- Change animation speeds
- Add more collision objects
- Adjust physics parameters

Breaking things teaches you how they work!

### 3. **Use the Logger**
Brine2D uses `ILogger<T>` for debugging. Add log messages to understand execution flow:

```csharp
Logger.LogInformation("Player collided with {Object}", collision.Name);
```

### 4. **Read the API Docs**
Each tutorial references API documentation. Open them side-by-side:
- [API Reference](../api/index.md)

### 5. **Ask Questions**
Stuck? Check out:
- [Getting Started](../getting-started/index.md)
- [GitHub Discussions](https://github.com/CrazyPickleStudios/Brine2D/discussions)

---

## After the Tutorials

Once you've completed these tutorials, you'll be ready to:

1. **Build Your Own Game** - You have all the tools!
2. **Study the Samples** - See [Samples](../samples/index.md) for complete game examples

---

## What's Included in Each Tutorial

Every tutorial follows the same structure:

| Section | Description |
|---------|-------------|
| **Overview** | What you'll build and why it matters |
| **Prerequisites** | What you need to know first |
| **Setup** | Project setup and dependencies |
| **Step-by-Step** | Guided implementation with explanations |
| **Complete Code** | Full working example |
| **Challenges** | Exercises to extend what you learned |
| **Next Steps** | Where to go from here |

---

## Ready to Start?

Jump into [Moving Sprites](moving-sprites.md) to begin your Brine2D journey, or pick any tutorial that interests you!

Happy game dev!