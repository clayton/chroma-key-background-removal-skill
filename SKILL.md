---
name: chroma-key-background-removal
description: Remove flat chroma-key backgrounds from generated artwork, especially images produced by imagegen/GPT Image with a magenta, green, blue, or other solid background. Use when the user wants reliable background removal, transparent PNG output, or asks to clean up an image generated on a solid/chroma background.
metadata:
  short-description: Remove chroma backgrounds from generated images
---

# Chroma Key Background Removal

Use the bundled `scripts/chroma-key-remove` command to turn a generated image with a flat solid background into a transparent PNG/WebP.

## Recommended Workflow

1. Generate the source image with a flat chroma background.
   - Prefer `#ff00ff` magenta for artwork that does not use hot pink/magenta internally.
   - Tell the image model: `Perfectly flat solid #ff00ff chroma-key background only. No shadows, gradients, floor, reflections, texture, or lighting variation. Do not use magenta/hot pink/#ff00ff inside the subject.`
2. Run:

```bash
chroma-key-remove --input source.png --out transparent.png
```

If the global command is not installed, run the skill-local script directly:

```bash
/Users/clayton/Projects/codex-custom-skills/chroma-key-background-removal/scripts/chroma-key-remove --input source.png --out transparent.png
```

3. Inspect the command output. It reports the sampled key color and transparent pixel count. If transparent pixels are `0`, the background was not detected.

## Tuning

- Use `--key-color '#ff00ff'` when the intended key color is known and border sampling is unreliable.
- Use `--transparent-threshold` lower for stricter removal or higher for more aggressive removal.
- Use `--opaque-threshold` lower to make more edge pixels fully opaque, or higher to preserve softer transitions.
- Use `--json` when another script needs machine-readable stats.

## Dependencies

The command requires Python 3 and Pillow. If Pillow is missing:

```bash
python3 -m pip install --user pillow
```

