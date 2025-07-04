**Witch Brewing**  
Create Witch Brew data packs using the API provided by the Goety Revelation mod.  
You can add custom/override existing brewing materials (Capacity Agents, Catalysts, Augmentations) by writing JSON files in your own data pack to implement Witch Brew Plugin plugins.  

**Example**  
```json
{
  "plugin": "Goety Revelation",
  "expanded": {
    "capacity": [
      {
        "item": "goety:unholy_blood",
        "level": 6
      },
      {
        "item": "goety_revelation:broken_halo",
        "level": 7
      }
    ],
    "catalysts": [
      {
        "type": "normal_item",
        "item": "goety:ominous_orb",
        "effect": "goety:cursed",
        "capacityExtra": 4,
        "soulCost": 66,
        "duration": 900
      }
    ],
    "augmentation": [
      {
        "item": "goety:heart_of_the_night",
        "modifier": "amplifier",
        "level": 3
      }
    ]
  },
  "conditions": [
    {
      "type": "forge:mod_loaded",
      "modid": "goety_revelation"
    }
  ]
}
```

**Format Specifications**  
**Basic Structure**  
- `plugin`  
  *Required*  
  Type: String  
  Unique identifier for your data pack plugin.  

- `expanded`  
  *Required*  
  Type: JsonObject  
  Optional elements: `capacity`, `catalysts`, `augmentation`  
  Defines the content expansions to apply.  

- `conditions`  
  *Required*  
  Type: JsonArray  
  Load conditions; no content will be registered if unmet (functions identically to vanilla conditions).  

---

**Capacity Agent Specifications**  
`capacity` is *optional*.  

- `item`  
  *Required*  
  Type: String  
  Registry name of the capacity item. Overrides existing level if already defined. Level 6/7 agents provide 8 capacity points.  

- `level`  
  *Required*  
  Type: int  
  Range: [0, 7]  
  Tier level of the capacity agent.  

---

**Catalyst Specifications**  
`catalysts` is *optional*.  

- `type`  
  *Required*  
  Type: String  
  Allowed values: [`normal_item`, `entity_brew`]  
  - `normal_item`: Item catalyst  
  - `entity_brew`: Entity catalyst  

- `item`  
  *Conditionally required*  
  Type: String  
  Registry name of the item catalyst. Overrides existing catalysts if defined.  
  *Mandatory when type is `normal_item`*.  

- `entity`  
  *Conditionally required*  
  Type: String  
  Registry name of the entity catalyst. Overrides existing catalysts if defined.  
  *Mandatory when type is `entity_brew`*.  

- `effect`  
  *Required*  
  Type: String  
  Registry name of the potion effect generated.  

- `capacityExtra`  
  *Optional*  
  Type: int  
  Default: 0  
  Additional capacity cost for this catalyst.  

- `soulCost`  
  *Required*  
  Type: int  
  Soul consumption value.  

- `duration`  
  *Optional*  
  Type: int  
  Default: 1  
  Default effect duration in ticks.  
  *Omit for instant effects*.  

---

**Augmentation Specifications**  
`augmentation` is *optional*.  

- `item`  
  *Required*  
  Type: String  
  Registry name of the augmentation item. Overrides existing augmentations if defined.  

- `modifier`  
  *Required*  
  Type: String  
  Allowed values: [`duration`, `amplifier`, `aoe`, `linger`, `quaff`, `velocity`, `aquatic`, `fire_proof`]  
  Type of enhancement.  

- `level`  
  *Required*  
  Type: int  
  Range: [1, *max_level*] (see table below)  
  Tier level of the augmentation.  

**Augmentation Type ↔ Max Level Table**  
| Modifier     | Max Level |  
|--------------|-----------|  
| duration     | 5         |  
| amplifier    | 5         |  
| aoe          | 5         |  
| linger       | 5         |  
| quaff        | 5         |  
| velocity     | 5         |  
| aquatic      | 1         |  
| fire_proof   | 1         |  

---

**Patchouli Guide Integration**  
**Catalysts**  
To auto-populate catalysts in the Witch Brewing (Patchouli) guide, add a localization entry:  
`"patchouli.witch_brew.<effect_id>" : "Description"`  
*Example from Revelation*:  
`"patchouli.witch_brew.effect.revelationfix.counterspell" : "One drop, just one! While those arrogant crystals still flicker... before the incantation pierces your bones... throw it!"`  

**Capacity Agents**  
Custom capacity agents are automatically added to the Patchouli guide.  
*Example*: Revelation's built-in level-6 agent `"goety:unholy_blood"`.  

**Augmentations**  
*Auto-population is not implemented for this category*.