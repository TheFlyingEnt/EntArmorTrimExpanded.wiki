# Creating an Animated Trim

This walkthrough builds a complete animated trim material - **Raw Copper** - from scratch, using a **data pack** and a **resource pack**. Follow it top to bottom and you'll have a working animated trim you can apply in a smithing table.

Everything here is in the [example repository](Home#example-pack); clone it to see the finished files.

> **Prerequisite:** *Ent's Armor Trim Expanded* must be installed (it's the engine that plays the animation).

## What we're making

- **Material id:** `example:raw_copper` - replace `example` everywhere with your own namespace.
- **Applied with:** a **Raw Copper** item (`minecraft:raw_copper`) in a smithing table, like any vanilla trim.
- **Look:** 4 frames that slowly cross-fade - a base plus `raw_copper_1`, `raw_copper_2`, `raw_copper_3`.

## Folder layout

You'll create two packs. They can be two separate folders, or one folder containing both `data/` and `assets/` (Minecraft accepts a combined pack).

```
raw_copper_datapack/
├── pack.mcmeta
└── data/
    ├── example/
        ├── trim_material/raw_copper.json
        ├── entate/trim_providers/raw_copper.json            # Only for 1.21.5+ (i.e 26.2)
    └── minecraft/tags/item/trim_materials.json

raw_copper_resourcepack/
├── pack.mcmeta
└── assets/
    ├── example/
    │   ├── lang/en_us.json
    │   ├── trim_animations/raw_copper.json
    │   └── textures/trims/color_palettes/
    │       ├── raw_copper.png
    │       ├── raw_copper_1.png
    │       ├── raw_copper_2.png
    │       └── raw_copper_3.png
    └── minecraft/atlases/armor_trims.json
```

---

## Part 1 - The data pack

The data pack registers the material and makes it usable in a smithing table.

### 1.1 `pack.mcmeta`

```json
{
  "pack": {
    "description": "Raw Copper Trim (data)",
    "pack_format": <DATA_PACK_FORMAT>
  }
}
```

> Set `pack_format` to the **data pack** number for Minecraft 26.2. Copy it from the example pack's `pack.mcmeta`, or from any other 26.2 data pack.

### 1.2 The trim material - `data/example/trim_material/raw_copper.json`


**_1.21.1: (Before 1.21.5)_**
```json
{
  "asset_name": "raw_copper",
  "description": {
    "translate": "trim_material.example.raw_copper",
    "color": "#B86A3C"
  },
  "ingredient": "minecraft:raw_copper",
  "item_model_index": 0.35
}
```
<br>

**_1.21.5+ (i.e 26.2):_**
```json
{
  "asset_name": "raw_copper",
  "description": {
    "translate": "trim_material.example.raw_copper",
    "color": "#B86A3C"
  }
}
```

- **`asset_name`** is the name the game uses to find your trim sprites - keep it the same as the file name (`raw_copper`). This is the single most important value to get right; it links the data pack to the resource pack.
- **`description`** is the tooltip name. `translate` points at a lang key (added in Part 2.5). Prefer this over hard-coded text so it can be localised. `color` is the tooltip colour.

> Don't want a lang file? Use plain text instead: `"description": { "text": "Raw Copper Material", "color": "#B86A3C" }`.

### 1.3 The ingredient - `data/minecraft/tags/item/trim_materials.json`

This tag tells the smithing table which items are trim materials. Adding `minecraft:raw_copper` makes a Raw Copper item work as the "addition" in a trim recipe.

```json
{
  "replace": false,
  "values": [
    "minecraft:raw_copper"
  ]
}
```

> `"replace": false` is essential - it **adds** to the vanilla tag instead of wiping it. Never set it to `true` here.

That's the whole data pack. The material now exists and can be applied - but it will look like a blank/placeholder trim until the resource pack gives it colours.

### 1.4 The provider — `data/example/entate/trim_providers/raw_copper.json`
### **ONLY for 1.21.5+ (i.e 26.2)**

The tag above only makes the item *accepted* in the slot. It does **not** tell the smithing table *which trim material to apply* - vanilla reads that from the item's built-in `minecraft:provides_trim_material` component, which only vanilla materials (iron, copper ingot, diamond…) have and a data pack cannot add on its own.

This file is how *Ent's Armor Trim Expanded* bridges that gap: it maps your ingredient item to your material.

```json
{
  "item": "minecraft:raw_copper",
  "material": "example:raw_copper"
}
```

- **`item`** — the ingredient placed in the smithing table (must also be in the tag from 1.3).
- **`material`** — your trim material id (`<namespace>:<name>`, matching the `trim_material` file from 1.2).

> **Without this file the material works via `/give` but *not* in a smithing table** — the recipe produces no result. This is the most common reason a new trim "won't apply". The file name can be anything; only the `item`/`material` values inside matter.

That's the whole data pack. The material now exists, is accepted in the smithing table, and knows what to apply — but it will look like a blank/placeholder trim until the resource pack gives it colours.

---

## Part 2 - The resource pack

The resource pack provides the colours (palettes), tells the game to build the trim sprites (atlas), and defines the animation.

### 2.1 `pack.mcmeta`

```json
{
  "pack": {
    "description": "Raw Copper Trim (resources)",
    "pack_format": <RESOURCE_PACK_FORMAT>
  }
}
```

> The **resource pack** format number is different from the data pack one. Again, copy it from the example pack.

### 2.2 The palettes (colours)

Each frame is one tiny **8×1 pixel** PNG - a horizontal strip of 8 colours, brightest on the left to darkest on the right. This is the palette that gets mapped onto the trim.

Create these under `assets/example/textures/trims/color_palettes/`:

| File | Role |
|------|------|
| `raw_copper.png` | **frame 0** - the base look (also the static fallback) |
| `raw_copper_1.png` | frame 1 |
| `raw_copper_2.png` | frame 2 |
| `raw_copper_3.png` | frame 3 |

Each is a different shade/stage of copper, so cycling through them animates. See **[Making Palettes](Making-Palettes)** for exactly how to build these (and how the 8 shades map to the trim).

> **Naming is up to you** - `raw_copper_1`, `raw_copper_a`, `raw_copper_glow`… anything. The only rule: **frame 0 must be named exactly `asset_name`** (`raw_copper`), because that's the sprite the game builds by default. The names you pick here must match the atlas (2.3) and the animation (2.4).

### 2.3 The atlas - `assets/minecraft/atlases/armor_trims.json`

This is what actually turns your palettes into trim sprites on armor. It lists your palettes as **permutations** and applies them to every vanilla trim pattern. Because atlas files stack across packs, this **adds** to vanilla without replacing it.

```json
{
  "sources": [
    {
      "type": "minecraft:paletted_permutations",
      "palette_key": "minecraft:trims/color_palettes/trim_palette",
      "permutations": {
        "raw_copper":   "example:trims/color_palettes/raw_copper",
        "raw_copper_1": "example:trims/color_palettes/raw_copper_1",
        "raw_copper_2": "example:trims/color_palettes/raw_copper_2",
        "raw_copper_3": "example:trims/color_palettes/raw_copper_3"
      },
      "textures": [
        "minecraft:trims/entity/humanoid/coast",
        "minecraft:trims/entity/humanoid_leggings/coast"
      ]
    }
  ]
}
```

- The **keys** in `permutations` are your frame names; the **values** point at your palette files (note: no `.png`, and the path is relative to `textures/`).
- The `textures` list must include **every vanilla trim pattern**, for both the `humanoid` (armor) and `humanoid_leggings` slots - the two lines above only cover `coast`. Use the full list:

<details>
<summary>📋 Full <code>textures</code> list (all 18 patterns × 2 slots) - click to expand</summary>

```json
"textures": [
  "minecraft:trims/entity/humanoid/sentry",     "minecraft:trims/entity/humanoid_leggings/sentry",
  "minecraft:trims/entity/humanoid/dune",       "minecraft:trims/entity/humanoid_leggings/dune",
  "minecraft:trims/entity/humanoid/coast",      "minecraft:trims/entity/humanoid_leggings/coast",
  "minecraft:trims/entity/humanoid/wild",       "minecraft:trims/entity/humanoid_leggings/wild",
  "minecraft:trims/entity/humanoid/ward",       "minecraft:trims/entity/humanoid_leggings/ward",
  "minecraft:trims/entity/humanoid/eye",        "minecraft:trims/entity/humanoid_leggings/eye",
  "minecraft:trims/entity/humanoid/vex",        "minecraft:trims/entity/humanoid_leggings/vex",
  "minecraft:trims/entity/humanoid/tide",       "minecraft:trims/entity/humanoid_leggings/tide",
  "minecraft:trims/entity/humanoid/snout",      "minecraft:trims/entity/humanoid_leggings/snout",
  "minecraft:trims/entity/humanoid/rib",        "minecraft:trims/entity/humanoid_leggings/rib",
  "minecraft:trims/entity/humanoid/spire",      "minecraft:trims/entity/humanoid_leggings/spire",
  "minecraft:trims/entity/humanoid/wayfinder",  "minecraft:trims/entity/humanoid_leggings/wayfinder",
  "minecraft:trims/entity/humanoid/shaper",     "minecraft:trims/entity/humanoid_leggings/shaper",
  "minecraft:trims/entity/humanoid/silence",    "minecraft:trims/entity/humanoid_leggings/silence",
  "minecraft:trims/entity/humanoid/raiser",     "minecraft:trims/entity/humanoid_leggings/raiser",
  "minecraft:trims/entity/humanoid/host",       "minecraft:trims/entity/humanoid_leggings/host",
  "minecraft:trims/entity/humanoid/flow",       "minecraft:trims/entity/humanoid_leggings/flow",
  "minecraft:trims/entity/humanoid/bolt",       "minecraft:trims/entity/humanoid_leggings/bolt"
]
```
</details>

### 2.4 The animation - `assets/example/trim_animations/raw_copper.json`

This is the file **this mod** reads. It says which frames play, how fast, and whether to smooth between them.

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

- **`frames`** - the palette names in play order. **Frame 0 (`raw_copper`) must be the material's `asset_name`.**
- **`frametime`** - game **ticks** per frame (20 ticks = 1 second). `4` = 5 frames/second.
- **`interpolate`** - `true` smoothly cross-fades between frames; `false` swaps instantly.

The file name (`raw_copper.json`) must match your material's path - `example:raw_copper` → `assets/example/trim_animations/raw_copper.json`.

Full details and tricks (ping-pong loops, holding frames) are on the **[Animation Format](Animation-Format)** page.

### 2.5 The name - `assets/example/lang/en_us.json`

```json
{
  "trim_material.example.raw_copper": "Raw Copper Material"
}
```

This matches the `translate` key from the material JSON (1.2).

---

## Try it

1. Put the data pack in your world's `datapacks/` folder (or `/datapack enable`), and the resource pack in `resourcepacks/` (enable it in Options → Resource Packs).
2. Reload: `/reload` for the data pack, and **F3+T** for the resource pack.
3. Give yourself a trimmed piece to test quickly:

   ```
   /give @s minecraft:iron_chestplate[minecraft:trim={pattern:"minecraft:coast",material:"example:raw_copper"}]
   ```

   Or do it survival-style: **smithing template + armor + a Raw Copper item** in a smithing table.

The trim should animate through your copper frames. 🎉

---

## Recap checklist

- [ ] `data/<ns>/trim_material/raw_copper.json` with `asset_name: "raw_copper"`
- [ ] `data/minecraft/tags/item/trim_materials.json` adding your ingredient (`"replace": false`)
- [ ] Palette PNGs `raw_copper.png`, `raw_copper_1..3.png` (8×1 each)
- [ ] `assets/minecraft/atlases/armor_trims.json` with matching permutation keys + the full texture list
- [ ] `assets/<ns>/trim_animations/raw_copper.json` with matching frame names
- [ ] `assets/<ns>/lang/en_us.json` for the tooltip name
- [ ] Both `pack.mcmeta` files with the right formats

Stuck? See **[Troubleshooting](Troubleshooting)**.
