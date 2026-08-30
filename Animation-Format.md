# Animation Format

The animation for a material lives in one file that **Ent's Armor Trim Expanded** reads on every resource reload:

```
assets/<namespace>/trim_animations/<material>.json
```

The file name must match the material's path - material `example:raw_copper` → `assets/example/trim_animations/raw_copper.json`.

## Fields

```json
{
  "frametime": 4,
  "interpolate": true,
  "frames": [
    "raw_copper",
    "raw_copper_1",
    "raw_copper_2",
    "raw_copper_3"
  ]
}
```

| Field | Type | Default | Meaning |
|-------|------|---------|---------|
| `frames` | list of strings | *(required)* | The palette names to play, in order. |
| `frametime` | integer | `1` | Game **ticks** each frame is shown (20 ticks = 1 second). Matches vanilla `.mcmeta`. |
| `interpolate` | boolean | `false` | If `true`, smoothly cross-fades between consecutive frames instead of hard-swapping. |

### `frames`

Each entry is a **palette permutation name** - it must exist both as a `color_palettes/<name>.png` and as a permutation key in your `armor_trims.json` atlas.

- **Frame 0 must be the material's `asset_name`.** The renderer starts from that sprite, so the first entry has to be the material's own name (e.g. `raw_copper`).
- Names are otherwise free - `raw_copper_1`, `copper_glow`, `stage_a`… as long as the palette, the atlas key, and this list all use the same name.

### `frametime` (ticks)

| Value | Speed |
|-------|-------|
| `1` | fastest (one tick, 0.05 s) |
| `2` | 0.1 s per frame |
| `5` | 0.25 s per frame |
| `20` | 1 second per frame |

Loop length = `frames.length × frametime` ticks (before `interpolate` smoothing).

### `interpolate`

- `false` - hard cut between frames. Crisp, "steppy". Best for sprite-style animation.
- `true` - cross-fades: partway through a frame you see a blend of it and the next one. Best for slow colour drifts (glows, hue shifts). Costs a second draw of the trim while blending.

## Tricks

Because `frames` is an explicit list, you can do more than a plain loop:

**Ping-pong / bounce** - repeat frames in reverse so it eases back instead of snapping to the start:
```json
"frames": ["copper", "copper_1", "copper_2", "copper_3", "copper_2", "copper_1"]
```

**Hold a frame** - list the same frame several times to pause on it:
```json
"frames": ["copper", "copper", "copper", "copper_1", "copper_2"]
```

**Ease the middle** - repeat middle frames more than the ends for a slow-fast-slow feel:
```json
"frames": ["copper", "copper_1", "copper_2", "copper_2", "copper_3", "copper_3", "copper_3", "copper_2", "copper_2", "copper_1"]
```

## Notes

- The animation is **client-side** (resource pack). It only plays while the mod is installed; otherwise the material shows as a static trim (frame 0).
- Timing is smooth wall-clock - it doesn't stutter with server lag, and interpolation blends across ticks.
- Editing this file and pressing **F3+T** re-reads it live; no restart needed.
