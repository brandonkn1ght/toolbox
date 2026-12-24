# Why the gun looks tiny

My rifle was the right size but looked like a toy on screen. A lot of that was the camera. A wide view squeezes everything in the middle smaller.

Field of view (FOV) is how wide the camera sees, in degrees. How much of the screen height something fills:

    fraction = size / (2 * distance * tan(fov / 2))      fov = up and down angle

| FOV up and down | Side to side (16:9) | 6 ft guy at 30 ft | At 100 ft |
|---|---|---|---|
| 50 | 79 | 21% | 6.4% |
| 60 | 91 | 17% | 5.2% |
| 75 (Godot default) | 108 | 13% | 3.9% |
| 90 | 121 | 10% | 3.0% |

Going from 75 to 60 makes everything 1.33 times bigger, and you don't touch the model. I use 60 now. The rest I got by holding the gun closer.

## Code

```gdscript
# how much of the screen height something fills, 1.0 = all of it
func screen_fraction(size_ft: float, distance_ft: float, fov_deg: float) -> float:
	return size_ft / (2.0 * distance_ft * tan(deg_to_rad(fov_deg) * 0.5))

# side to side angle -> the up and down angle Godot wants
func side_to_up_fov(side_deg: float, aspect: float) -> float:
	return rad_to_deg(2.0 * atan(tan(deg_to_rad(side_deg) * 0.5) / aspect))
```

- Godot's `fov` is up and down by default. Lots of games list side to side, so "90" there is about 59 in Godot on a 16:9 screen.
- Distance is straight out from the camera, not along the gun.
- Smaller FOV means you see less to the sides. Don't go too low.
