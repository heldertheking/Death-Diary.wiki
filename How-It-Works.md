# How It Works

Death Diary only **observes**. It never changes drops, gameplay or the death mechanics, and it is not required on the server.

## Overview

```
 client tick ──► InventoryRecorder / PlayerRecorder   (rolling "last known alive" snapshot)
                              │
 DeathScreen opens ──► DeathRecorder.record()  ──► DiaryStore.add()  ──► deathdiary.json
                                                                              │
 Statistics screen button / F7 / F8 ──► DiaryListScreen ──► DiaryDetailsScreen
                                           │ cause string
                                           ▼
                                  TombstoneSprites (mappings.json) ──► tombstone sprite
```

## Components

| Class | Package | Responsibility |
|---|---|---|
| `ClientEventHandler` | `event` | Wires everything to NeoForge client events: login/logout, ticks, death screen, stats button, key bindings, reload listener |
| `DiarySession` | `diary` | Opens/closes the store on login/logout and decides which file to use |
| `DiaryStore` / `JsonDiaryStore` | `diary` | Loads, adds, clears entries; reads/writes JSON |
| `DiaryEntry` | `diary` | The record describing one death |
| `InventoryRecorder` | `recorder` | Keeps a copy of the inventory from the last tick the player was alive |
| `PlayerRecorder` | `recorder` | Keeps skin, rotation, pose, handedness and equipment from the last alive tick |
| `StackEncoder` | `recorder` | Encodes an `ItemStack` to item id, count and components JSON |
| `DeathRecorder` | `recorder` | Builds a `DiaryEntry` when the death screen opens |
| `TombstoneSprites` | `screen.sprite` | Reload listener that loads `mappings.json` and resolves a cause to a sprite |
| `DiaryListScreen` | `screen` | Scrollable grid of tombstone cards (`TombstoneCard`) |
| `DiaryDetailsScreen` | `screen` | Message, coordinates, 3D player preview and inventory |
| `DummyPlayerFactory` / `DiaryDummyPlayer` | `player` | Rebuilds a fake player from a snapshot for the 3D preview |

## Life of a death entry

1. **Tracking.** Every client tick, while the player is alive, `InventoryRecorder` and `PlayerRecorder` copy the current state. They copy because live item stacks are mutable, and the inventory is already empty by the time the death screen shows.
2. **Detection.** `ClientEventHandler.onScreen` listens for `ScreenEvent.Opening`. When the new screen is a `DeathScreen`, `DeathRecorder.record` runs.
3. **Cause.** The death message (`screen.causeOfDeath`) is a `Component`. If it is a *translatable* component, its translation key (for example `death.attack.lava`) is stored as `cause`. Otherwise `cause` is an empty string. The message is also stored, with styling and click/hover events stripped but translations kept, so it can be re-rendered in any language.
4. **Persist.** The entry (timestamp, location, message, cause, inventory, player snapshot) is appended to the store, which rewrites the JSON file atomically.
5. **Reset.** Both recorders are reset so the same death is not recorded twice.
6. **Display.** `DiaryListScreen` loads entries newest first. For each, `TombstoneSprites.INSTANCE.get(entry.cause())` picks the sprite. See [Death Message Mapping](Death-Message-Mapping).

## Opening the diary

- Click the **Death Diary** icon button on the Statistics screen (added through `ScreenEvent.Init.Post`).
- `F7`: open the list. `F8`: open the details of the last death (an overlay message appears if there is none). Both are rebindable under *Controls > Death Diary*.

## Notes

- The mod entry point (`DeathDiary`) is intentionally empty; all behaviour is attached via `@EventBusSubscriber(value = Dist.CLIENT)`.
- Tombstone icons are decided **at display time** from the stored `cause`. Changing the mapping therefore changes how old entries look too.
