# Stop fast stuff from flying through walls

A physics engine only checks where things are 60 times a second. Throw a ball fast enough and it's in front of the wall on one check and past the middle on the next. The engine then shoves it out the far side, or never sees a hit at all.

    step = speed / checks_per_second
    risky when step > half the wall + ball radius

I threw a tennis ball size ball (2.6 in) at a 4 in wall in Godot 4.7 with Jolt (the physics engine), 200 throws per speed. The math says it gets risky around 16 ft/s. Nothing got through at 20, and it started leaking at 24.

| Speed | Moves per check | Got through | Got through with the fix |
|---|---|---|---|
| 30 ft/s | 6 in | 63 | 0 |
| 60 ft/s | 12 in | 132 | 0 |
| 100 ft/s | 20 in | 159 | 0 |

The fix is one switch. It makes the engine check the whole path between the two spots, not just the end.

```gdscript
var ball := RigidBody3D.new()
ball.continuous_cd = true  # off by default
```

- Turn it on for anything thrown. Leave it off for slow stuff, it's extra work for the engine.
- Don't do bullets this way. Check a straight line instead.
