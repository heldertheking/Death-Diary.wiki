# Adding Tombstones

Tombstones are GUI sprites rendered at **48 x 72 pixels** on each diary card.

## Location and naming

```
assets/deathdiary/textures/gui/sprites/tombstone/<name>.png
assets/deathdiary/textures/gui/sprites/tombstone/<name>.png.mcmeta   (only if animated)
```

The mapping value `deathdiary:tombstone/<name>` refers to that file. Use lowercase letters, digits, `_`, `-` and `.` only (Minecraft identifier rules).

## Static tombstone

1. Create a **48 x 72** PNG with transparency, for example `cat.png`.
2. Save it as `.../tombstone/cat.png`.
3. Map a death key to it in `mappings.json`:

   ```json
   "death.attack.cat_scratch": "deathdiary:tombstone/cat"
   ```
4. Reload resources (F3 + T).

## Animated tombstone

Animated sprites use the vanilla animation format: stack the frames **vertically** in one PNG (so the image is `48 x (72 * frames)`), and add a `.png.mcmeta` next to it:

```json
{
  "animation": {
    "frametime": 6,
    "width": 48,
    "height": 72
  }
}
```

| Field | Meaning |
|---|---|
| `frametime` | Ticks each frame is shown (20 ticks = 1 second). The bundled tombstones use 4 to 6 |
| `width` / `height` | Size of one frame. **Always 48 and 72** |

Example: `lava.png` is 48 x 576, which is 8 frames of 48 x 72, with `frametime: 6`.

## Existing tombstones

`anvil`, `bed`, `bee`, `burning`, `default`, `desert`, `dragon_breath`, `explosion`, `fall`, `falling_block`, `flying`, `hot`, `ice`, `impaled`, `lava`, `lightning`, `mace`, `magic`, `normal`, `player`, `sonic_boom`, `stalactite`, `thorns`, `void`, `water`, `withering`.

`default` is the hard-coded fallback; `normal` is what the `"default"` mapping key points to.

## Checklist

- [ ] PNG is 48 px wide and a multiple of 72 px tall
- [ ] `.mcmeta` present if it has more than one frame, with width 48 / height 72
- [ ] A mapping entry points to it
- [ ] JSON is valid (no trailing comma)
- [ ] Reloaded resources
