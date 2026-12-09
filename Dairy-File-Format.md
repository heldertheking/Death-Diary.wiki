# Diary File Format

## Location

`DiarySession` picks one JSON file per world/server:

| Situation | File |
|---|---|
| Singleplayer | `<world folder>/deathdiary.json` |
| Multiplayer | `<game dir>/deathdiary/<sanitised-address>-<hash>.json` |

The multiplayer name is the lower-cased server address with characters outside `a-z 0-9 . -` replaced by `_`, plus a hex hash of the address.

## Structure

The file is a JSON array of entries (written with Gson, pretty printed):

```json
[
  {
    "timestamp": "2026-12-09T18:22:04.123Z",
    "location": { "x": 120, "y": 64, "z": -33, "dimension": "minecraft:overworld" },
    "message": { "translate": "death.attack.lava", "with": [ { "text": "Steve" } ] },
    "cause": "death.attack.lava",
    "inventory": {
      "slots": [
        { "itemId": "minecraft:diamond_sword", "count": 1, "slotNumber": 0, "components": { } }
      ]
    },
    "player": {
      "uuid": "…", "name": "Steve",
      "skinValue": "…", "skinSignature": "…",
      "bodyYaw": 0.0, "headYaw": 0.0, "pitch": 0.0,
      "pose": "STANDING", "leftHanded": false, "modelParts": 127,
      "equipment": { "head": { "itemId": "minecraft:iron_helmet", "count": 1, "components": null } }
    }
  }
]
```

| Field | Notes |
|---|---|
| `timestamp` | ISO-8601 instant |
| `message` | Serialised chat `Component`, styling removed |
| `cause` | Translation key of the death message, or `""` if not translatable. **This is what the tombstone mapping uses** |
| `inventory.slots` | Only non-empty slots; `slotNumber` is the container index |
| `components` | Item data components as JSON; `null` if none |
| `player` | `null` for entries written by older versions |
| `equipment` keys | `head`, `chest`, `legs`, `feet`, `mainhand`, `offhand` |

## Safety

- Writes go to a `.tmp` file and are moved over the original atomically.
- If the file cannot be parsed, it is copied to `<name>.<millis>.broken`. If that backup fails, the diary is **not saved** for the session rather than overwriting your data.
