# Resource Packs and Modpacks

Because mappings and sprites are plain resources, you can extend Death Diary without modifying the mod.

## Pack layout

```
MyTombstones/
├─ pack.mcmeta
└─ assets/
   └─ deathdiary/
      ├─ tombstone/
      │  └─ mappings.json
      └─ textures/gui/sprites/tombstone/
         ├─ cat.png
         └─ lava.png            <- replaces the built-in lava tombstone
```

## `mappings.json` in a pack

Only list what you add or change. It is merged on top of the built-in file:

```json
{
  "death.attack.cat_scratch": "deathdiary:tombstone/cat",
  "death.attack.fall": "deathdiary:tombstone/lava"
}
```

Pack order matters: when two packs define the same key, the one higher in the pack list wins.

## Using your own namespace

Sprite ids may use any namespace, so a pack or another mod can ship its art separately:

```json
{ "death.attack.my_mod_curse": "mymod:tombstone/curse" }
```

The file then lives at `assets/mymod/textures/gui/sprites/tombstone/curse.png`.

## Applying changes

Enable the pack and press **F3 + T**. No restart is needed.
