# Brewing
通过**诡厄巫法启示录**模组提供的API写**女巫精酿**的数据包。  
你可以通过编写自己的数据包攥写JSON文件来实现**添加自定义/覆盖原有**精酿材料的女巫精酿Plugin插件。(容量剂，催化剂，增强剂)  
**容量剂，催化剂，增强剂**三种精酿材料是编写在一个JSON文件里面的，然后在文件里面声明你的精酿Plugin的名字，以及(可选)加载条件。

## Example/例子
    {
      "plugin" : "Goety Revelation",
      "expanded" : {
        "capacity" : [
          {
            "item" : "goety:unholy_blood",
            "level" : 6
          },
          {
            "item" : "goety_revelation:broken_halo",
            "level" : 7
          }
        ],
        "catalysts" : [
          {
            "type" : "normal_item",
            "item" : "goety:ominous_orb",
            "effect" : "goety:cursed",
            "capacityExtra": 4,
            "soulCost" : 66,
            "duration" : 900
          }
        ],
        "augmentation" : [
          {
            "item" : "goety:heart_of_the_night",
            "modifier" : "amplifier",
            "level" : 3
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
## 格式 

***

### 基本内容
#### **`plugin`**
**`必备`**  
**类型: String**   
你的数据包插件的名字，尽量做到独特。  

#### **`expanded`**
**`必备`**   
**类型: JsonArray**  
**可选元素:`capacity` `catalysts` `augmentation`**  
定义你要应用的扩展内容。
  
#### **`conditions`**
**`必备`**   
**类型: JsonArray**   
加载条件，不满足时不注册任何内容(用法和原版的一样)。

***

### 容量剂内容
容量剂`capacity`是**`可选`**的。
#### **`item`**
**`必备`**  
**类型: String**   
该容量剂的注册名，若原本就有此容量剂为本物品，则覆盖原本容量剂的等级。 
  
#### **`level`**
**`必备`**  
**类型: int**   
**范围: [0, 7]**   
该容量剂的等级。