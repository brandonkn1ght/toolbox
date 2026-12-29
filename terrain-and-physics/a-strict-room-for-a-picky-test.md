# A strict physics room for one picky test

I wanted a thrown ping pong ball to stop right on the surface it hits. With Godot's normal settings for Jolt (the physics engine) it sinks into a wall a little, or turns around before it gets there.

Tighter settings fix that. But they're for the whole game, and they broke other stuff. A fallen tree that used to lie still in about a second kept twitching for 30.

So the test gets its own space, which is a second physics world. A space copies the settings when it's made and keeps them. So I turn the strict ones on, make the space, and turn them back.

## Numbers (1.57 in ball at a wall, 2 to 50 ft/s, Godot 4.7)

| | Sinks in, at most | Turns around early, at most |
|---|---|---|
| Normal | 0.196 in | 0.77 in |
| Strict room | 0.008 in | 0.03 in |

## Code

```gdscript
const GROUP := "physics/jolt_physics_3d/simulation/"
const INCH := 0.0254  # Godot wants meters
const FOOT := 0.3048

var strict := {
	"speculative_contact_distance": 0.04 * INCH,  # reacts this close. normal 0.79 in
	"penetration_slop": 0.008 * INCH,  # may sink this far. normal 0.79 in
	"bounce_velocity_threshold": 0.33 * FOOT,  # slower than this, no bounce. normal 3.3 ft/s
	# share of its own width a thing moves in one check before its whole path
	# gets checked, and how deep it may end up. normal 0.75 and 0.25
	"continuous_cd_movement_threshold": 0.01,
	"continuous_cd_max_penetration": 0.01,
}

func make_room() -> RID:
	var normal := {}
	for key: String in strict:
		normal[key] = ProjectSettings.get_setting(GROUP + key)
	await _use(strict)
	var room := PhysicsServer3D.space_create()
	PhysicsServer3D.space_set_active(room, true)
	await _use(normal)
	return room

func _use(values: Dictionary) -> void:
	for key: String in values:
		ProjectSettings.set_setting(GROUP + key, values[key])
	# Jolt hears about a changed setting on the next frame
	await get_tree().process_frame
	await get_tree().process_frame

# after add_child, for the ball and for whatever it hits
PhysicsServer3D.body_set_space(body.get_rid(), room)
```

- Move both sides in. A ball in the room falls straight through a floor that's still in the game's space.
- Changing the settings later does nothing to a space that's already made. That's why the game stays normal.
- When you're done, `PhysicsServer3D.free_rid(room)`. Wait until everything in it is gone first. I freed it a frame too early and the engine crashed.
