# Loose dirt that slumps into a heap

Give every spot on a grid a height. If loose dirt is sitting steeper than dirt can actually hold (dry dirt is about 35 degrees), some of it slides over to the lower neighbor. Do that a few times a second and the pile settles on its own.

    max_step = tan(repose) * column_width
    for each of the 8 neighbors:
        excess = (my_height - their_height) - max_step * distance_in_columns
        if excess > 0: move share * excess / 2 to them

- Only ever move dirt around. Never make it or delete it, so the total always adds up.
- Track loose dirt separately from solid ground. Solid ground never slides, so a hole you dig keeps its walls.
- Only check spots that changed recently. Once the pile stops moving it costs nothing.

It's called thermal erosion (Musgrave, Kolb and Mace, 1989). I use it for dropped and thrown dirt in SURV. Starting numbers: 35 degrees, a step every 0.05 s, share 0.5.
