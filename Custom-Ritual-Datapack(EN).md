# Custom Ritual  
Create your custom rituals using the API provided by the **Goety Revelation** mod.  
**Important:** Do not override original Goety rituals by using identical ritual names, as this may cause significant issues.  
File location: `data/<namespace>/goety_ritual/ritual/`  

# Precautions  
All "rituals" mentioned herein refer to **Goety Synthesis Rituals**.  
**DO NOT** name your ritual (plugin) as any of the following:  
* `animation`  
* `forge`  
* `magic`  
* `sabbath`  
* `geoturgy`  
* `necroturgy`  
* `adept_nether`  
* `expert_nether`  
* `frost`  
* `sky`  
* `storm`  
* `deep`  

These are reserved for Goety's core synthesis rituals.  

# Examples  
## Example 1: Master Forge Ritual  
JSON code for Goety Revelation's Master Forge ritual:  
```json
{
  "ritual" : "master_forge",
  "iconItem" : "minecraft:smithing_table",
  "requirements" : {
    "blocks" : [
      {"block" : "minecraft:smithing_table"},
      {"block" : "#minecraft:anvil"},
      {"block" : "goety_revelation:runestone_engraved_table"},
      {"block" : "minecraft:lava_cauldron"}
    ]
  }
}
```

### Explanation  
`"ritual" : "master_forge"`  
Defines the ritual's registry name.  

`"iconItem" : "minecraft:smithing_table"`  
Sets the display icon (shown in JEI and Patchouli book).  

`"requirements" : { ... }`  
Defines ritual requirements (block validation only in this case).  

`"blocks" : [ ... ]`  
Required blocks:  
- Smithing Table × 1  
- Anvil (any #minecraft:anvil tag) × 1  
- Runestone Engraved Table × 1  
- Lava-filled Cauldron × 1  

---

## Example 2: World Will Ritual  
Demonstrates comprehensive custom ritual configuration:  
```json
{
  "ritual" : "world",
  "range" : [8, 8, 8],
  "iconItem" : "goety_revelation:dimensional_will",
  "requirements" : {
    "blocks" : [
      // Block requirements with states/counts
      {"block" : "goety:night_beacon"},
      // ... (additional blocks with count/states)
      {
        "type" : "check_chest",
        "container" : [
          {"slot" : {"item" : "goety_revelation:revelation"}},
          // ... (container slot validations)
        ]
      }
    ],
    "entities" : [
      // Entity validations with NBT
      {"entity" : "minecraft:player", "nbt" : { ... }},
      {
        "type" : "or",
        "members" : [
          {"entity" : "minecraft:villager", "nbt" : { ... }},
          {"entity" : "minecraft:villager", "nbt" : { ... }}
        ]
      },
      // Item frame validations
      {"type" : "item_frame", "display" : { ... }}
    ],
    "dimension_type" : "minecraft:overworld",
    "position" : {
      "posX" : {"min" : 3999, "max" : 4000},
      "posZ" : {"min" : 3999, "max" : 4000}
    },
    "time" : {"min" : 3999, "max" : 4936}
  }
}
```

---

# Format Specification  

## Core Elements  
#### **`ritual`**  
*(Required)*  
**Type:** String  
Registry name (no namespace). Must be unique and concise.  
> **Localization Requirement:**  
> Add localization key: `jei.goety.craftType.<id>`  
> Example: `"jei.goety.craftType.master_forge": "Master Forge"`  

#### **`iconItem`**  
*(Recommended)*  
**Type:** String  
**Default:** `"minecraft:air"`  
Item registry name for JEI/Patchouli display icon.  

#### **`range`**  
*(Optional)*  
**Type:** int[3]  
3-integer array defining ritual detection boundaries.  
Default: Goety's standard detection range (≥2.5.34.2) or `[8,8,8]` (<2.5.34.2)  
> To scan 32-block area: Use `[16,16,16]`  

---

## Requirements  
`requirements` section is *optional*.  

### Block Requirements  
**Key:** `blocks` *(Optional)*  
**Type:** JSON Array  
Validates all listed block requirements.  
#### **`type`**  
*(Optional)*  
**Type:** String  
**Default:** `"normal"`  
**Values:** [`"normal"`, `"check_chest"`, `"or"`, `"and"`]  
Determines validation logic.  
> [Detailed Documentation](https://github.com/Mega32K/revelationfix/wiki/Custom-Rituals:-Block-Requirements)  

#### **`count`**  
*(Optional)*  
**Type:** int  
**Default:** `1`  
Required instances of this block.  

---

### Entity Requirements  
**Key:** `entities` *(Optional)*  
**Type:** JSON Array  
Validates all listed entity requirements.  
#### **`type`**  
*(Optional)*  
**Type:** String  
**Default:** `"normal"`  
**Values:** [`"normal"`, `"item_frame"`, `"or"`, `"and"`]  
Determines validation logic.  
> [Detailed Documentation](https://github.com/Mega32K/revelationfix/wiki/Custom-Rituals:-Entity-Requirements)  

#### **`count`**  
*(Optional)*  
**Type:** int  
**Default:** `1`  
Required instances of this entity.  

#### **`nbt`**  
*(Conditionally optional)*  
**Type:** SNBT  
Validates entity NBT data.  
> ⚠️ Minimize NBT checks for performance.  

---

### Dimension Requirement  
*(Optional)*  
**Type:** String or String[]  
Accepts single dimension or array for OR logic.  
**Example (single):**  
```json
"dimension_type" : "minecraft:overworld"
```  
**Example (multiple):**  
```json
"dimension_type" : ["minecraft:overworld", "minecraft:the_nether"]
```  

---

### Position Requirement  
*(Optional)*  
**Type:** JSON Object  
Validates Dark Altar coordinates.  
#### **`posX`/`posY`/`posZ`**  
*(Optional)*  
**Type:** Object with `min`/`max`  
**Example:**  
```json
"posX": {"min": -32.0, "max": 32.0}
```  

---

### Time Requirement  
*(Optional)*  
**Type:** JSON Object  
Validates in-game time.  
#### **`min`**  
*(Optional)*  
**Type:** long  
**Default:** `Long.MIN_VALUE`  
Earliest valid time (day ticks).  
#### **`max`**  
*(Optional)*  
**Type:** long  
**Default:** `Long.MAX_VALUE`  
Latest valid time (day ticks).  

---