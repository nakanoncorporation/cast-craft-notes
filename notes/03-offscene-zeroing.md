# Suppressing off-frame items in close-up compositions

## Problem
In close-up shots, items that belong to the character's full outfit but are
outside the frame (boots, bags, sunglasses, full-body accessories) still
influence the generation. A typical failure: the model inserts a small
full-body "inset" standing pose into the close-up so the accessories have
somewhere to exist.

## Method that works
1. Do not delete the off-frame items from the outfit block. Wrap them in one
   bracket and set the weight to 0.0, e.g. `(boots, bag, sunglasses:0.0)`.
2. Add panel-suppression negatives for the scene: `multiple views, collage,
   inset, picture-in-picture` and related terms.
3. Restore normal weights for scenes where the full body is the subject.

## Note
Keeping the tags in the metadata at 0.0 (instead of deleting them) preserves
the recipe and makes per-scene toggling a one-line change.

Source: empirical generation logs from a multi-character ComfyUI production
pipeline (Illustrious-family checkpoints), 2026.
