# Troubleshooting

Most problems come down to a **name mismatch** - the palette file, the atlas permutation key, and the `trim_animations` frame entry must all use the exact same names, and frame 0 must equal the material's `asset_name`.

---

### The trim doesn't animate (shows a static colour)

The material works but never moves.

- **The mod isn't installed / not on this client.** The animation is played by *Ent's Armor Trim Expanded*. Without it, the material renders as a normal static trim. Everyone who should see the animation needs the mod.
- **Wrong `trim_animations` path.** It must be `assets/<namespace>/trim_animations/<material>.json`, matching the material id. `example:raw_copper` → `assets/example/trim_animations/raw_copper.json`.
- **Frame names don't match the atlas.** Every name in `frames` must exist as a permutation key in `armor_trims.json` (and as a palette file). A typo means that frame silently falls back to frame 0.
- **You didn't reload.** Press **F3+T** after editing resources.

---

### Console error: `Failed to load palette image ...` / `IllegalArgumentException`

```
[PalettedPermutations]: Failed to load palette image example:trims/color_palettes/raw_copper_1
```

The atlas asked for a palette that **doesn't exist**. Almost always a **name mismatch**:

- The atlas key is `raw_copper_1` but the file is named `raw_copper1.png` (or `raw_copper_f1.png`, etc.). Make the file name match the key exactly.
- The palette is in the wrong folder - it must be `assets/<ns>/textures/trims/color_palettes/`.
- The namespace in the atlas value (`example:...`) doesn't match the folder (`assets/example/...`).

Fix the name so the atlas key, the value's path, and the PNG file name all agree.

---

### The trim is magenta / black / broken squares

- **Palette isn't 8×1.** It must be exactly 8 pixels wide, 1 tall. See [Making Palettes](Making-Palettes).
- **Missing frame.** One of the `frames` names has no palette/atlas entry. Add it, or remove it from the list.

---

### Can't apply it in the smithing table (but `/give` works)

This is the most common issue with a new material, and it almost always means the **provider file is missing**.

- **No `trim_providers` file.** The `#trim_materials` tag only lets the item sit in the material slot — it doesn't say *which* material to apply. You must also add `data/<ns>/entate/trim_providers/<name>.json`:
  ```json
  { "item": "minecraft:raw_copper", "material": "example:raw_copper" }
  ```
  Without it the recipe produces no result even though `/give` still works. See [Creating an Animated Trim §1.4](Creating-an-Animated-Trim).
- **`item`/`material` typo.** The `item` must be a real item id (and be in the tag), and `material` must exactly match your `trim_material` id. Check the log for `references unknown item`/`references unknown trim material`.
- **Ingredient not tagged.** The item must also be in `data/minecraft/tags/item/trim_materials.json`.
- **You wiped the vanilla tag.** If you wrote `"replace": true`, only your item is a trim material now. Use `"replace": false`.
- **Data pack not loaded.** `/reload`, and make sure the data pack is enabled (`/datapack list`).

---
### The trim renders but as the wrong/blank colours

- **`asset_name` mismatch.** The `asset_name` in the material JSON must equal the palette base name and the atlas base key (`raw_copper`). If they differ, the game builds a sprite name your palettes don't cover.
- **Frame 0 isn't the base.** In `trim_animations`, `frames[0]` **must** be the material's `asset_name`. The renderer starts from that sprite and swaps its name for the other frames.

---

### Tooltip shows `trim_material.example.raw_copper` instead of a name

The lang entry is missing or misnamed. Add to `assets/<ns>/lang/en_us.json`:

```json
{ "trim_material.example.raw_copper": "Raw Copper Material" }
```

The key must exactly match the `translate` value in your material JSON.

---

### Interpolation looks like a faint double-image / shimmer

Interpolation draws the trim twice while blending. If you see z-fighting:

- Try `"interpolate": false` to confirm that's the cause.
- Slower `frametime` and more frames reduce how much blending is visible.
- If it persists, report it - the render order can be tuned mod-side.

---

### Nothing shows up at all

- Both packs enabled? Data pack in `datapacks/` **and** resource pack in `resourcepacks/` (enabled in Options).
- `pack.mcmeta` present in each, with a `pack_format` valid for your Minecraft version.
- Reload both: `/reload` (data) and **F3+T** (resources).
- Test directly, bypassing smithing:
  ```
  /give @s minecraft:iron_chestplate[minecraft:trim={pattern:"minecraft:coast",material:"example:raw_copper"}]
  ```

Still stuck? Compare against the [example pack](Home#example-pack) - diffing your files against a known-good one usually finds it fast.
