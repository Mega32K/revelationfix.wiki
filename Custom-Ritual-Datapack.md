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
