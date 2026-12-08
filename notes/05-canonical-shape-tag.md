# Shape control: one canonical tag plus separate-axis tags

## Problem
Stacking invented synonyms with weights to force a shape (e.g. several
"extremely droopy / downturned"-style variants for eyes) backfires: the model
reads the stack as *emphasis* of the feature rather than its geometry, and
the feature becomes larger/more open instead of changing shape.

## Method that works
1. Use a single canonical community tag for the geometry
   (e.g. `tareme` for droopy eyes — a high-usage Danbooru tag).
2. Control openness with a *separate-axis* tag (e.g. `half-closed eyes`),
   not with more shape synonyms.
3. Remove wide/large emphasis tags for the same feature when shape is the
   goal — they fight the geometry.

## Geometry note (droopy eyes)
True droop is axis geometry, not sleepiness: the whole eye axis tilts,
inner corner high and outer corner clearly low, with the upper eyelid line
descending from inner to outer corner. Winged eyeliner pulls the outer
corner up and works against the droop; removing it made the slope readable.

Source: empirical generation logs from a multi-character ComfyUI production
pipeline (Illustrious-family checkpoints), 2026.
