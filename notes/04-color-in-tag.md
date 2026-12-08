# Specify color inside the weighted tag, not in prose

## Finding
For small items whose color matters, describing the color in a prose sentence
inside the prompt is weak. The model's prior for that item's typical color
wins. Example observed in production: an accessory described in prose as pink
was repeatedly generated black, because the model's default for that item
is black.

## Method that works
Put the color inside the weighted tag itself:

- Weak: prose mention of the color elsewhere in the prompt.
- Strong: `(pink <item>:1.45)` — color as part of the weighted token.

## Related rule
Any element whose color is left unspecified tends to default to black or to
the model's strongest prior for that category. If a color matters to the
scene, name it inside the tag.

Source: empirical generation logs from a multi-character ComfyUI production
pipeline (Illustrious-family checkpoints), 2026.
