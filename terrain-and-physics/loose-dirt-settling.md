# Loose dirt that slumps into a heap

Keep a height per grid column. Loose dirt slides to a lower neighbor when the slope between them is steeper than the angle of repose (dry dirt is about 35 deg). Repeat a few times a second until nothing moves.

    max_step = tan(repose) * column_width
    for each of the 8 neighbors:
        excess = (my_height - their_height) - max_step * distance_in_columns
        if excess > 0: move share * excess / 2 to them

- Only move dirt, never create or delete it, so the total always adds up.
- Keep loose depth separate from firm ground. Firm ground never slides, so dug holes keep their walls.
- Only update columns that changed recently. Once everything is at rest it costs nothing.

Name of the technique: thermal erosion (Musgrave, Kolb and Mace, 1989). Used for SURV's dropped and thrown dirt. Starting values: repose 35 deg, step every 0.05 s, share 0.5.
