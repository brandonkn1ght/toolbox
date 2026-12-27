# Leading a runner

A bullet takes time to get there, and the guy keeps running. So you aim ahead of him by however far he gets while it flies.

    time = distance / bullet speed
    lead = runner speed * time

## Numbers (2,800 ft/s bullet, guy running straight across)

| Runner | 60 yd | 100 yd | 200 yd |
|---|---|---|---|
| 9 ft/s (jog) | 7 in | 12 in | 23 in |
| 18 ft/s (run) | 14 in | 23 in | 46 in |

This skips air drag. Real bullets slow down, so the real lead is a bit more.

## The bug that got me

My game moves stuff 60 times a second. Each bullet step was checked against where the runner stood before that step. So he was up to 18 / 60 = 0.3 ft behind, which is 3.6 in. Perfect aim landed too far in front.

The fix is to work out where he is at the exact moment the bullet reaches him.

## Code

```gdscript
func lead_ft(distance_ft: float, bullet_fps: float, runner_fps: float) -> float:
	return runner_fps * distance_ft / bullet_fps

# before, after = where he was at the start and end of this step
# share = how far into the step the bullet reaches him, 0.0 to 1.0
func runner_at(before: Vector3, after: Vector3, share: float) -> Vector3:
	return before.lerp(after, share)
```

Move the runners first, then the bullets. Otherwise you don't have `after` yet.
