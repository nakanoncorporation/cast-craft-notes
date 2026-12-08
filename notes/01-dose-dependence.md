# Weighted-token dose effect in tag-based image generation (Illustrious / SDXL)

## Finding
When many weighted tokens and synonyms describing the *same* feature are stacked
in one prompt, the effect is not limited to that feature. The total "dose" of
weighted tokens pulls the whole image style — measurably toward lower saturation
and higher brightness in our tests.

## Evidence
- Slimming one character's hair block (removing stacked weighted synonyms)
  changed the rendering style of the entire image, not just the hair.
- The shift scaled with the total amount of weighted tokens removed/added,
  i.e. it behaves like a dose-response, not a per-tag effect.

## Practical rules
1. Budget the *total* weighted-token dose of the whole prompt, not per feature.
2. Prefer one canonical tag per feature over several weighted synonyms.
3. When an image's overall style drifts (pale, washed out), suspect dose first
   before blaming the checkpoint or sampler.

Source: empirical generation logs from a multi-character ComfyUI production
pipeline (Illustrious-family checkpoints), 2026.
