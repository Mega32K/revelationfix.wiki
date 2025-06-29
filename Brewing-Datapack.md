![](https://i.mcmod.cn/post/cover/20250531/1748635437_2_uyLJ.jpg)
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
**可选元素:[`capacity`](https://github.com/Mega32K/revelationfix/wiki/Brewing-Datapack#%E5%AE%B9%E9%87%8F%E5%89%82%E5%86%85%E5%AE%B9) [`catalysts`](https://github.com/Mega32K/revelationfix/wiki/Brewing-Datapack#%E5%82%AC%E5%8C%96%E5%89%82%E5%86%85%E5%AE%B9) [`augmentation`](https://github.com/Mega32K/revelationfix/wiki/Brewing-Datapack#%E5%A2%9E%E5%BC%BA%E5%89%82%E5%86%85%E5%AE%B9)**  
定义你要应用的扩展内容。
  
#### **`conditions`**
**`必备`**   
**类型: JsonArray**   
加载条件，不满足时不注册任何内容(用法和原版的`conditions`一样)。

***

### 容量剂内容
容量剂`capacity`是 **`可选`** 的。
#### **`item`**
**`必备`**  
**类型: String**   
该容量剂物品的注册名，若原本就有此物品的容量剂，则覆盖原本容量剂的等级。 
level6和level7的容量剂将会提供8点容量。
  
  
#### **`level`**
**`必备`**  
**类型: int**   
**范围: [0, 7]**   
该容量剂的等级。

***

### 催化剂内容
催化剂`catalysts`是 **`可选`** 的。
#### **`type`**
**`必备`**  
**类型: String**   
**允许值: [`normal_item`, `entity_brew`]**  
该催化剂的类型。  
  
* normal_item: 物品催化剂  
* entity_brew：实体催化剂  
  
  
#### **`item`**
**`特殊条件时必备`**  
**类型: String**   
该物品催化剂物品的注册名。  
若原本就有此物品催化剂，则覆盖原本物品催化剂。
> 当催化剂类型为`normal_item`时必备。
  
  
#### **`entity`**
**`特殊条件时必备`**  
**类型: String**   
该实体催化剂实体的注册名。  
若原本就有此实体催化剂，则覆盖原本实体催化剂。
> 当催化剂类型为`entity_brew`时必备。
  
  
#### **`effect`**
**`必备`**  
**类型: String**   
该催化剂所会产生的药水效果的注册名。 
  
  
#### **`capacityExtra`**
**`可选`**  
**类型: int**   
**默认值: 0**  
该催化剂的额外容量占用。 
  
  
#### **`soulCost`**
**`必备`**  
**类型: int**    
该催化剂的灵魂消耗值。
  
  
#### **`duration`**
**`可选`**  
**类型: int**   
**默认值: 1**  
该催化剂的默认药剂效果持续时间(tick)。
> 即时药水效果建议不选此项。 

***

### 增强剂内容
容量剂`augmentation`是 **`可选`** 的。
#### **`item`**
**`必备`**  
**类型: String**   
该增强剂物品的注册名，若原本就有此物品的增强剂，则覆盖原本增强剂。 
  
  
#### **`modifier`**
**`必备`**  
**类型: String**   
**允许值: [`duration`, `amplifier`, `aoe`, `linger`, `quaff`, `velocity`, `aquatic`, `fire_proof`]**  
该增强剂的增强类型。  
不同的类型有不同的最大等级限制，详情见其对应表。 
  
  
#### **`level`**
**`必备`**  
**类型: int**   
**范围: [1, 增强剂的`modifier`的最大等级]**   
该增强剂的等级。  
增强剂的等级范围是特殊的，具体见下方对应表 :  
**增强类型   ->   最大等级**  
![duration  ->  5](https://img.shields.io/badge/duration-5-ecebe6?labelColor=B446C6&style=for-the-badge)  
![amplifier  ->  5](https://img.shields.io/badge/amplifier-5-ecebe6?labelColor=B446C6&style=for-the-badge)  
![aoe  ->  5](https://img.shields.io/badge/aoe-5-ecebe6?labelColor=B446C6&style=for-the-badge)  
![lingering  ->  5](https://img.shields.io/badge/lingering-5-ecebe6?labelColor=B446C6&style=for-the-badge)  
![quaff  ->  5](https://img.shields.io/badge/quaff-5-ecebe6?labelColor=B446C6&style=for-the-badge)  
![velocity  ->  5](https://img.shields.io/badge/lingering-5-ecebe6?labelColor=B446C6&style=for-the-badge)  
![isAquatic  ->  1](https://img.shields.io/badge/isAquatic-1-ecebe6?labelColor=B446C6&style=for-the-badge)  
![isFireProof  ->  1](https://img.shields.io/badge/isFireProof-1-ecebe6?labelColor=B446C6&style=for-the-badge)   

## 自动帕秋莉
### 催化剂
如若想让你的催化剂能自动填充到女巫酿造学(帕秋莉手册)上，请自行添加一行本地化键 ：  

    "patchouli.witch_brew.<该催化剂提供的效果的ID>" : "描述"

例如启示录内置的一条催化剂描述 ：

    "patchouli.witch_brew.effect.revelationfix.counterspell" : "一滴，就一滴！趁那些狂妄的聚晶还在闪烁…咒语还没扎进你骨头缝里…泼出去！"
    
![法术反制效果催化剂](https://i.mcmod.cn/editor/upload/20250630/1751220161_239317_vqwr.png)
### 容量剂
如果你自定义了新的容量剂，不用担心，启示录会自动将此容量剂添加到帕秋莉手册上。  
![启示录内置的6级容量剂"不洁之血"](https://i.mcmod.cn/editor/upload/20250630/1751220329_239317_Mmph.png)
### 增强剂
偶不，这一块内容并未制作自动填充。




















































































































































































































































































































