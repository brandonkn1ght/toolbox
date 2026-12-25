# Speed limits that break on fast screens

My gun sways with my steps, and I capped it so it never sways faster than a real runner. It was fine at 60 fps. On a faster screen the sway fell way behind the feet.

The game moves the body 60 times a second, but a 240 fps screen draws 4 pictures in that time. So the whole move lands on one picture and the other three get nothing. The cap is per picture, so it cuts that one move down and throws the rest away.

    cap per picture = most_per_second / fps

The fix is to keep what got cut and use it on the next pictures. I ran the math with feet at 3.7 steps a second and a cap of 4.5:

| Screen | Sway before | Sway after |
|---|---|---|
| 60 fps | 3.7 | 3.7 |
| 120 fps | 2.25 | 3.7 |
| 144 fps | 1.88 | 3.7 |
| 240 fps | 1.13 | 3.7 |

## Code

```gdscript
const MOST_STEPS_PER_S := 4.5
const MOST_OWED := PI * 0.5  # half a step, one step = PI

var _owed := 0.0
var _sway := 0.0

# call every picture. turned = how far the walk moved since the last one, often 0
func move_sway(turned: float, delta: float) -> void:
	_owed = minf(_owed + turned, MOST_OWED)
	var step := minf(_owed, MOST_STEPS_PER_S * PI * delta)
	_owed -= step
	_sway = fmod(_sway + step, TAU)
```

- Put a limit on what's owed too. Without it, the sway keeps going after you stop running.
- Same bug can hit anything that moves in `_physics_process` and gets capped in `_process`.
- Test at 60 and 240. At 60 you'll never see it.
