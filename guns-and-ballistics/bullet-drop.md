# Bullet drop over short range

A bullet starts falling the second it leaves the barrel. So how far it drops only depends on how long it's in the air.

    time = distance / speed
    drop = 0.5 * g * time^2        g = 32.17 ft/s^2

This skips air drag and sight height. Inside about 200 yd that's close enough for a game.

## Numbers (straight off the barrel, no sight zeroing)

| Bullet speed | 55 yd | 100 yd | 200 yd |
|---|---|---|---|
| 1,300 ft/s (pistol-ish) | 3.1 in | 10.3 in | 41 in |
| 3,000 ft/s (5.56 rifle) | 0.6 in | 1.9 in | 7.7 in |

Basically a real rifle round barely drops at game distances. If you want drop to matter, slow the bullet down.

## Code

```gdscript
func drop_in(distance_ft: float, speed_fps: float) -> float:
	var t: float = distance_ft / speed_fps
	return 0.5 * 32.17 * t * t * 12.0
```
