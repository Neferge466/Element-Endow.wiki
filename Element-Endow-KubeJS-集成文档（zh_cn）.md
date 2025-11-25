# Element Endow KubeJS 集成文档

## 目录
- [概述](#概述)
- [事件系统](#事件系统)
- [构建器系统](#构建器系统)
- [条件系统](#条件系统)
- [API参考](#api参考)
- [示例脚本](#示例脚本)
- [实践](#实践)

## 概述

Element Endow KubeJS 集成提供了一个脚本接口，允许玩家通过KubeJS脚本自定义元素系统的行为。通过事件监听器和构建器模式，您可以创建复杂的元素效果、组合和反应。

### 主要特性
- **事件驱动**：响应游戏中的各种交互
- **构建器模式**：链式调用创建复杂效果
- **条件系统**：基于环境、实体状态的条件判断
- **类型安全**：编译时类型检查

## 事件系统

### ItemInteractionEventJS (物品交互事件)

**触发时机**：当玩家使用物品进行攻击、右键点击等交互时触发。

**事件变量**：
```javascript
event.player        // 玩家实体 (Player)
event.target        // 目标实体 (LivingEntity，可能为null)
event.item          // 使用的物品 (ItemStack)
event.interactionType // 交互类型 (ATTACK, USE_SELF, USE_TARGET等)
```

**交互类型**：
- `ATTACK` - 攻击实体
- `USE_SELF` - 对自己使用物品
- `USE_TARGET` - 对目标实体使用物品
- `RIGHT_CLICK` - 右键点击
- `LEFT_CLICK` - 左键点击
- `SNEAK_USE` - 潜行时使用

**方法**：
```javascript
// 应用元素效果到主要实体
event.applyEffect(elementEffectBuilder)

// 应用元素效果到目标实体
event.applyEffectToTarget(elementEffectBuilder)

// 应用挂载效果到目标实体
event.applyMountToTarget(mountEffectBuilder)

// 条件应用效果
event.applyEffectIf(elementEffectBuilder, condition)
event.applyEffectWithChance(elementEffectBuilder, probability)

// 取消事件
event.setCancelled(true)
```

### ElementCombinationEventJS (元素组合事件)

**触发时机**：当实体上的元素组合状态发生变化时触发。

**事件变量**：
```javascript
event.entity              // 实体 (LivingEntity)
event.combinationId       // 组合ID (String)
event.activeCombinations  // 激活的组合列表 (Collection<String>)
event.eventType           // 事件类型 (ACTIVATED, DEACTIVATED, UPDATED, TRIGGERED)
event.target              // 目标实体 (对于触发事件，可能为null)
```

**事件类型**：
- `ACTIVATED` - 组合激活
- `DEACTIVATED` - 组合失效
- `UPDATED` - 组合更新
- `TRIGGERED` - 组合触发

**方法**：
```javascript
// 检查组合状态
event.hasCombination(combinationId)
event.getActiveCombinationCount()

// 组合操作
event.applyCombination(combinationBuilder)
event.removeCombination(combinationId)
event.recheckCombinations()

// 条件执行
event.ifCombinationActive(combinationId, action)
event.ifCombinationCount(min, max, action)
```

### ElementReactionEventJS (元素反应事件)

**触发时机**：当元素之间发生反应时触发。

**事件变量**：
```javascript
event.entity        // 实体 (LivingEntity)
event.otherEntity   // 另一个实体 (LivingEntity)
event.reactionId    // 反应ID (String)
event.elementA      // 元素A (String)
event.elementB      // 元素B (String)
event.reactionResult // 反应结果 (ReactionResult)
event.baseDamage    // 基础伤害 (double)
```

**方法**：
```javascript
// 修改反应结果
event.modifyDamageMultiplier(multiplier)
event.modifyDefenseMultiplier(multiplier)
event.addExtraDamage(damage)
event.addDamageReduction(reduction)
event.setBaseDamage(damage)

// 自定义反应
event.applyCustomReaction(reactionBuilder)
event.preventDefault()

// 工具方法
event.getEstimatedDamage()
event.involvesElement(elementId)
```

### EntityElementEventJS (实体元素事件)

**触发时机**：当实体元素值发生变化时触发。

**事件变量**：
```javascript
event.entity        // 实体 (LivingEntity)
event.elementId     // 元素ID (String)
event.oldValue      // 旧值 (double)
event.newValue      // 新值 (double)
event.changeAmount  // 变化量 (double)
event.eventType     // 事件类型 (VALUE_CHANGED, ELEMENT_ADDED等)
```

**事件类型**：
- `VALUE_CHANGED` - 元素值变化
- `ELEMENT_ADDED` - 元素添加
- `ELEMENT_REMOVED` - 元素移除
- `THRESHOLD_REACHED` - 达到阈值

**方法**：
```javascript
// 元素值操作
event.setNewValue(value)
event.addValue(amount)
event.resetValue()
event.clampValue(min, max)

// 条件执行
event.ifValueIncreased(action)
event.ifValueDecreased(action)
event.ifAboveThreshold(threshold, action)
event.ifBelowThreshold(threshold, action)
event.ifChangeAmount(minChange, maxChange, action)
```

## 构建器系统

### ElementEffectBuilder (元素效果构建器)

用于直接修改实体的基础元素值。

**创建方式**：`ElementEndow.elementEffect()`

**方法**：
```javascript
// 基础操作
.set(elementId, value)        // 设置元素值
.add(elementId, amount)       // 增加元素值
.multiply(elementId, multiplier) // 乘以元素值
.reset(elementId)             // 重置元素值

// 高级操作
.modify(elementId, modifierFunction) // 自定义修改函数

// 配置
.withProbability(probability) // 应用概率
.withPreAction(action)        // 前置动作
.withPostAction(action)       // 后置动作
.withCondition(condition)     // 应用条件
```

### MountEffectBuilder (挂载效果构建器)

用于创建临时挂载效果，会自动清除。

**创建方式**：`ElementEndow.mountEffect()`

**方法**：
```javascript
// 基础配置
.element(elementId)           // 元素类型
.amount(amount)               // 效果量
.duration(ticks)              // 持续时间
.probability(probability)     // 触发概率
.stackBehavior(behavior)      // 堆叠行为
.maxStacks(maxStacks)         // 最大堆叠数

// 高级配置
.withScaling(type, factor, basedOn) // 缩放配置
.withDecay(type, rate, decayStart)  // 衰减配置

// 回调
.onApply(action)              // 应用时回调
.onExpire(action)             // 过期时回调
```

**堆叠行为**：
- `refresh` - 刷新持续时间
- `add` - 叠加效果量
- `independent` - 独立堆叠
- `max` - 取最大值

### CombinationBuilder (组合构建器)

用于创建元素组合配置。

**创建方式**：`ElementEndow.combination()`

**方法**：
```javascript
// 基础配置
.id(combinationId)            // 组合ID
.requires(elementIds...)      // 必需元素
.forbids(elementIds...)       // 禁止元素
.minValue(elementId, value)   // 最小元素值

// 条件配置
.condition(conditionType, value) // 通用条件
.biome(biomeIds...)           // 生物群系条件
.dimension(dimensionIds...)   // 维度条件
.weather(weather)             // 天气条件
.timeOfDay(time)              // 时间条件

// 效果配置
.addAttributeEffect(attribute, operation, value) // 属性效果
.addStatusEffect(effect, duration, amplifier)    // 状态效果
.addAttackTrigger(triggerEffect)                 // 攻击触发
.addDefenseTrigger(triggerEffect)                // 防御触发

// 回调配置
.onActivate(callback)         // 激活回调
.onDeactivate(callback)       // 失效回调

// 构建
.register()                   // 注册组合
```

### ReactionBuilder (反应构建器)

用于创建元素反应配置。

**创建方式**：`ElementEndow.reaction()`

**方法**：
```javascript
// 基础配置
.id(reactionId)               // 反应ID
.between(elementA, elementB)  // 反应元素
.priority(priority)           // 优先级

// 条件配置
.attackerCondition(conditionType, value) // 攻击者条件
.targetCondition(conditionType, value)    // 目标条件
.worldCondition(conditionType, value)     // 世界条件

// 效果配置
.attackEffect(reactionEntry)  // 攻击效果
.defenseEffect(reactionEntry) // 防御效果
.mountEffect(elementId, amount, duration) // 挂载效果
.advancedMount(mountData)     // 高级挂载

// 回调配置
.onTrigger(callback)          // 触发回调

// 构建
.register()                   // 注册反应
```

## 条件系统

### ConditionContext (条件上下文)

提供丰富的条件判断功能。

**创建方式**：`ElementEndow.conditionContext(entity)`

**实体条件方法**：
```javascript
// 生命值条件
.healthAbove(threshold)       // 生命值高于
.healthBelow(threshold)       // 生命值低于
.healthPercentageAbove(percentage) // 生命值百分比高于

// 元素条件
.hasElement(elementId)        // 拥有元素
.elementValueAbove(elementId, threshold) // 元素值高于
.elementValueBelow(elementId, threshold) // 元素值低于
.hasActiveCombination(combinationId) // 激活组合
```

**世界条件方法**：
```javascript
.isDay()                      // 是白天
.isNight()                    // 是夜晚
.isRaining()                  // 正在下雨
.isThundering()               // 正在雷雨
.inDimension(dimensionId)     // 在指定维度
.inBiome(biomeId)             // 在指定生物群系
```

**复合条件方法**：
```javascript
.and(conditions...)           // 与条件
.or(conditions...)            // 或条件
.not(condition)               // 非条件
```

**评估方法**：
```javascript
.evaluate(condition)          // 评估单个条件
.evaluateAll(conditions...)   // 评估所有条件
.evaluateAny(conditions...)   // 评估任一条件
```

## API参考

### 全局API

```javascript
// 构建器创建
ElementEndow.elementEffect()
ElementEndow.mountEffect()
ElementEndow.combination()
ElementEndow.reaction()
ElementEndow.triggerEffect()
ElementEndow.reactionEntry()

// 条件创建
ElementEndow.conditionContext(entity)
ElementEndow.healthAbove(threshold)
ElementEndow.healthBelow(threshold)
ElementEndow.hasElement(elementId)
ElementEndow.elementValueAbove(elementId, threshold)
ElementEndow.inDimension(dimensionId)
ElementEndow.inBiome(biomeId)
ElementEndow.isDay()
ElementEndow.isNight()

// 工具函数
ElementEndow.isElementRegistered(elementId)
ElementEndow.getElementValue(entity, elementId)
ElementEndow.setElementValue(entity, elementId, value)
ElementEndow.applyMount(target, elementId, amount, duration, probability)
```

## 示例脚本

### 基础武器效果
```javascript
// 钻石剑攻击附加火元素
ElementEndowEvents.itemInteraction(event => {
    if (event.isAttack() && event.itemMatches("minecraft:diamond_sword")) {
        event.applyEffectToTarget(
            ElementEndow.elementEffect()
                .add("element_endow:fire", 10)
                .withProbability(0.8)
        );
    }
});

// 木棍右键治疗并附加水元素
ElementEndowEvents.itemInteraction(event => {
    if (event.isUseSelf() && event.itemMatches("minecraft:stick")) {
        event.applyEffect(
            ElementEndow.elementEffect()
                .add("element_endow:water", 5)
                .withPreAction(entity => {
                    entity.heal(5.0);
                    entity.tell("你感受到了水元素的治愈力量!");
                })
        );
    }
});
```

### 高级挂载效果
```javascript
// 三叉戟攻击附加雷电挂载效果
ElementEndowEvents.itemInteraction(event => {
    if (event.isAttack() && event.itemMatches("minecraft:trident")) {
        event.applyMountToTarget(
            ElementEndow.mountEffect()
                .element("element_endow:lightning")
                .amount(5)
                .duration(200)
                .maxStacks(3)
                .stackBehavior("add")
                .withScaling("linear", 0.5, "stacks")
                .withDecay("linear", 0.01, 100)
                .onApply(target => {
                    target.level.explode(null, target.x, target.y, target.z, 1.0, false, Level.ExplosionInteraction.NONE);
                })
        );
    }
});
```

### 元素组合系统
```javascript
// 创建火焰护甲组合
ElementEndow.combination()
    .id("fire_armor")
    .requires("element_endow:fire")
    .forbids("element_endow:water", "element_endow:ice")
    .minValue("element_endow:fire", 15.0)
    .condition("dimension", "minecraft:the_nether")
    .addAttributeEffect("minecraft:generic.armor", "add", 5.0)
    .addStatusEffect("minecraft:fire_resistance", 6000, 0)
    .addAttackTrigger(
        ElementEndow.triggerEffect()
            .probability(0.3)
            .damageMultiplier(1.5)
            .addTargetEffect("minecraft:slowness", 100, 1)
    )
    .onActivate(entity => {
        entity.tell("火焰护甲已激活!");
    })
    .register();
```

### 元素反应系统
```javascript
// 创建火+水=蒸汽反应
ElementEndow.reaction()
    .id("fire_water_steam")
    .between("element_endow:fire", "element_endow:water")
    .priority(10)
    .attackEffect(
        ElementEndow.reactionEntry()
            .damageMultiplier(1.2)
            .addTargetEffect("minecraft:blindness", 60, 0)
            .addSelfEffect("minecraft:water_breathing", 100, 0)
    )
    .mountEffect("element_endow:steam", 8, 120)
    .onTrigger((attacker, target) => {
        attacker.level.explode(null, target.x, target.y, target.z, 2.0, false, Level.ExplosionInteraction.NONE);
    })
    .register();
```

### 条件系统应用
```javascript
// 条件化元素效果
ElementEndowEvents.itemInteraction(event => {
    if (event.isAttack() && event.itemMatches("minecraft:iron_sword")) {
        var condition = ElementEndow.conditionContext(event.target);
        
        // 只有目标生命值低于50%且在水域中才生效
        if (condition.and(
            c => c.healthPercentageAbove(50.0),
            c => c.inBiome("minecraft:river") || c.inBiome("minecraft:ocean")
        )) {
            event.applyEffectToTarget(
                ElementEndow.elementEffect()
                    .add("element_endow:water", 10)
                    .add("element_endow:ice", 5)
            );
        }
    }
});
```

### 复杂连锁反应
```javascript
// 元素连锁反应系统
ElementEndowEvents.elementReaction(event => {
    // 火+雷=超载反应
    if (event.involvesElement("element_endow:fire") && event.involvesElement("element_endow:lightning")) {
        event.modifyDamageMultiplier(2.0);
        event.addExtraDamage(8.0);
        
        // 连锁触发其他元素
        event.applyCustomReaction(
            ElementEndow.reaction()
                .between("element_endow:lightning", "element_endow:earth")
                .attackEffect(
                    ElementEndow.reactionEntry()
                        .addTargetEffect("minecraft:weakness", 100, 1)
                )
        );
    }
});
```

## 最佳实践

### 性能优化
1. **避免高频操作**：在tick事件中避免复杂计算
2. **条件提前返回**：使用条件判断尽早返回
3. **缓存计算结果**：重复使用的数据可以缓存

### 错误处理
```javascript
// 安全的元素操作
ElementEndowEvents.itemInteraction(event => {
    try {
        if (event.itemMatches("minecraft:diamond_sword")) {
            // 确保元素已注册
            if (ElementEndow.isElementRegistered("element_endow:fire")) {
                event.applyEffectToTarget(
                    ElementEndow.elementEffect().add("element_endow:fire", 10)
                );
            }
        }
    } catch (e) {
        console.error("元素效果应用失败: " + e);
    }
});
```

### 模块化设计
```javascript
// 武器效果模块
function createFireSwordEffect() {
    return ElementEndow.elementEffect()
        .add("element_endow:fire", 10)
        .withProbability(0.8)
        .withPostAction(entity => {
            entity.setSecondsOnFire(3);
        });
}

// 在事件中使用
ElementEndowEvents.itemInteraction(event => {
    if (event.isAttack() && event.itemMatches("minecraft:diamond_sword")) {
        event.applyEffectToTarget(createFireSwordEffect());
    }
});
```

---