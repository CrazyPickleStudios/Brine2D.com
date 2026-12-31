---
title: Curves & Paths
description: Build smooth paths from Bezier curves with BezierCurve and CurvePath, and move entities along them at constant speed
---

# Curves & Paths

`BezierCurve` describes a smooth curve between two points. `CurvePath` joins several curves into one path and lets you move along it at a steady speed. Use them for enemy flight paths, camera rails, projectile arcs, drawn trails or anything else that should follow a curve instead of a straight line.

Both live in `Brine2D.Core` and work on `Vector2` world positions. They have no dependency on entities or rendering.

---

## BezierCurve

`BezierCurve` is a cubic curve: a start point, two control points and an end point. The curve leaves the start heading toward `control1` and arrives at the end coming from `control2`. It does not pass through the control points.

```csharp
var curve = new BezierCurve(
	start:    new Vector2(100, 400),
	control1: new Vector2(100, 100),
	control2: new Vector2(500, 100),
	end:      new Vector2(500, 400));

var middle  = curve.GetPoint(0.5f);
var heading = curve.GetTangent(0.5f);
```

Two helpers build the simpler cases as cubic curves:

```csharp
var arc  = BezierCurve.Quadratic(new Vector2(0, 300), new Vector2(200, 0), new Vector2(400, 300));
var line = BezierCurve.Line(new Vector2(0, 0), new Vector2(300, 0));
```

### Members

| Member | Description |
|--------|-------------|
| `BezierCurve(start, control1, control2, end)` | Creates a cubic curve |
| `Quadratic(start, control, end)` | Static. A curve with one control point, stored as an equivalent cubic |
| `Line(start, end)` | Static. A straight segment stored as a cubic |
| `Start`, `Control1`, `Control2`, `End` | The four points. Read-only |
| `GetPoint(t)` | Position at parameter `t`, which is clamped to 0 to 1 |
| `GetTangent(t)` | Unit vector for the direction of travel at `t`, clamped to 0 to 1 |
| `GetLength(segments = 32)` | Approximate length, measured by summing straight segments. `segments` must be at least 1 |

`BezierCurve` is a readonly struct and supports `==` and `!=`.

!!! note
	`t` is a curve parameter, not a distance. Equal steps in `t` cover different distances along most curves, so a sprite driven by `GetPoint(t)` speeds up and slows down. Use `CurvePath` for constant speed.

---

## CurvePath

A path built from curves measures them once, when it is created. After that, `GetPointAtDistance` converts a distance in world units into a position, so adding `speed * deltaTime` to a distance each frame gives constant speed on every part of the path.

```csharp
var path = new CurvePath(
[
	BezierCurve.Quadratic(new Vector2(0, 300), new Vector2(200, 0), new Vector2(400, 300)),
	BezierCurve.Line(new Vector2(400, 300), new Vector2(700, 300)),
	new BezierCurve(
		new Vector2(700, 300), new Vector2(900, 300),
		new Vector2(900, 100), new Vector2(1100, 100))
]);

var position = path.GetPointAtDistance(250f);
var heading  = path.GetTangentAtDistance(250f);
```

This behavior moves an entity along a path and turns it to face the way it travels:

```csharp
public class PathFollowerBehavior : Behavior
{
	private TransformComponent _transform = null!;
	private float _distance;

	public CurvePath? Path { get; set; }
	public float Speed { get; set; } = 150f;

	public override void OnStart()
	{
		_transform = Entity.GetComponent<TransformComponent>()!;
	}

	public override void Update(GameTime gameTime)
	{
		if (Path is null)
			return;

		_distance = Math.Min(_distance + Speed * (float)gameTime.DeltaTime, Path.Length);

		var tangent = Path.GetTangentAtDistance(_distance);
		_transform.Position = Path.GetPointAtDistance(_distance);
		_transform.Rotation = MathF.Atan2(tangent.Y, tangent.X);
	}
}
```

The rotation is in radians and assumes the sprite faces along the positive X axis.

To loop, wrap the distance instead of clamping it:

```csharp
_distance = (_distance + Speed * (float)gameTime.DeltaTime) % Path.Length;
```

A loop only looks smooth when the last curve ends where the first one starts.

### Members

| Member | Description |
|--------|-------------|
| `CurvePath(IEnumerable<BezierCurve> curves, samplesPerCurve = 32)` | Creates a path from curves traveled in order. At least one is required |
| `CurvePath(BezierCurve curve, samplesPerCurve = 32)` | Creates a path from a single curve |
| `Length` | Total measured length in world units |
| `Curves` | The curves, in travel order |
| `GetPointAtDistance(distance)` | Position after traveling `distance`, clamped to 0 to `Length` |
| `GetTangentAtDistance(distance)` | Unit direction of travel after `distance`, clamped to 0 to `Length` |
| `GetPoint(progress)` | Position at a fraction of the total length, 0 at the start and 1 at the end |
| `GetTangent(progress)` | Unit direction at a fraction of the total length |

`samplesPerCurve` is how many segments each curve is measured with. A higher value gives a more even speed on tight curves and costs more when the path is created. It must be at least 1.

---

## Drawing a Path

For a debug view, sample the path and connect the points:

```csharp
private static void DrawPath(IRenderer renderer, CurvePath path)
{
	const int steps = 64;
	var previous = path.GetPoint(0f);

	for (var i = 1; i <= steps; i++)
	{
		var point = path.GetPoint(i / (float)steps);
		renderer.DrawLine(previous, point, Color.Cyan, 2f);
		previous = point;
	}
}
```

Because `CurvePath.GetPoint(progress)` works from distance, the points come out roughly evenly spaced.

---

## Things to Know

- `GetPoint` and `GetTangent` on a `BezierCurve` clamp `t` to the range 0 to 1. `CurvePath` clamps distances to 0 and `Length`. Neither one wraps, so loop or ping-pong in your own code.
- `GetLength` and `CurvePath.Length` are approximations made of straight segments, so they come out slightly short on tight curves. Raise `segments` or `samplesPerCurve` if that matters.
- `CurvePath` does not require the curves to connect. If one curve ends somewhere other than where the next begins, the position jumps at that point.
- The path is measured once. `BezierCurve` is immutable, so to change a path, build a new `CurvePath`.
- `GetTangent` returns `Vector2.Zero` only when the whole curve collapses to a single point. When control points coincide with an end point, it samples just inside the curve so the direction stays valid.
- A curve made with `Quadratic` is stored as a cubic, so `Control1` and `Control2` hold the converted points and not the control point you passed in.

---

## Related

- [Timers & Cooldowns](timers.md): driving a distance or progress value over time
- [Game Loop](game-loop.md): how `GameTime` reaches your update code
- [Components](../ecs/components.md): `TransformComponent` and other per-entity data
- [Primitives](../rendering/primitives.md): drawing lines and shapes
- [What's New in 2.0](../whats-new/v-2.0.md)
