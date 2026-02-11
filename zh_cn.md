# ElementEndow 库 - 开发者文档（中文版）

ElementEndow 是一个为 Minecraft 添加元素属性和反应系统的模组。现已重构为库模组，允许其他开发者轻松创建扩展或将元素系统集成到自己的模组中。

## 配置文件

在 `config/element_endow_elements.properties` 文件中添加和修改元素：

```
# Element Endow Configuration
# Add elements in format: modid:element_name
elements=
```

添加的元素会自动注册对应的 Attribute，可以在游戏中使用 `/attribute` 指令查询。模组会自动为玩家和所有生物实体添加已注册的元素属性。

***

# 核心系统组成

## 1. 元素系统 (IElementSystem)
核心管理系统，负责元素注册、属性管理和子系统协调。

## 2. 反应系统 (IElementReactionSystem)
处理元素间的瞬时反应效果，包括攻击和防御时的元素交互。

## 3. 组合系统 (IElementCombinationSystem)
管理元素组合产生的持续效果，根据实体当前元素状态激活特定组合。

## 4. 挂载系统 (IElementMountSystem)
处理临时元素附着效果，支持普通挂载和高级挂载（含堆叠、缩放、衰减机制）。

***

# 📦 数据包字段详解

## 1. 反应数据包 (reactions)

**文件位置**: `data/element_endow/reactions/*.json`

```json
{
  "id": "fire_water_reaction",
  "elementA": "element_endow:fire",
  "elementB": "element_endow:water",
  "priority": 1,
  "conditions": {
    "attackerConditions": {
      "biome": "minecraft:desert",
      "elements": [
        {"element": "element_endow:fire", "min_value": 10.0}
      ],
      "element_percentages": [
        {"element": "element_endow:fire", "min": 50.0, "max": 100.0}
      ]
    },
    "targetConditions": {
      "health": {"max": 0.5},
      "element_percentages": [
        {"element": "element_endow:water", "min": 30.0, "max": 70.0}
      ]
    }
  },
  "attackEntry": {
    "damageMultiplier": 1.5,
    "extraDamage": 5.0,
    "targetEffects": [
      {
        "effect": "minecraft:slowness",
        "duration": 100,
        "amplifier": 1,
        "showParticles": true
      }
    ],
    "targetAttributeModifiers": [
      {
        "attribute": "minecraft:generic.movement_speed",
        "operation": "multiply_total",
        "value": -0.3,
        "name": "steam_slowdown",
        "uuid": "optional-uuid",
        "duration": 200
      }
    ]
  },
  "defenseEntry": {
    "defenseMultiplier": 0.8,
    "damageReduction": 3.0,
    "selfEffects": [
      {
        "effect": "minecraft:regeneration",
        "duration": 60,
        "amplifier": 0
      }
    ]
  },
  "mountData": {
    "elementId": "element_endow:steam",
    "amount": 15.0,
    "duration": 300,
    "probability": 0.8
  },
  "advancedMountData": {
    "elementId": "element_endow:superheated_steam",
    "baseAmount": 20.0,
    "baseDuration": 200,
    "probability": 0.6,
    "stackBehavior": "add",
    "maxStacks": 5,
    "scaling": {
      "type": "linear",
      "factor": 0.5,
      "basedOn": "stacks"
    },
    "decay": {
      "type": "exponential",
      "rate": 0.02,
      "decayStart": 100
    }
  }
}
```

### 反应字段详解

| 字段 | 类型 | 必填 | 默认值 | 描述 |
|------|------|------|--------|------|
| `id` | String | ✓ | - | 反应唯一标识符 |
| `elementA` | String | ✓ | - | 参与反应的第一个元素ID |
| `elementB` | String | ✓ | - | 参与反应的第二个元素ID |
| `priority` | Integer |  | 0 | 优先级，数值高的优先处理 |
| `conditions` | Object |  | - | 触发条件组 |
| `conditions.attackerConditions` | Object |  | - | 攻击者需要满足的条件 |
| `conditions.targetConditions` | Object |  | - | 目标需要满足的条件 |
| `conditions.worldConditions` | Object |  | - | 世界环境条件 |
| `attackEntry` | Object |  | - | 攻击时触发的效果 |
| `defenseEntry` | Object |  | - | 防御时触发的效果 |
| `mountData` | Object |  | - | 基础挂载效果配置 |
| `advancedMountData` | Object |  | - | 高级挂载效果配置 |

### 效果字段详解

#### 攻击/防御效果 (attackEntry/defenseEntry)
| 字段 | 类型 | 默认值 | 描述 |
|------|------|--------|------|
| `damageMultiplier` | Double | 1.0 | 伤害乘数 |
| `defenseMultiplier` | Double | 1.0 | 防御乘数 |
| `extraDamage` | Double | 0.0 | 额外伤害 |
| `damageReduction` | Double | 0.0 | 伤害减免 |
| `targetEffects` | Array | [] | 对目标施加的状态效果 |
| `selfEffects` | Array | [] | 对自身施加的状态效果 |
| `targetAttributeModifiers` | Array | [] | 对目标的属性修饰符 |
| `selfAttributeModifiers` | Array | [] | 对自身的属性修饰符 |

#### 基础挂载 (mountData)
| 字段 | 类型 | 默认值 | 描述 |
|------|------|--------|------|
| `elementId` | String | - | 挂载的元素ID |
| `amount` | Double | - | 挂载的元素量 |
| `duration` | Integer | - | 持续时间（tick） |
| `probability` | Double | 1.0 | 触发概率（0.0-1.0） |

#### 高级挂载 (advancedMountData)
| 字段 | 类型 | 默认值 | 描述 |
|------|------|--------|------|
| `elementId` | String | - | 挂载的元素ID |
| `baseAmount` | Double | - | 基础元素量 |
| `baseDuration` | Integer | - | 基础持续时间 |
| `probability` | Double | 1.0 | 触发概率 |
| `stackBehavior` | String | "refresh" | 堆叠行为类型 |
| `maxStacks` | Integer | 1 | 最大堆叠层数 |
| `scaling` | Object | - | 缩放配置 |
| `decay` | Object | - | 衰减配置 |

#### 缩放配置 (scaling)
| 字段 | 类型 | 默认值 | 描述 |
|------|------|--------|------|
| `type` | String | "linear" | 缩放类型（linear, exponential, logarithmic） |
| `factor` | Double | 1.0 | 缩放因子 |
| `basedOn` | String | "stacks" | 基于何种因素缩放（stacks, time, element_value） |

#### 衰减配置 (decay)
| 字段 | 类型 | 默认值 | 描述 |
|------|------|--------|------|
| `type` | String | "none" | 衰减类型（none, linear, exponential） |
| `rate` | Double | 0.0 | 衰减速率 |
| `decayStart` | Integer | 0 | 衰减开始时间（从挂载开始经过的tick数） |

## 2. 组合数据包 (combinations)

**文件位置**: `data/element_endow/combinations/*.json`

```json
{
  "id": "elemental_fury",
  "requiredElements": ["element_endow:fire", "element_endow:lightning"],
  "forbiddenElements": ["element_endow:water", "element_endow:earth"],
  "minValues": {
    "element_endow:fire": 25.0,
    "element_endow:lightning": 15.0
  },
  "conditions": {
    "dimension": "minecraft:the_nether",
    "time": "day",
    "element_percentages": [
      {"element": "element_endow:fire", "min": 40.0, "max": 60.0},
      {"element": "element_endow:lightning", "min": 20.0, "max": 40.0}
    ]
  },
  "attributeEffects": [
    {
      "attribute": "minecraft:generic.attack_damage",
      "value": 4.0,
      "operation": "add"
    },
    {
      "attribute": "minecraft:generic.attack_speed",
      "value": 0.1,
      "operation": "multiply_total"
    }
  ],
  "statusEffects": [
    {
      "effect": "minecraft:fire_resistance",
      "duration": 100,
      "amplifier": 0,
      "showParticles": true
    }
  ],
  "attackTrigger": {
    "damageMultiplier": 1.3,
    "extraDamage": 3.0,
    "probability": 0.7,
    "targetEffects": [
      {
        "effect": "minecraft:wither",
        "duration": 80,
        "amplifier": 0,
        "showParticles": false
      }
    ],
    "mountApplications": [
      {
        "elementId": "element_endow:ember",
        "amount": 8.0,
        "duration": 120,
        "probability": 0.4
      }
    ],
    "advancedMountApplications": [
      {
        "elementId": "element_endow:plasma",
        "baseAmount": 12.0,
        "baseDuration": 180,
        "probability": 0.3,
        "stackBehavior": "add",
        "maxStacks": 3
      }
    ]
  },
  "defenseTrigger": {
    "defenseMultiplier": 0.7,
    "damageReduction": 5.0,
    "probability": 0.5,
    "selfEffects": [
      {
        "effect": "minecraft:regeneration",
        "duration": 60,
        "amplifier": 1
      }
    ]
  }
}
```

### 组合字段详解

| 字段 | 类型 | 必填 | 默认值 | 描述 |
|------|------|------|--------|------|
| `id` | String | ✓ | - | 组合唯一标识符 |
| `requiredElements` | Array |  | [] | 必须拥有的元素列表 |
| `forbiddenElements` | Array |  | [] | 不能拥有的元素列表 |
| `minValues` | Object |  | {} | 元素最低值要求 |
| `conditions` | Object |  | - | 激活条件 |
| `attributeEffects` | Array |  | [] | 持续属性加成效果 |
| `statusEffects` | Array |  | [] | 持续状态效果 |
| `attackTrigger` | Object |  | - | 攻击时触发效果 |
| `defenseTrigger` | Object |  | - | 防御时触发效果 |

#### 属性效果 (attributeEffects)
| 字段 | 类型 | 描述 |
|------|------|------|
| `attribute` | String | 属性ID（如 "minecraft:generic.attack_damage"） |
| `value` | Double | 效果值 |
| `operation` | String | 操作类型（add, multiply_base, multiply_total） |

#### 状态效果 (statusEffects)
| 字段 | 类型 | 描述 |
|------|------|------|
| `effect` | String | 状态效果ID |
| `duration` | Integer | 持续时间（tick） |
| `amplifier` | Integer | 效果等级（0为1级） |
| `showParticles` | Boolean | 是否显示粒子效果 |

#### 触发效果 (attackTrigger/defenseTrigger)
包含与反应效果相同的字段，支持：
- 伤害/防御乘数
- 额外伤害/减免
- 状态效果
- 属性修饰符
- 普通挂载 (mountApplications)
- 高级挂载 (advancedMountApplications)

## 3. 生物绑定数据包 (entity_bindings)

**文件位置**: `data/element_endow/entity_bindings/*.json`

```json
{
  "entityType": "minecraft:blaze",
  "elements": {
    "element_endow:fire": 50.0,
    "element_endow:heat": 30.0,
    "element_endow:inferno": 10.0
  },
  "persistent": true,
  "priority": 10,
  "conditions": {
    "dimension": "minecraft:the_nether",
    "difficulty": "hard",
    "biome": "minecraft:nether_wastes"
  }
}
```

### 生物绑定字段详解

| 字段 | 类型 | 必填 | 默认值 | 描述 |
|------|------|------|--------|------|
| `entityType` | String | ✓ | - | 生物类型ID |
| `elements` | Object | ✓ | - | 元素初始值映射 |
| `persistent` | Boolean |  | true | 是否持久化（实体重新生成时保留） |
| `priority` | Integer |  | 0 | 绑定优先级，数值高的覆盖数值低的 |
| `conditions` | Object |  | - | 应用条件，为空表示无条件 |

***

# 开发者接口和方法

## 1. API入口点

```java
import com.element_endow.api.ElementSystemAPI;
import com.element_endow.api.IElementSystem;
import com.element_endow.api.IElementReactionSystem;
import com.element_endow.api.IElementCombinationSystem;
import com.element_endow.api.IElementMountSystem;

// 初始化系统（必须在模组初始化时调用）
ElementSystemAPI.initialize(new ElementSystemImpl());

// 获取各系统实例
IElementSystem elementSystem = ElementSystemAPI.getElementSystem();
IElementReactionSystem reactionSystem = ElementSystemAPI.getReactionSystem();
IElementCombinationSystem combinationSystem = ElementSystemAPI.getCombinationSystem();
IElementMountSystem mountSystem = ElementSystemAPI.getMountSystem();

// 重载所有数据（包括数据包和运行时数据）
ElementSystemAPI.reloadAllData();
```

## 2. 元素系统接口 (IElementSystem)

### 元素管理
```java
// 注册新元素
elementSystem.registerElement("mymod:lightning", "Lightning", 0.0, 0.0, 1024.0);

// 禁用/启用元素
elementSystem.disableElement("mymod:lightning");
elementSystem.enableElement("mymod:lightning");

// 查询已注册元素
Collection<String> registeredElements = elementSystem.getRegisteredElements();
Collection<String> enabledElements = elementSystem.getEnabledElements();
boolean isRegistered = elementSystem.isElementRegistered("mymod:lightning");
boolean isManaged = elementSystem.isElementManaged("mymod:lightning");
```

### 实体元素操作
```java
// 获取/设置元素值
double value = elementSystem.getElementValue(entity, "mymod:lightning");
elementSystem.setElementValue(entity, "mymod:lightning", 25.0);

// 检查实体是否拥有元素
boolean hasElement = elementSystem.hasElement(entity, "mymod:lightning");
```

### 属性系统
```java
// 获取属性实例
Optional<Attribute> attribute = elementSystem.getAttributeById("mymod:lightning");
Optional<Attribute> attribute2 = elementSystem.getElementAttribute("mymod:lightning");

// 获取/设置属性值
double attrValue = elementSystem.getAttributeValue(entity, "mymod:lightning");
elementSystem.setAttributeBaseValue(entity, "mymod:lightning", 30.0);

// 应用属性修饰符
AttributeModifier modifier = new AttributeModifier(
    UUID.randomUUID(), "custom_modifier", 10.0, AttributeModifier.Operation.ADDITION
);
// 永久修饰符
elementSystem.applyAttributeModifier(entity, "mymod:lightning", modifier);
// 时效修饰符（持续200ticks）
elementSystem.applyTimedAttributeModifier(entity, "mymod:lightning", modifier, 200);

// 移除修饰符
elementSystem.removeAttributeModifier(entity, "mymod:lightning", modifier.getId());

// 检查并移除过期修饰符
elementSystem.checkAndRemoveExpiredModifiers(entity);
```

### 系统访问器
```java
// 获取其他系统实例
IElementReactionSystem reactionSystem = elementSystem.getReactionSystem();
IElementCombinationSystem combinationSystem = elementSystem.getCombinationSystem();
IElementMountSystem mountSystem = elementSystem.getMountSystem();
```

## 3. 反应系统接口 (IElementReactionSystem)

```java
// 处理攻击反应
ReactionResult attackResult = reactionSystem.processAttackReaction(attacker, target, baseDamage);

// 处理防御反应
ReactionResult defenseResult = reactionSystem.processDefenseReaction(attacker, defender, incomingDamage);

// 获取反应加载器
ReactionLoader loader = reactionSystem.getReactionLoader();

// 重新加载反应数据
reactionSystem.reloadReactions();

// 运行时注册/移除反应
ReactionLoader.ElementReaction reaction = new ReactionLoader.ElementReaction();
reaction.id = "custom_reaction";
// ... 配置反应
reactionSystem.registerReaction(reaction);
reactionSystem.unregisterReaction("custom_reaction");

// 获取运行时/数据包反应
Collection<ReactionLoader.ElementReaction> runtimeReactions = reactionSystem.getRuntimeReactions();
Collection<ReactionLoader.ElementReaction> datapackReactions = reactionSystem.getDatapackReactions();
```

## 4. 组合系统接口 (IElementCombinationSystem)

```java
// 检查并应用组合效果（通常在实体tick事件中调用）
combinationSystem.checkAndApplyCombinations(entity);

// 获取实体当前激活的组合
Collection<String> activeCombinations = combinationSystem.getActiveCombinations(entity);

// 移除实体的特定组合效果
combinationSystem.removeCombinationEffects(entity, "fire_aura");

// 处理攻击/防御触发效果
CombinationTriggerResult attackTrigger = combinationSystem.processAttackTrigger(attacker, target);
CombinationTriggerResult defenseTrigger = combinationSystem.processDefenseTrigger(attacker, defender);

// 重新加载组合数据
combinationSystem.reloadCombinations();

// 运行时注册/移除组合
CombinationLoader.ElementCombination combination = new CombinationLoader.ElementCombination();
combination.id = "custom_combination";
// ... 配置组合
combinationSystem.registerCombination(combination);
combinationSystem.unregisterCombination("custom_combination");
```

## 5. 挂载系统接口 (IElementMountSystem)

```java
// 基础挂载
mountSystem.applyMount(target, "mymod:shock", 10.0, 100, 0.8, "refresh");

// 高级挂载
IElementMountSystem.AdvancedMountData advancedMount = new IElementMountSystem.AdvancedMountData(
    "mymod:shock", 15.0, 150
);
advancedMount.probability = 0.9;
advancedMount.stackBehavior = "add";
advancedMount.maxStacks = 3;

// 缩放配置
IElementMountSystem.ScalingData scaling = new IElementMountSystem.ScalingData();
scaling.type = "linear";
scaling.factor = 0.5;
scaling.basedOn = "stacks";
advancedMount.scaling = scaling;

// 衰减配置
IElementMountSystem.DecayData decay = new IElementMountSystem.DecayData();
decay.type = "linear";
decay.rate = 0.01;
decay.decayStart = 50;
advancedMount.decay = decay;

mountSystem.applyAdvancedMount(target, advancedMount);

// 移除挂载
mountSystem.removeMount(entity, "mymod:shock");

// 查询挂载状态
Map<String, IElementMountSystem.MountData> activeMounts = mountSystem.getActiveMounts(entity);
Map<String, IElementMountSystem.MountStackInfo> stackInfo = mountSystem.getMountStacks(entity);

// 定时更新（在服务器tick中调用）
mountSystem.tick();
```

***

# 事件时序和使用方法

## 战斗事件处理

```java
import net.minecraftforge.event.entity.living.LivingHurtEvent;
import net.minecraftforge.eventbus.api.SubscribeEvent;
import net.minecraftforge.fml.common.Mod;

@Mod.EventBusSubscriber(modid = "mymod", bus = Mod.EventBusSubscriber.Bus.FORGE)
public class CombatEventHandler {
    
    @SubscribeEvent
    public static void onLivingHurt(LivingHurtEvent event) {
        if (!(event.getSource().getEntity() instanceof LivingEntity attacker)) {
            return;
        }
        if (!(event.getEntity() instanceof LivingEntity target)) {
            return;
        }
        
        IElementSystem elementSystem = ElementSystemAPI.getElementSystem();
        IElementReactionSystem reactionSystem = elementSystem.getReactionSystem();
        IElementCombinationSystem combinationSystem = elementSystem.getCombinationSystem();
        IElementMountSystem mountSystem = elementSystem.getMountSystem();
        
        // 1. 处理元素反应
        ReactionResult attackReaction = reactionSystem.processAttackReaction(attacker, target, event.getAmount());
        ReactionResult defenseReaction = reactionSystem.processDefenseReaction(attacker, target, event.getAmount());
        
        // 2. 处理组合触发效果
        CombinationTriggerResult comboAttack = combinationSystem.processAttackTrigger(attacker, target);
        CombinationTriggerResult comboDefense = combinationSystem.processDefenseTrigger(attacker, target);
        
        // 3. 合并并应用所有结果
        ReactionResult combinedResult = combineResults(attackReaction, defenseReaction, comboAttack, comboDefense);
        
        // 应用伤害调整
        float originalDamage = event.getAmount();
        float finalDamage = (float) ((originalDamage * combinedResult.damageMultiplier) + combinedResult.extraDamage);
        finalDamage = (float) Math.max(0, finalDamage - combinedResult.damageReduction);
        event.setAmount(finalDamage);
        
        // 应用状态效果
        for (MobEffectInstance effect : combinedResult.targetEffects) {
            target.addEffect(effect);
        }
        for (MobEffectInstance effect : combinedResult.selfEffects) {
            attacker.addEffect(effect);
        }
        
        // 应用属性修饰符
        for (ReactionResult.AttributeModifierApplication modifierApp : combinedResult.targetAttributeModifiers) {
            if (modifierApp.duration > 0) {
                elementSystem.applyTimedAttributeModifier(target, modifierApp.attributeId, 
                    modifierApp.modifier, modifierApp.duration);
            } else {
                elementSystem.applyAttributeModifier(target, modifierApp.attributeId, modifierApp.modifier);
            }
        }
        
        // 应用挂载效果
        for (ReactionResult.MountApplication mount : combinedResult.mountApplications) {
            if (target.level().random.nextDouble() < mount.probability) {
                mountSystem.applyMount(target, mount.elementId, mount.amount, mount.duration, 
                    mount.probability, "refresh");
            }
        }
        
        for (IElementMountSystem.AdvancedMountData advancedMount : combinedResult.advancedMountApplications) {
            mountSystem.applyAdvancedMount(target, advancedMount);
        }
    }
    
    private static ReactionResult combineResults(ReactionResult... results) {
        ReactionResult combined = new ReactionResult();
        for (ReactionResult result : results) {
            combined.damageMultiplier *= result.damageMultiplier;
            combined.defenseMultiplier *= result.defenseMultiplier;
            combined.extraDamage += result.extraDamage;
            combined.damageReduction += result.damageReduction;
            combined.targetEffects.addAll(result.targetEffects);
            combined.selfEffects.addAll(result.selfEffects);
            combined.targetAttributeModifiers.addAll(result.targetAttributeModifiers);
            combined.selfAttributeModifiers.addAll(result.selfAttributeModifiers);
            combined.mountApplications.addAll(result.mountApplications);
            combined.advancedMountApplications.addAll(result.advancedMountApplications);
        }
        return combined;
    }
}
```

## 定期组合检查

```java
import net.minecraftforge.event.entity.living.LivingEvent;
import net.minecraftforge.eventbus.api.SubscribeEvent;

@SubscribeEvent
public static void onLivingUpdate(LivingEvent.LivingTickEvent event) {
    LivingEntity entity = event.getEntity();
    
    // 每40ticks（2秒）检查一次组合状态
    if (entity.tickCount % 40 == 0) {
        try {
            IElementCombinationSystem combinationSystem = ElementSystemAPI.getElementSystem().getCombinationSystem();
            combinationSystem.checkAndApplyCombinations(entity);
        } catch (Exception e) {
            // 错误处理
        }
    }
    
    // 每tick更新挂载系统
    try {
        IElementMountSystem mountSystem = ElementSystemAPI.getElementSystem().getMountSystem();
        mountSystem.tick();
    } catch (Exception e) {
        // 错误处理
    }
}
```

## 生物生成事件

```java
import net.minecraftforge.event.entity.EntityJoinLevelEvent;
import net.minecraftforge.eventbus.api.SubscribeEvent;
import com.element_endow.event.EntitySpawnHandler;

@SubscribeEvent
public static void onEntityJoinLevel(EntityJoinLevelEvent event) {
    if (!(event.getEntity() instanceof LivingEntity livingEntity)) {
        return;
    }
    
    // 自动应用数据包中定义的生物绑定
    EntitySpawnHandler.applyEntityElementBindings(livingEntity);
}
```

***

# 条件和环境变量

## 支持的条件类型

| 条件字段 | 类型 | 示例 | 描述 |
|----------|------|------|------|
| `biome` | String 或 Array | `"minecraft:desert"` 或 `["minecraft:desert", "minecraft:badlands"]` | 生物群系条件 |
| `dimension` | String 或 Array | `"minecraft:the_nether"` | 维度条件 |
| `weather` | String 或 Object | `"rain"` 或 `{"raining": true, "thundering": false}` | 天气条件 |
| `time` | String 或 Object | `"day"` 或 `{"min": 12000, "max": 24000}` | 时间条件 |
| `moon_phase` | Integer 或 Object | `0` 或 `{"full_moon": true}` | 月相条件（0-7） |
| `health` | Object | `{"min": 10.0, "percentage": 0.5}` | 生命值条件 |
| `difficulty` | String | `"hard"` | 难度条件 |
| `elements` | Array | `[{"element": "fire", "min_value": 10.0}]` | 元素值条件 |
| `element_percentages` | Array | `[{"element": "fire", "min": 30.0, "max": 70.0}]` | 元素百分比条件 |

## 元素百分比条件

元素百分比条件允许基于元素在总元素值中的占比进行条件判断：

```json
"element_percentages": [
  {
    "element": "element_endow:fire",
    "exact": 50.0,          // 精确百分比
    "allow_zero": false     // 是否允许元素值为0
  },
  {
    "element": "element_endow:water",
    "min": 20.0,            // 最小百分比
    "max": 40.0,            // 最大百分比
    "allow_zero": true      // 允许元素值为0
  },
  {
    "element": "element_endow:air",
    "range": {              // 范围表示法
      "min": 10.0,
      "max": 30.0
    }
  }
]
```

## 堆叠行为类型

| 类型 | 描述 |
|------|------|
| `refresh` | 刷新持续时间，不叠加效果 |
| `add` | 叠加效果值和持续时间 |
| `independent` | 独立计算每个挂载 |
| `max` | 只保留效果最强的挂载 |

## 缩放类型

| 类型 | 公式 | 描述 |
|------|------|------|
| `linear` | `baseAmount × (1 + factor × (stacks - 1))` | 线性缩放 |
| `exponential` | `baseAmount × (1 + factor)^(stacks - 1)` | 指数缩放 |
| `logarithmic` | `baseAmount × (1 + factor × log(stacks))` | 对数缩放 |

## 衰减类型

| 类型 | 公式 | 描述 |
|------|------|------|
| `none` | 无衰减 | 不衰减 |
| `linear` | `amount × max(0, 1 - rate × decayTime)` | 线性衰减 |
| `exponential` | `amount × exp(-rate × decayTime)` | 指数衰减 |

***

# 调试和开发工具

## 调试命令

| 命令 | 描述 |
|------|------|
| `/elementdebug reload` | 重载所有数据包数据 |
| `/elementdebug checkcombinations` | 检查当前玩家的组合状态 |
| `/elementdebug listcombinations` | 列出所有已加载的组合 |
| `/elementdebug forcecheck` | 强制检查并应用组合效果 |

## 客户端调试界面

| 快捷键 | 功能 |
|--------|------|
| `ALT + E` | 切换调试界面主屏幕 |
| `R` | 打开属性屏幕 |
| `ALT + I` | 打开实体检查屏幕 |
| `ALT + T` | 打开反应屏幕 |

### 调试界面功能

1. **主屏幕**: 显示玩家当前元素值、激活的组合和状态效果
2. **属性屏幕**: 显示所有已注册属性和当前值
3. **实体检查**: 显示鼠标指向实体的详细信息（元素、组合、状态效果等）
4. **反应屏幕**: 显示所有已加载的反应及其效果

## Jade集成

ElementEndow 集成了 Jade (HWYLA) 模组，在实体悬停提示中显示：
- 当前激活的元素值
- 激活的组合效果
- 当前挂载状态

可在 Jade 配置中启用/禁用特定信息的显示。