### Custom Ritual  
Create your custom ritual using the APIs provided by the **Goety: Revelation** mod.  
**Note**: Do not override the original ritual structures by using identical names to those in the core **Goety** mod, as this may cause issues.  
File location: `data/<namespace>/goety_ritual/ritual/`  

---

### Important Notes  
The term "ritual" in this context refers specifically to **synthesis-type rituals** from Goety.  
**Do not** name your ritual (plugin name) as any of the following:  
- `animation`  
- `forge`  
- `magic`  
- `sabbath`  
- `geoturgy`  
- `necroturgy`  
- `adept_nether`  
- `expert_nether`  
- `frost`  
- `sky`  
- `storm`  
- `deep`  

These are reserved for Goety’s core synthesis rituals.  

---

### Examples  
#### Example 1: Master Forge Ritual  
JSON code for Goety: Revelation’s Master Forge ritual:  
```json
{
  "ritual": "master_forge",
  "iconItem": "minecraft:smithing_table",
  "requirements": {
    "blocks": [
      { "block": "minecraft:smithing_table" },
      { "block": "#minecraft:anvil" },
      { "block": "goety_revelation:runestone_engraved_table" },
      { "block": "minecraft:lava_cauldron" }
    ]
  }
}
```

#### Explanation:  
- `"ritual": "master_forge"`  
  Defines the ritual’s registry name.  
- `"iconItem": "minecraft:smithing_table"`  
  Sets the icon displayed in JEI/Patchouli (here, a Smithing Table).  
- `"requirements": { ... }`  
  Defines ritual requirements. Only `blocks` are required here.  
- `blocks` array lists required blocks:  
  - Smithing Table ×1  
  - Any block with the `#minecraft:anvil` tag (e.g., Anvil) ×1  
  - Runestone Engraved Table ×1  
  - Lava-filled Cauldron ×1  

---

#### Example 2: World Will Ritual  
A comprehensive example covering most custom ritual features:  
```json
{
  "ritual": "world",
  "range": [8, 8, 8],
  "iconItem": "goety_revelation:dimensional_will",
  "requirements": {
    "blocks": [
      { "block": "goety:night_beacon" },
      { "block": "minecraft:grass_block" },
      { "block": "minecraft:podzol" },
      { "block": "minecraft:mycelium" },
      { "block": "minecraft:moss_block" },
      { "block": "minecraft:crimson_nylium" },
      { "block": "minecraft:warped_nylium" },
      { "block": "minecraft:soul_sand" },
      { "block": "minecraft:end_stone" },
      { "block": "minecraft:purpur_block", "count": 12 },
      { "block": "minecraft:purpur_pillar", "count": 4 },
      { "block": "minecraft:light_gray_stained_glass", "count": 44 },
      { "block": "minecraft:crying_obsidian", "count": 12 },
      {
        "block": "#minecraft:candles",
        "state": {
          "Properties": {
            "waterlogged": "false",
            "lit": "true",
            "candles": "3"
          },
          "Name": "minecraft:purple_candle"
        },
        "count": 12
      },
      {
        "block": "goety_revelation:runestone_engraved_table",
        "state": { "Properties": { "core": "1" }, "Name": "goety_revelation:runestone_engraved_table" }
      },
      {
        "block": "goety_revelation:runestone_engraved_table",
        "state": { "Properties": { "core": "2" }, "Name": "goety_revelation:runestone_engraved_table" }
      },
      {
        "block": "goety_revelation:runestone_engraved_table",
        "state": { "Properties": { "core": "3" }, "Name": "goety_revelation:runestone_engraved_table" }
      },
      {
        "block": "goety_revelation:runestone_engraved_table",
        "state": { "Properties": { "core": "4" }, "Name": "goety_revelation:runestone_engraved_table" }
      },
      {
        "type": "check_chest",
        "container": [
          { "slot": { "item": "goety_revelation:revelation" } },
          { "slot": { "item": "minecraft:potion", "nbt": { "Potion": "minecraft:long_weakness" } } },
          { "slot": { "item": "minecraft:potion", "nbt": { "Potion": "revelationfix:strong_counterspell" } } },
          { "slot": { "item": "minecraft:potion", "nbt": { "Potion": "minecraft:harming" } } },
          { "slot": { "item": "minecraft:potion", "nbt": { "Potion": "minecraft:awkward" } } }
        ]
      }
    ],
    "entities": [
      {
        "entity": "minecraft:player",
        "nbt": { "abilities": { "mayfly": true } }
      },
      {
        "type": "or",
        "members": [
          { "entity": "minecraft:villager", "nbt": { "CustomName": "{\"extra\":[{\"text\":\"\"},{\"text\":\"jesus\"}],\"text\":\"\"}" } },
          { "entity": "minecraft:villager", "nbt": { "CustomName": "{\"extra\":[{\"text\":\"\"},{\"text\":\"耶稣\"}],\"text\":\"\"}" } }
        ]
      },
      { "type": "item_frame", "display": { "tag": "revelationfix:mystery_0" } },
      { "type": "item_frame", "display": { "tag": "revelationfix:mystery_1" } },
      { "type": "item_frame", "display": { "tag": "revelationfix:mystery_2" } },
      { "type": "item_frame", "display": { "tag": "revelationfix:mystery_3" } },
      { "type": "item_frame", "display": { "item": "goety:forbidden_piece" }, "count": 4 }
    ],
    "dimension_type": { "dimension": "minecraft:overworld" },
    "position": {
      "posX": { "min": 3999, "max": 4000 },
      "posZ": { "min": 3999, "max": 4000 }
    },
    "time": { "min": 3999, "max": 4936 }
  }
}
```

---

### Format Specifications  

#### Basic Properties  
| Key         | Required | Type     | Default       | Description                                                                 |
|-------------|----------|----------|---------------|-----------------------------------------------------------------------------|
| `ritual`    | **Yes**  | String   | -             | Registry name (no namespace). Must be unique and concise. Add localization: `jei.goety.craftType.<id>`. |
| `iconItem`  | No       | String   | `minecraft:air` | Icon shown in JEI/Patchouli (e.g., `"minecraft:smithing_table"`).           |
| `range`     | No       | Int[3]   | `[8,8,8]`     | 3D detection range centered on the Dark Altar (e.g., `[16,16,16]` = 32×32 block area). |

---

#### Requirements (`requirements`)  
*Optional*. Defines conditions for the ritual.  

##### Block Requirements (`blocks`)  
*Optional*. Array of block conditions. All must be satisfied.  
| Key       | Required | Type   | Default | Allowed Values              | Description                                                                 |
|-----------|----------|--------|---------|-----------------------------|-----------------------------------------------------------------------------|
| `type`    | No       | String | `normal`| `normal`, `check_chest`, `or`, `and` | Logic type for block checks.                                               |
| `count`   | No       | Int    | 1       | -                           | Number of times this block requirement must be met.                         |
| `block`   | Yes*     | String | -       | -                           | Block ID (e.g., `"minecraft:purpur_block"`). Required for `normal` type.    |
| `state`   | No       | Object | -       | -                           | Specific block state properties (e.g., `"lit": "true"`).                    |
| `container`| Yes*     | Array  | -       | -                           | For `check_chest`: items required in a container.                           |

##### Entity Requirements (`entities`)  
*Optional*. Array of entity conditions. All must be satisfied.  
| Key       | Required | Type   | Default | Allowed Values          | Description                                                                 |
|-----------|----------|--------|---------|-------------------------|-----------------------------------------------------------------------------|
| `type`    | No       | String | `normal`| `normal`, `item_frame`, `or`, `and` | Logic type for entity checks.                                               |
| `count`   | No       | Int    | 1       | -                       | Number of entities required.                                                |
| `entity`  | Yes*     | String | -       | -                       | Entity ID (e.g., `"minecraft:villager"`). Required for `normal` type.       |
| `nbt`     | No       | SNBT   | -       | -                       | Exact NBT data the entity must have (use sparingly for performance).        |
| `display` | Yes*     | Object | -       | -                       | For `item_frame`: displayed item/tag (e.g., `"tag": "revelationfix:mystery_0"`). |

##### Dimension Requirement (`dimension_type`)  
*Optional*. Restricts ritual to specific dimensions.  
| Key           | Required | Type   | Default               | Description                     |
|---------------|----------|--------|-----------------------|---------------------------------|
| `dimension`   | No       | String | `minecraft:overworld` | Dimension ID (e.g., `"minecraft:the_nether"`). |

##### Position Requirement (`position`)  
*Optional*. Restricts ritual to specific coordinates.  
| Key   | Required | Type   | Description                  |
|-------|----------|--------|------------------------------|
| `posX`| No       | Object | `{ "min": X1, "max": X2 }`   |
| `posZ`| No       | Object | `{ "min": Z1, "max": Z2 }`   |

##### Time Requirement (`time`)  
*Optional*. Restricts ritual to specific in-game times (ticks).  
| Key   | Required | Type   | Description                  |
|-------|----------|--------|------------------------------|
| `min` | No       | Long   | Minimum time (e.g., `0`).    |
| `max` | No       | Long   | Maximum time (e.g., `24000`).|