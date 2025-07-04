# Custom Ritual
通过**诡厄巫法启示录**模组提供的API编写你的自定义仪式。  
注意，不可通过使仪式名字与**诡厄巫法**本体的仪式相同来覆盖原有的仪式结构，会有一定程度的问题出现。  
文件位置：data/<命名空间>/goety_ritual/ritual/  
# 注意事项
本篇所提及的“仪式”皆为 **诡厄巫法合成类型仪式**。  
请勿将你的仪式名(plugin名)命名为以下任一:  
* animation
* forge
* magic
* sabbath
* geoturgy
* necroturgy
* adept_nether
* expert_nether
* frost
* sky
* storm
* deep

这些都为诡厄巫法本体的合成仪式。
# 示例
## 示例一：大师锻造仪式
此为诡厄巫法启示录的大师锻造仪式的json代码。

    {
      "ritual" : "master_forge",
      "iconItem" : "minecraft:smithing_table",
      "requirements" : {
        "blocks" : [
          {
            "block" : "minecraft:smithing_table"
          },
          {
            "block" : "#minecraft:anvil"
          },
          {
            "block" : "goety_revelation:runestone_engraved_table"
          },
          {
            "block" : "minecraft:lava_cauldron"
          }
        ]
      }
    }

### 解析
    "ritual" : "master_forge"  

定义了仪式的注册名。  
这里为master_forge。  

    "iconItem" : "minecraft:smithing_table"

定义了仪式的图标物品（在JEI和帕秋莉手册上面显示的）。  
这里为[锻造台](https://minecraft.wiki/w/Smithing_Table)。  

    "requirements" : { ... }

这里开始定义仪式所需的要求。  
这里的要求只有blocks，说明仅需要判断周围方块。  

    "blocks" : [
          {
            "block" : "minecraft:smithing_table"
          },
          {
            "block" : "#minecraft:anvil"
          },
          {
            "block" : "goety_revelation:runestone_engraved_table"
          },
          {
            "block" : "minecraft:lava_cauldron"
          }
        ]

这里定义了所需要的方块。  
总共需要：
* [锻造台](https://minecraft.wiki/w/Smithing_Table) x 1
* [含有铁砧tag的方块](https://minecraft.wiki/w/Anvil) x 1
* 符文镶嵌台 x 1
* [充满熔岩的炼药锅](https://minecraft.wiki/w/Cauldron#Holding_lava) x 1
## 示例二：世界意志仪式
一个涵盖了自定义仪式大部分可用内容的仪式。

    {
      "ritual" : "world",
      "range" : [8, 8, 8],
      "iconItem" : "goety_revelation:dimensional_will",
      "requirements" : {
        "blocks" : [
          {
            "block" : "goety:night_beacon"
          },
          {
            "block" : "minecraft:grass_block"
          },
          {
            "block" : "minecraft:podzol"
          },
          {
            "block" : "minecraft:mycelium"
          },
          {
            "block" : "minecraft:moss_block"
          },
          {
            "block" : "minecraft:crimson_nylium"
          },
          {
            "block" : "minecraft:warped_nylium"
          },
          {
            "block" : "minecraft:soul_sand"
          },
          {
            "block" : "minecraft:end_stone"
          },
          {
            "block" : "minecraft:purpur_block",
            "count" : 12
          },
          {
            "block" : "minecraft:purpur_pillar",
            "count" : 4
          },
          {
            "block" : "minecraft:light_gray_stained_glass",
            "count" : 44
          },
          {
            "block" : "minecraft:crying_obsidian",
            "count" : 12
          },
          {
            "block" : "#minecraft:candles",
            "state" : {
              "Properties": {
                "waterlogged": "false",
                "lit": "true",
                "candles": "3"
              },
              "Name": "minecraft:purple_candle"
            },
            "count" : 12
          },
          {
            "block" : "goety_revelation:runestone_engraved_table",
            "state" : {
              "Properties": {
                "core": "1"
              },
              "Name": "goety_revelation:runestone_engraved_table"
            }
          },
          {
            "block" : "goety_revelation:runestone_engraved_table",
            "state" : {
              "Properties": {
                "core": "2"
              },
              "Name": "goety_revelation:runestone_engraved_table"
            }
          },
          {
            "block" : "goety_revelation:runestone_engraved_table",
            "state" : {
              "Properties": {
                "core": "3"
              },
              "Name": "goety_revelation:runestone_engraved_table"
            }
          },
          {
            "block" : "goety_revelation:runestone_engraved_table",
            "state" : {
              "Properties": {
                "core": "4"
              },
              "Name": "goety_revelation:runestone_engraved_table"
            }
          },
          {
            "type" : "check_chest",
            "container" : [
              {
                "slot" : {
                  "item" : "goety_revelation:revelation"
                }
              },
              {
                "slot" : {
                  "item" : "minecraft:potion",
                  "nbt" : {
                    "Potion" : "minecraft:long_weakness"
                  }
                }
              },
              {
                "slot" : {
                  "item" : "minecraft:potion",
                  "nbt" : {
                    "Potion" : "revelationfix:strong_counterspell"
                  }
                }
              },
              {
                "slot" : {
                  "item" : "minecraft:potion",
                  "nbt" : {
                    "Potion" : "minecraft:harming"
                  }
                }
              },
              {
                "slot" : {
                  "item" : "minecraft:potion",
                  "nbt" : {
                    "Potion" : "minecraft:awkward"
                  }
                }
              }
            ]
          }
        ],
        "entities" : [
          {
            "entity" : "minecraft:player",
            "nbt" : {
              "abilities" : {
                "mayfly" : true
              }
            }
          },
          {
            "type" : "or",
            "members" : [
              {
                "entity" : "minecraft:villager",
                "nbt" : {
                  "CustomName" : "{\"extra\":[{\"text\":\"\"},{\"text\":\"jesus\"}],\"text\":\"\"}"
                }
              },
              {
                "entity" : "minecraft:villager",
                "nbt" : {
                  "CustomName" : "{\"extra\":[{\"text\":\"\"},{\"text\":\"耶稣\"}],\"text\":\"\"}"
                }
              }
            ]
          },
          {
            "type" : "item_frame",
            "display" : {
              "tag" : "revelationfix:mystery_0"
            }
          },
          {
            "type" : "item_frame",
            "display" : {
              "tag" : "revelationfix:mystery_1"
            }
          },
          {
            "type" : "item_frame",
            "display" : {
              "tag" : "revelationfix:mystery_2"
            }
          },
          {
            "type" : "item_frame",
            "display" : {
              "tag" : "revelationfix:mystery_3"
            }
          },
          {
            "type" : "item_frame",
            "display" : {
              "item" : "goety:forbidden_piece"
            },
            "count" : 4
          }
        ],
        "dimension_type" : {
            "dimension" : "minecraft:overworld"
        },
        "position" : {
          "posX" : {
            "min" : 3999,
            "max" : 4000
          },
          "posZ" : {
            "min" : 3999,
            "max" : 4000
          }
        },
        "time" : {
          "min" : 3999,
          "max" : 4936
        }
      }
    }
  

# 格式

***

## 基本内容
#### **`ritual`**
**`必备`**  
**类型: String**   
此仪式的注册名(无需填写命名空间)，建议写的独特和简洁。 
> 请为此仪式添加其名字的本地化键 -> jei.goety.craftType.<id> : ""  
> 例如启示录内置的大师锻造仪式 -> "jei.goety.craftType.master_forge": "大师锻造" 
  
  
#### **`iconItem`**
**`建议填写`**  
**类型: String**   
**默认：minecraft:air**  
此仪式的图标物品的注册名(查看JEI及帕秋莉手册内容时的图标)。  
  
  
#### **`range`**
**`可选`**  
**类型: Int数组**   
`range`为一个长度为**3**的**int**数组，用来描述此仪式的三维检测范围。  
默认为诡厄巫法默认的仪式检测范围(>= 2.5.34.2)或者`[8, 8, 8]`(<2.5.34.2)  
> 若想让仪式检测以黑暗祭坛为中心周围32格的方形范围内的方块，此项应当填写为`[16, 16, 16]`  

***

## 需求内容
需求内容`requirements`是 **`可选`** 的。  
> 所以你可以制作一个不需要任何方块，实体以及其他要求的仪式。  

***

### 方块需求
方块需求`blocks`是 **`可选`** 的。  
类型为JsonArray, 内包含多个并列的方块需求。  
此仪式需要满足这个需求列表内的所有需求。
#### **`type`**
**`可选`**  
**类型: String**   
**默认值:`normal`**  
**允许 : [`normal`, `check_chest`, `or`, `and`]**    
选择该方块需求的类型，程序会根据此来寻找对应的读取格式读取该需求。  
关于方块需求的读取详情请见：  
  
  
#### **`count`**
**`可选`**  
**类型: int**   
**默认值: 1**  
该方块需求在此仪式内需要被**满足/检测**的次数。   

***

### 实体需求
实体需求`entities`是 **`可选`** 的。  
类型为JsonArray, 内包含多个并列的实体需求。  
此仪式需要满足这个需求列表内的所有需求。  
#### **`type`**
**`可选`**  
**类型: String**   
**默认值:`normal`**  
**允许 : [`normal`, `item_frame`, `or`, `and`]**    
选择该实体需求的类型，程序会根据此来寻找对应的读取格式读取该需求。  
关于实体需求的读取详情请见：  
  
  
#### **`count`**
**`可选`**  
**类型: int**   
**默认值: 1**  
该实体需求在此仪式内需要被**满足/检测**的次数。     
  
  
#### **`nbt`**
**`特殊条件时可选`**  
**类型: SNBT格式**   
**默认值: 无**  
该实体需求需要满足的给定NBT的内容。   
判断方式：检测实体是否包含给定的NBT的所有标签并比较标签数据是否相同。  
> 尽量少使用NBT判断，这对性能影响较大。  

***

### 维度需求
维度需求是 **`可选`** 的。
类型为JsonObject, 内含一个仪式所需维度。 
若此需求不存在，不对仪式维度需求做限制。  
#### **`dimension`**
**`可选`**  
**类型: String**   
**默认值: minecraft:overworld**  
维度类型的注册名。  

***

