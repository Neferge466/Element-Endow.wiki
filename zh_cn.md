ElementEndow 库 - 开发者文档
ElementEndow 是一个为Minecraft添加元素属性和反应系统的模组。现在它已被重构为一个库模组，允许其他开发者轻松创建扩展或将元素系统集成到自己的模组中。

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