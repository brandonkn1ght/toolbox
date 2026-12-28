# Scope zoom that feels even

I wanted a scope I could wheel in as far as I like. Adding a fixed amount per click felt wrong. Going 1x to 2x is a huge jump, 50x to 51x is nothing. So each click multiplies instead.

    zoom = zoom * 1.25 for a click in, zoom / 1.25 for a click out
    view angle = 2 * atan(tan(normal angle / 2) / zoom)
    mouse turn = normal turn / zoom

Don't just divide the angle by the zoom. At 4x that gives 15 degrees. The right answer is 16.4.

## Numbers (60 degree view up and down, 1.25 a click)

| Clicks in | Zoom | View angle | 6 ft guy at 200 yd fills |
|---|---|---|---|
| 0 | 1x | 60 | 0.9% of the screen height |
| 3 | 2x | 32.9 | 1.7% |
| 6 | 3.8x | 17.2 | 3.3% |
| 10 | 9.3x | 7.1 | 8.1% |
| 15 | 28x | 2.3 | 25% |

## Code

```gdscript
func click(zoom: float, clicks: float) -> float:
	return maxf(zoom * pow(1.25, clicks), 1.0)

func view_angle(normal_deg: float, zoom: float) -> float:
	return rad_to_deg(2.0 * atan(tan(deg_to_rad(normal_deg) * 0.5) / zoom))

# glide to the new zoom instead of jumping. 0.08 s is where I started
func glide(shown: float, wanted: float, delta: float) -> float:
	return exp(lerpf(log(shown), log(wanted), 1.0 - exp(-delta / 0.08)))
```

- Dividing the mouse turn by the zoom means the same hand move slides the picture the same distance on screen at any zoom.
- Godot won't take a `fov` under 1 degree. From a 60 degree view that's about 66x. Past that, `set_frustum(2 * near * tan(angle / 2), Vector2.ZERO, near, far)` keeps going.
