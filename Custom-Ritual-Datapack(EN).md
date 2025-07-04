Here is the professional translation of the Custom Ritual documentation for the Goety Revelation mod:

---

# Custom Ritual  
Create custom rituals using the API provided by the **Goety Revelation** mod.  
*Note*: Do not override core Goety rituals by using identical ritual names, as this may cause conflicts or unexpected behavior.  
**File Location**: `data/<namespace>/goety_ritual/ritual/`  

---

# Important Notes  
All "rituals" referenced herein refer to **Goety Crafting-Type Rituals**.  
Avoid naming your ritual (plugin name) as any of the following:  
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
*These are reserved for core Goety crafting rituals.*  

---

# Examples  
## Example 1: Master Forge Ritual  
JSON code for Goety Revelation’s Master Forge Ritual:  
```json
{
  "ritual": "master_forge",
  "iconItem": "minecraft:smithing_table",
  "requirements": {
    "blocks": [
      {
        "block": "minecraft:smithing_table"
      },
      {
        "block": "#minecraft:anvil"
      },
      {
        "block": "goety_revelation:runestone_engraved_table"
      },
      {
        "block": "minecraft:lava_cauldron"
      }
    ]
  }
}
```

### Breakdown  
```json
"ritual": "master_forge"
```  
Defines the ritual’s registry name (here: `master_forge`).  

```json
"iconItem": "minecraft:smithing_table"
```  
Specifies the icon item displayed in JEI and Patchouli guides ([Smithing Table](https://minecraft.wiki/w/Smithing_Table)).  

```json
"requirements": { ... }
```  
Defines ritual requirements. The `blocks` field indicates only surrounding blocks need validation.  

```json
"blocks": [
  { "block": "minecraft:smithing_table" },
  { "block": "#minecraft:anvil" },
  { "block": "goety_revelation:runestone_engraved_table" },
  { "block": "minecraft:lava_cauldron" }
]
```  
Lists required blocks:  
- [Smithing Table](https://minecraft.wiki/w/Smithing_Table) × 1  
- [Blocks with `#minecraft:anvil` tag](https://minecraft.wiki/w/Anvil) × 1  
- Runestone Engraved Table × 1  
- [Lava-filled Cauldron](https://minecraft.wiki/w/Cauldron#Holding_lava) × 1  

---