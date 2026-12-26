# The freeze the first time something shows up

My first shovel of dirt froze the game for most of a second. Every dig after that was fine.

The graphics card needs a shader for everything it draws, which is a tiny program that says how a surface looks. It can get built the first time that thing is on screen, right in the middle of play. At 144 fps a picture only gets 6.9 ms, so there's no room for it.

    ms per picture = 1000 / fps

The fix is to show everything once while the game loads, too small to see. Just loading the file isn't enough, it has to actually get drawn.

## Code

```gdscript
const TINY := 0.001
const SHOW_FOR_S := 1.0

# call while loading, with every mesh that shows up later
func warm_up(looks: Array[Mesh], camera: Camera3D) -> void:
	for look: Mesh in looks:
		var tiny := MeshInstance3D.new()
		tiny.mesh = look
		tiny.scale = Vector3.ONE * TINY
		tiny.position = Vector3(0, 0, -3)  # about 10 ft in front, so it counts as in view
		camera.add_child(tiny)
		get_tree().create_timer(SHOW_FOR_S).timeout.connect(tiny.queue_free)
```

- Use the same mesh and material the game uses. A different material is a different shader.
- Text does it too. Godot makes each letter the first time it's drawn at that size, so draw 0 to 9 early for an ammo count.
- To find these, do the thing twice. Slow the first time and fine the second means it's this.
- Restart the game before you test again. Your computer may also save the shaders, so a new PC can still freeze when yours doesn't.
