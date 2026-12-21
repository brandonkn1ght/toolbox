# Bullet drop over short range

Gravity pulls a bullet down the whole time it flies, so drop depends only on flight time.

    time = distance / speed
    drop = 0.5 * g * time^2        g = 32.17 ft/s^2

Ignores air drag and sight height, which is fine inside ~200 yd for a game.

## Numbers (bore line, no zeroing)

| Bullet speed | 55 yd | 100 yd | 200 yd |
|---|---|---|---|
| 1,300 ft/s (pistol-ish) | 3.1 in | 10.3 in | 41 in |
| 3,000 ft/s (5.56 rifle) | 0.6 in | 1.9 in | 7.7 in |

Takeaway: a fast rifle barely drops at game ranges. If drop should matter, slow the bullet down.

## Code

```gdscript
func drop_in(distance_ft: float, speed_fps: float) -> float:
	var t: float = distance_ft / speed_fps
	return 0.5 * 32.17 * t * t * 12.0
```
