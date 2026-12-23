# Run steps that look real

My runner's legs looked sped up. I had capped the step at about 2 ft, so to keep up with a sprint the legs had to take 10 steps a second. Real people don't do that. They take longer steps, and only step a little faster.

Someone measured it, 154 runs from about 10 to 33 ft/s ([the study](https://pmc.ncbi.nlm.nih.gov/articles/PMC7595692/)). It comes out to a straight line:

    steps per second = 1.58 + 0.0945 * speed      speed in ft/s
    step length = speed / steps per second

| Speed | Steps a second | Step length |
|---|---|---|
| 10 ft/s (jog) | 2.5 | 4.0 ft |
| 15 ft/s | 3.0 | 5.0 ft |
| 22 ft/s (sprint) | 3.7 | 6.0 ft |
| 30 ft/s (really fast) | 4.4 | 6.8 ft |

A step is one foot landing to the other foot landing. Both feet is one full loop of the animation, so each step is half a loop.

## Code

```gdscript
func steps_per_second(speed_fps: float) -> float:
	return 1.58 + 0.0945 * speed_fps

# every frame, while moving. phase goes 0 to TAU for one left + right
phase = fmod(phase + PI * steps_per_second(speed_fps) * delta, TAU)
```

- The study only covers running. Walking speed came out fine for me too, but that's past what they measured.
- Fade the legs out when you stop, or they keep stepping in place.
- Going sideways or backwards, shorten the step. I started at 0.6 of normal. Then get steps per second from speed / step length so the feet don't slide.
