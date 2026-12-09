# Death Message Mapping

Every tombstone icon in the diary is chosen from the entry's `cause` (the translation key of the death message) using a JSON mapping file.

**File:** `assets/deathdiary/tombstone/mappings.json`
**Loaded by:** `TombstoneSprites` (a client resource reload listener)

## Format

A flat object of `translation key -> sprite id`:

```json
{
  "death.attack.lava": "deathdiary:tombstone/lava",
  "death.attack.fall": "deathdiary:tombstone/fall",
  "default": "deathdiary:tombstone/normal"
}
```

- **Key:** a death message translation key, as found in `en_us.json` of Minecraft or any mod (look for keys starting with `death.`).
- **Value:** a sprite id `namespace:tombstone/<name>`. It points to `assets/<namespace>/textures/gui/sprites/tombstone/<name>.png`. See [Adding Tombstones](Adding-Tombstones).

## How a cause is resolved

`TombstoneSprites.get(cause)` tries the full key first, then removes the last `.segment` and tries again, until something matches:

```
death.attack.lava.player
death.attack.lava          <- match -> deathdiary:tombstone/lava
```

If nothing matches (or the cause is empty/null), the fallback sprite `deathdiary:tombstone/default` is used.

Consequences:

- You usually only need the **base key**. `death.attack.lava.player` (killed by X while escaping lava) already works because of `death.attack.lava`.
- `death.fell.accident.ladder`, `death.fell.accident.vines` and so on are all covered by the `death.fell` entry.
- A more specific key always wins over a shorter one, so you can give a variant its own icon:

  ```json
  "death.attack.lava": "deathdiary:tombstone/lava",
  "death.attack.lava.player": "deathdiary:tombstone/player"
  ```

- The `"default"` key in `mappings.json` is **not** read by the lookup (the fallback is hard coded to `deathdiary:tombstone/default`). Keep the entry for readability, but do not rely on it to change the fallback.

## Extending the mapping

### 1. Find the translation key

- Die in game, then open the diary file and read the `cause` field of the entry, or
- search the language file (`en_us.json`) of Minecraft or the mod for `death.`.

### 2. Add the entry

Add a line to `mappings.json`:

```json
"death.attack.sonic_boom": "deathdiary:tombstone/sonic_boom",
"death.attack.my_mod_curse": "deathdiary:tombstone/magic"
```

Reusing an existing sprite (`magic` above) needs no new art. Several keys may share a sprite.

### 3. Reload

Press **F3 + T** to reload resources. The mapping is only read on resource reload. Existing diary entries update too, since the icon is computed on display.

### Mods that add their own death messages

Use the key from the mod's language file. If a mod uses the vanilla key structure `death.attack.<id>`, the entry is the same. Keys that are not translatable (plain text messages) have an empty cause and always show the default tombstone, so they cannot be mapped.

## Merging behaviour

`TombstoneSprites` reads **every** `deathdiary:tombstone/mappings.json` in the loaded resource stack (the mod itself and all enabled resource packs), applying them in order. Later packs overwrite keys from earlier ones and add new ones. This means you can add or override mappings without editing the mod. See [Resource Packs and Modpacks](Resource-Packs-and-Modpacks).

## Troubleshooting

| Symptom | Cause |
|---|---|
| Entry shows the default tombstone | The key is not in the mapping (check the exact `cause` in the diary file), or the sprite id is invalid |
| Purple/black missing texture | Mapping is valid but `<name>.png` does not exist at the expected path |
| Change has no effect | Resources not reloaded (F3 + T) or JSON is malformed |
| `Failed to load Tombstone Sprites` in the log | Invalid JSON in a `mappings.json`. That file is skipped |
