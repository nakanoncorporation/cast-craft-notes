# Changing facial expressions against a fixed character block

## Problem
Characters kept consistent with a large fixed prompt block (makeup, eyelashes,
mouth shape, gaze) resist expression changes: appending expression tags at the
end of the prompt has almost no effect, because the fixed block's expression
tags win.

## Method that works
1. Replace the *whole face/expression segment* of the fixed block with the
   target expression's segment. Do not append on top.
2. Tags that must be temporarily disabled are not deleted. Wrap them together
   in one bracket and set the weight to 0.0, e.g. `(tag a, tag b, tag c:0.0)`.
   The original tags stay in the metadata, so the recipe remains auditable
   and reversible.
3. If the fixed block's negative prompt bans the target mouth/expression
   shapes, lift those specific bans for that scene as well.

## Why it works
Expression is a segment-level property of the prompt. Segment replacement
removes the competition; appending only adds more competition.

Source: empirical generation logs from a multi-character ComfyUI production
pipeline (Illustrious-family checkpoints), 2026.
