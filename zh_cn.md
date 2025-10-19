ElementEndow 库 - 开发者文档
ElementEndow 是一个为Minecraft添加元素属性和反应系统的模组。现在它已被重构为一个库模组，允许其他开发者轻松创建扩展或将元素系统集成到自己的模组中。

可以在config/element_endow_elements.properties文件中自行添加和修改元素

# Element Endow Configuration
# Add elements in format: modid:element_name
elements=



添加注册的元素会自动注册对应的attribute，在游戏中使用/attribute指令即可查询。

模组为玩家和livingentity实体自动添加上注册的元素attributes。可以随意对这些实体的相关attributes进行修改测试。



添加了元素属性的交互，即“元素反应”：Element Reaction。

“元素反应拥有两种类型”：internal和induced，即内部反应和诱发反应，正如它们的作用效果不同，其对应的数据包写法也不同。



internal：

当玩家同时激活多个元素时触发

每20游戏刻（1秒）自动检测一次

提供持续的增益或状态效果

实际效果示例：

同时激活火+雷电元素：获得速度和力量加成

同时激活水+冰元素：获得抗性和水下呼吸

同时激活土+自然元素：获得生命恢复和吸收效果



induced：

当玩家攻击拥有特定元素的目标时触发

基于攻击者的元素和目标元素的组合

立即产生效果

实际效果示例：

火元素攻击冰元素目标：倍率伤害 + 减速效果

水元素攻击雷电元素目标：倍率伤害 + 恶心效果

土元素攻击风元素目标：倍率伤害 + 悬浮效果



所能使用的效果均为mobeffect，倍率伤害则来自数据包中rate字段的值与元素属性的值运算得出。



在internal中倍率被用于影响效果强度，倍率 = (元素1值 + 元素2值 + ...) / 元素数量 × rate。

在induced中rate含有两个值，前者为攻击倍率，后者为防御倍率。最终伤害 = 原始伤害 × 伤害倍率 / 防御倍率。

可以通过这两种不同类型的reaction写出元素反应或者元素克制（倍率伤害）



施加效果拥有两种模式：1.afflict，即对目标施加mobeffect，攻击击中时触发。2.empower，，即对自身施加mobeffect，满足条件时触发。



下列是数据包字段解析和实例

根级字段

字段名         类型    必需               描述                                              示例

key             String    对       反应配置的唯一标识符                 "elemental_synergy"

type           String    对       反应类型 (INTERNAL/INDUCED)        "INTERNAL"

reactions    Array    对        反应条目数组    [...]



反应条目字段

匹配条件字段

字段名              类型        适用类型                      描述                                  示例

match             Array       INTERNAL      需要同时激活的元素列表       ["fire", "lightning"]

two_match     Array       INDUCED       攻击者和目标的元素组合        ["fire", "ice"]



效果强度字段

字段名             类型          适用类型                         描述                                   示例

rate             Number       INTERNAL      反应倍率（基于元素平均值）              0.15

rate                Array         INDUCED       伤害倍率和防御倍率 [伤害, 防御]       [1.5, 0.8]



效果字段 (effect)

字段名             类型              描述                               结构说明

afflict              Array    对目标施加的负面效果         效果实例数组

empower        Array    对施法者施加的增益效果     效果实例数组



效果实例结构

每个效果实例由4个参数组成：

["效果ID", 持续时间, 等级, 是否显示粒子]、

内部反应示例：

{
  "key": "elemental_synergy",
  "type": "INTERNAL",
  "reactions": [
    {
      "match": ["element_endow:fire", "element_endow:lightning"],
      "rate": 0.15,
      "effect": {
        "afflict": [],
        "empower": [
          ["minecraft:speed", 100, 1, true],
          ["minecraft:strength", 100, 0, true]
        ]
      }
    }
  ]
}
游戏内效果：

当玩家同时拥有火和雷电元素时

每5秒获得速度Ⅱ（100刻）和力量Ⅰ（100刻）效果

效果强度基于火和雷电元素的平均值 × 0.15



诱发反应示例：

{
  "key": "elemental_combat", 
  "type": "INDUCED",
  "reactions": [
    {
      "two_match": ["element_endow:fire", "element_endow:ice"],
      "rate": [1.5, 0.8],
      "effect": {
        "afflict": [
          ["minecraft:slowness", 60, 1, true],
          ["minecraft:weakness", 60, 0, true]
        ],
        "empower": [
          ["minecraft:fire_resistance", 100, 0, true]
        ]
      }
    }
  ]
}
游戏内效果：

当火元素玩家攻击冰元素目标时

伤害 ×1.5倍，目标防御 ×0.8倍

目标获得缓慢Ⅱ和虚弱Ⅰ效果（3秒）

攻击者获得防火效果（5秒）



主要接口和方法
1. 元素系统
元素系统负责管理元素的注册和实体元素值的操作。

ElementSystemAPI: 元素系统的主入口。

getElementSystem(): 返回 IElementSystem 实例。

getReactionManager(): 返回 IReactionManager 实例。

IElementSystem: 元素系统的核心接口。

registerElement(String elementId, String displayName, double defaultValue, double minValue, double maxValue): 注册新元素。成功返回 true。

getElementValue(LivingEntity entity, String elementId): 获取实体上指定元素的值。

setElementBaseValue(LivingEntity entity, String elementId, double value): 设置实体上元素的基值（会在最小/最大值之间钳制）。

hasElementAttribute(LivingEntity entity, String elementId): 检查实体是否拥有指定的元素属性。

getRegisteredElements(): 返回所有已注册元素ID的集合。

2. 反应系统
反应系统处理内部反应和诱发反应。

IReactionManager: 反应系统的核心接口。

processInternalReaction(Player player, List<String> activeElements): 为具有给定活跃元素的玩家处理内部反应。返回 IReactionResult 列表。

processInducedReaction(Player attacker, LivingEntity target, String attackingElement): 处理当带有元素的攻击者攻击目标时的诱发反应。返回 IReactionResult 列表。

registerReactionHandler(IReactionHandler handler): 注册自定义反应处理器。

IReactionHandler: 自定义反应处理器的接口。

canHandleInternal(Player player, List<String> activeElements): 检查处理器是否能处理给定活跃元素的内部反应。

processInternalReaction(Player player, List<String> activeElements): 处理内部反应并返回 IReactionResult 列表。

canHandleInduced(Player attacker, LivingEntity target, String attackingElement): 检查处理器是否能处理给定情境下的诱发反应。

processInducedReaction(Player attacker, LivingEntity target, String attackingElement): 处理诱发反应并返回 IReactionResult 列表。

3. 事件
库提供了元素和反应相关的事件。

ElementAttributeEvent: 与元素属性相关的事件。

ElementRegisteredEvent: 当元素被注册时触发。

ElementUnregisteredEvent: 当元素被取消注册时触发。

ElementValueChangedEvent: 当实体上的元素值改变时触发。

ElementReactionEvent: 与反应相关的事件。

Pre: 在反应处理前触发，可以取消。

Post: 在反应处理后触发。