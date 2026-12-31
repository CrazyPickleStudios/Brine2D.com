---
title: Timers & Cooldowns
description: Count down delays and repeating intervals with GameTimer, limit how often an action can happen with Cooldown, and keep both in step with a paused world
---

# Timers & Cooldowns

Two small classes cover the timing code most games write by hand. `GameTimer` counts down one cycle, either once ("respawn in 2 seconds") or repeatedly ("spawn an enemy every 0.5 seconds"). `Cooldown` limits how often an action can happen, such as firing a weapon or using an ability.

Neither one runs on its own. You call `Update` once per frame, and they only move forward when you do. That is what lets them pause with the world, as described under [Pausing](#pausing).

---

## GameTimer

A repeating timer returns how many cycles completed during an update. Most frames that is 0 or 1. After a long frame it can be more, so a spawner never loses a spawn.

```csharp
public class WaveSpawnerSystem : UpdateSystemBase
{
	private readonly GameTimer _spawnTimer = new(0.5f, repeating: true);

	public override void Update(IEntityWorld world, GameTime gameTime)
	{
		var spawns = _spawnTimer.Update(gameTime);

		for (var i = 0; i < spawns; i++)
			SpawnEnemy(world);
	}

	private void SpawnEnemy(IEntityWorld world)
	{
		var enemy = world.CreateEntity("Enemy");
		enemy.AddComponent<TransformComponent>();
	}
}
```

A one-shot timer returns 1 on the frame it finishes, then stops. Use `IsFinished` or `Progress` to react to it:

```csharp
public class RespawnBehavior : Behavior
{
	private readonly GameTimer _respawn = new(2f);

	public override void Update(GameTime gameTime)
	{
		if (_respawn.Update(gameTime) > 0)
			Respawn();
	}

	public void OnPlayerDied() => _respawn.Restart();

	private void Respawn() { /* put the player back */ }
}
```

### Members

| Member | Description |
|--------|-------------|
| `GameTimer(duration, repeating = false)` | Starts running immediately. `duration` is in seconds and must be greater than zero, otherwise `ArgumentOutOfRangeException` is thrown |
| `Duration` | Length of one cycle in seconds. Settable, with the same greater-than-zero rule |
| `Repeating` | Whether the timer restarts after each cycle. Settable |
| `Elapsed` | Seconds elapsed in the current cycle |
| `Remaining` | Seconds left in the current cycle |
| `Progress` | Progress through the current cycle, from 0 to 1 |
| `IsRunning` | `true` while `Update` advances the timer. A one-shot timer sets it to `false` when it finishes |
| `IsFinished` | `true` once a one-shot timer has completed. Always `false` for a repeating timer |
| `Update(float deltaSeconds)` | Advances the timer and returns the number of cycles completed |
| `Update(GameTime gameTime)` | Same, using the frame's `DeltaTime` |
| `Pause()` | Stops advancing without resetting |
| `Resume()` | Continues a paused timer. Does nothing for a finished one-shot timer |
| `Restart()` | Resets to the start of a cycle and runs |
| `Restart(float duration)` | Sets a new `Duration`, then restarts |

When a repeating timer completes a cycle, the time left over carries into the next one, so the interval does not drift. A call to `Update` with a delta of zero or less does nothing and returns 0.

---

## Cooldown

A cooldown starts ready. `TryUse()` returns `true` and starts the cooldown when it was ready, and `false` when it was not. Call `Update` every frame to count it down.

```csharp
public class TurretBehavior : Behavior
{
	private readonly Cooldown _reload = new(0.25f);

	public override void Update(GameTime gameTime)
	{
		_reload.Update(gameTime);

		if (Input.IsKeyDown(Key.Space) && _reload.TryUse())
			Fire();
	}

	private void Fire() { /* spawn a bullet */ }
}
```

`Progress` goes from 0 just after use to 1 when ready, which suits a cooldown bar or radial.

```csharp
renderer.DrawRectangleFilled(x, y, 60f * _reload.Progress, 6f, Color.Cyan);
```

### Members

| Member | Description |
|--------|-------------|
| `Cooldown(duration)` | Ready to use. `duration` is in seconds and must not be negative. Zero is allowed and makes `TryUse` always succeed |
| `Duration` | Seconds the cooldown lasts after each use. Settable, with the same rule |
| `Remaining` | Seconds until ready again. Zero when ready |
| `IsReady` | `true` when `Remaining` is zero |
| `Progress` | 0 just after use, 1 when ready. Always 1 for a zero duration |
| `TryUse()` | Starts the cooldown and returns `true` if it was ready. Returns `false` and changes nothing otherwise |
| `Update(float deltaSeconds)` | Counts down. Never goes below zero |
| `Update(GameTime gameTime)` | Same, using the frame's `DeltaTime` |
| `Reset()` | Makes the cooldown ready immediately |

---

## Pausing

`World.IsPaused` stops update systems and behaviors that do not override `RunsWhenPaused` (see [Pausing the World](../ecs/systems.md#pausing-the-world)). A timer has no clock of its own, so it follows whatever code calls `Update`:

| Updated from | While the world is paused |
|--------------|---------------------------|
| An update system or behavior | Stops. The timer holds its value and continues on unpause |
| A system or behavior with `RunsWhenPaused` returning `true` | Keeps running |
| The scene's `OnUpdate` | Keeps running, because the scene's own update is not part of the world |

Gameplay timers belong in systems and behaviors, so a pause menu freezes spawners, respawns and weapon cooldowns without any extra code. Put a timer in the scene's `OnUpdate` when it should keep counting during a pause, such as a menu animation or an autosave interval.

`GameTimer.Pause()` and `Resume()` are separate from this. They stop one timer regardless of where it is updated.

---

## Things to Know

- A timer or cooldown does nothing until you call `Update`. A cooldown that is never updated never becomes ready again after its first use.
- Update before you test. In the turret above, `Update` runs before `TryUse` so a cooldown that expires this frame can be used this frame.
- A repeating `GameTimer` can report more than one cycle in a single update. Loop over the returned count, or the extra cycles are lost.
- `Resume()` does not revive a finished one-shot timer. Call `Restart()`.
- Setting `Repeating = true` on a one-shot timer that already finished does not restart it. Call `Restart()` as well.
- Changing `Cooldown.Duration` while it is running does not change `Remaining`. The new value applies from the next use.

---

## Related

- [Systems](../ecs/systems.md): update systems, `RunsWhenPaused` and pausing the world
- [Game Loop](game-loop.md): how `GameTime` and frame timing work
- [Components](../ecs/components.md): per-entity data that behaviors and systems read
- [What's New in 2.0](../whats-new/v-2.0.md)
