# Making Palettes

A trim's colour comes from a **palette**: a tiny **8×1 pixel** image - 8 colours in a row, brightest on the left to darkest on the right. Minecraft maps the trim's greyscale pattern through this palette, so those 8 colours *are* your trim.

An **animated** trim is just several of these palettes, one per frame.

## How the mapping works

Vanilla ships a reference palette at `minecraft:trims/color_palettes/trim_palette` - 8 shades of grey from light to dark. Your palette must line up with it: **pixel 1 is your lightest colour, pixel 8 is your darkest**, matching the grey ramp position-for-position.

```
trim_palette (reference, grey):   ▓▓ ▒▒ ░░ ...   (light → dark)
your palette  (raw_copper):       ██ ██ ██ ...   (light copper → dark copper)
```

You reference `trim_palette` as the `palette_key` in your atlas; you never edit it.

## Requirements

- **Size:** exactly **8×1** pixels.
- **Format:** PNG. RGB or RGBA both work.
- **Order:** lightest → darkest, left → right.
- **One file per frame**, e.g. `raw_copper.png`, `raw_copper_1.png`, `raw_copper_2.png`, `raw_copper_3.png`.

Put them in `assets/<namespace>/textures/trims/color_palettes/`.

## Building a ramp

Pick a base colour, then make 8 shades from a bright tint to a dark shade. A quick approach:

1. Choose your mid colour (e.g. copper `#B86A3C`).
2. Lighten it a few steps for pixels 1–3 (add white / raise brightness).
3. Darken it for pixels 5–8 (toward near-black).

Example raw-copper ramp (light → dark):

```
#FFE0C0  #F0B084  #D98A50  #B86A3C  #8F4E2A  #6A381C  #472412  #2A150A
```

## Animating: making the frames

Each frame is the **same ramp, shifted a little**, so cycling through them reads as motion. Common styles:

- **Glow / pulse** - brighten the light end on some frames, dim it on others (a "breathing" glow).
- **Hue shift** - nudge the colours toward a neighbouring hue and back (e.g. copper ↔ warmer orange, or blue ↔ green like prismarine).
- **Scroll** - shift the whole ramp one shade each frame.

You need at least 2 frames (base + 1) to see motion; 4–8 gives a smooth loop. More frames = smoother, but more files.

> **Tip:** Frame 0 (`raw_copper.png`) should be a "neutral" version of the look - it's what shows if the mod isn't installed, and the animation returns to it each loop.

## Naming recap

The palette file name, the atlas permutation key, and the `trim_animations` frame entry must all match:

| | Raw Copper example |
|---|---|
| palette file | `textures/trims/color_palettes/raw_copper_1.png` |
| atlas key | `"raw_copper_1": "example:trims/color_palettes/raw_copper_1"` |
| animation frame | `"raw_copper_1"` |

And frame 0's name must equal the material's `asset_name` (`raw_copper`).
