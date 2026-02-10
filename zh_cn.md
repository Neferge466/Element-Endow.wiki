ElementEndow 库 - 开发者文档
ElementEndow 是一个为Minecraft添加元素属性和反应系统的模组。现在它已被重构为一个库模组，允许其他开发者轻松创建扩展或将元素系统集成到自己的模组中。

可以在config/element_endow_elements.properties文件中自行添加和修改元素
```text
# Element Endow Configuration
# Add elements in format: modid:element_name
elements=
```
添加的元素会自动注册对应的 Attribute，在游戏中使用/attribute指令即可查询。

模组为玩家和livingentity实体自动添加上注册的元素attributes。可以随意对这些实体的相关attributes进行修改测试。

***


# 核心系统组成

## 元素系统 (IElementSystem)
核心管理系统，负责元素注册、属性管理和子系统协调。

## 反应系统 (IElementReactionSystem)
处理元素间的瞬时反应效果，包括攻击和防御时的元素交互。

## 组合系统 (IElementCombinationSystem)
管理元素组合产生的持续效果，根据实体当前元素状态激活特定组合。

## 挂载系统 (IElementMountSystem)
处理临时元素附着效果，支持普通挂载和高级挂载（含堆叠、缩放、衰减机制）。

---


---

# 📦 数据包字段详解

## 1. 反应数据包 (reactions)

**文件位置**: `data/element_endow/reactions/*.json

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

|字段 | 解析|
|:----:|:----:|
|  id  |   反应唯一标识符  |
|  elementA/elementB |   参与反应的两种元素ID  |
|  priority |   优先级，数值高的优先处理  |
|  conditions  |   触发条件  |
|  conditions.attackerConditions  |   攻击者条件  |
|  conditions.targetConditions  |   目标条件  |
|  conditions.worldConditions  |   世界条件  |
|  attackEntry/defenseEntry  |   攻击/防御效果  |
|  ...  |   伤害乘数、额外伤害、伤害减免|
|  ...  |   目标/自身状态效果  |
|  ...  |   属性修饰符应用  |
|  mountData  |   基础挂载效果  |
|  targetConditions  |   高级挂载效果  |


## 2. 组合数据包 (combinations)

**文件位置**: `data/element_endow/combinations/*.json


```json
{
  "id": "fire_aura",
  "requiredElements": ["element_endow:fire", "element_endow:heat"],
  "forbiddenElements": ["element_endow:water", "element_endow:ice"],
  "minValues": {
    "element_endow:fire": 20.0,
    "element_endow:heat": 15.0
  },
  "conditions": {
    "dimension": "minecraft:the_nether",
    "time": "day"
  },
  "attributeEffects": [
    {
      "attribute": "minecraft:generic.attack_damage",
      "value": 3.0,
      "operation": "add"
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
    "damageMultiplier": 1.2,
    "probability": 0.5,
    "targetEffects": [
      {
        "effect": "minecraft:fire",
        "duration": 60,
        "amplifier": 0
      }
    ],
    "mountApplications": [
      {
        "elementId": "element_endow:ember",
        "amount": 5.0,
        "duration": 100,
        "probability": 0.3
      }
    ]
  }
}
```

|字段 | 解析|
|:----:|:----:|
|  requiredElements  |   必须拥有的元素列表  |
|  forbiddenElements |   不能拥有的元素列表  |
|  minValues |   元素最低值要求  |
|  conditions  |   激活条件（同反应条件）  |
|  attributeEffects  |    持续属性加成  |
|  statusEffects  |   持续状态效果  |
|  attackTrigger/defenseTrigger |   触发效果  |



## 3. 生物绑定数据包 (entity_bindings)

**文件位置**: `data/element_endow/entity_bindings/*.json


```json
{
  {
  "entityType": "minecraft:blaze",
  "elements": {
    "element_endow:fire": 50.0,
    "element_endow:heat": 30.0
  },
  "persistent": true,
  "priority": 0,
  "conditions": {
    "dimension": "minecraft:the_nether",
    "difficulty": "hard"
  }
}
```

|字段 | 解析|
|:----:|:----:|
|  entityType  |   生物类型ID  |
|  elements |   元素初始值映射  |
|  persistent |   是否持久化  |
|  priority  |   绑定优先级  |
|  conditions  |    应用条件  |


***


# 开发者接口和方法


## 1. API入口点

```Java
// 初始化系统（必须在模组初始化时调用）
ElementSystemAPI.initialize(elementSystem);

// 获取各系统实例
IElementSystem elementSystem = ElementSystemAPI.getElementSystem();
IElementReactionSystem reactionSystem = ElementSystemAPI.getReactionSystem(); 
IElementCombinationSystem combinationSystem = ElementSystemAPI.getCombinationSystem();
IElementMountSystem mountSystem = ElementSystemAPI.getMountSystem();

// 重载数据
ElementSystemAPI.reloadAllData();

```

## 2. 元素系统接口
### 元素管理
```Java
// 注册新元素
elementSystem.registerElement("mymod:lightning", "Lightning", 0.0, 0.0, 100.0);

// 元素状态管理
elementSystem.disableElement("mymod:lightning");
elementSystem.enableElement("mymod:lightning");

// 查询元素
Collection<String> elements = elementSystem.getEnabledElements();
boolean isManaged = elementSystem.isElementManaged("mymod:lightning");
```
### 实体元素操作
```Java
// 设置/获取元素值
elementSystem.setElementValue(entity, "mymod:lightning", 25.0);
double value = elementSystem.getElementValue(entity, "mymod:lightning");
boolean hasElement = elementSystem.hasElement(entity, "mymod:lightning");
```
### 属性系统
```Java
// 属性操作
Optional<Attribute> attribute = elementSystem.getAttributeById("mymod:lightning");
double attrValue = elementSystem.getAttributeValue(entity, "mymod:lightning");

// 属性修饰符
AttributeModifier modifier = new AttributeModifier(
    UUID.randomUUID(), "custom_modifier", 10.0, AttributeModifier.Operation.ADDITION
);
elementSystem.applyTimedAttributeModifier(entity, "mymod:lightning", modifier, 200);
```


## 3. 反应系统接口
```Java
// 处理攻击/防御反应
ReactionResult attackResult = reactionSystem.processAttackReaction(attacker, target, baseDamage);
ReactionResult defenseResult = reactionSystem.processDefenseReaction(attacker, defender, incomingDamage);

// 获取反应加载器
ReactionLoader loader = reactionSystem.getReactionLoader();
```

## 4. 组合系统接口
```Java
// 组合管理
combinationSystem.checkAndApplyCombinations(entity);
Collection<String> activeCombos = combinationSystem.getActiveCombinations(entity);
combinationSystem.removeCombinationEffects(entity, "fire_aura");

// 触发效果处理
CombinationTriggerResult attackTrigger = combinationSystem.processAttackTrigger(attacker, target);
```

## 5. 挂载系统接口
```Java
// 基础挂载
mountSystem.applyMount(target, "mymod:shock", 10.0, 100, 0.8, "refresh");

// 高级挂载
IElementMountSystem.AdvancedMountData advancedMount = new IElementMountSystem.AdvancedMountData(
    "mymod:shock", 15.0, 150
);
advancedMount.probability = 0.9;
advancedMount.stackBehavior = "add";
mountSystem.applyAdvancedMount(target, advancedMount);

// 查询挂载状态
Map<String, MountData> activeMounts = mountSystem.getActiveMounts(entity);
Map<String, MountStackInfo> stackInfo = mountSystem.getMountStacks(entity);
```


# 事件时序和使用方法
## 战斗事件时序
```Java
// 在LivingHurtEvent中处理
@SubscribeEvent
public static void onLivingHurt(LivingHurtEvent event) {
    LivingEntity attacker = (LivingEntity) event.getSource().getEntity();
    LivingEntity target = (LivingEntity) event.getEntity();
    
    // 1. 处理元素反应
    ReactionResult attackReaction = reactionSystem.processAttackReaction(attacker, target, event.getAmount());
    ReactionResult defenseReaction = reactionSystem.processDefenseReaction(attacker, target, event.getAmount());
    
    // 2. 处理组合触发
    CombinationTriggerResult comboAttack = combinationSystem.processAttackTrigger(attacker, target);
    CombinationTriggerResult comboDefense = combinationSystem.processDefenseTrigger(attacker, target);
    
    // 3. 应用结果
    applyReactionResult(event, attackReaction, defenseReaction, comboAttack, comboDefense);
}
```

## 组合检查时序
```Java
// 每2秒检查一次组合状态
@SubscribeEvent  
public static void onLivingUpdate(LivingEvent.LivingTickEvent event) {
    if (event.getEntity().tickCount % 40 == 0) {
        combinationSystem.checkAndApplyCombinations(event.getEntity());
    }
}
```

## 生物生成事件
```Java
// 应用生物元素绑定
@SubscribeEvent
public static void onEntityJoinLevel(EntityJoinLevelEvent event) {
    if (event.getEntity() instanceof LivingEntity livingEntity) {
        // 自动应用数据包中定义的生物绑定
        EntitySpawnHandler.applyEntityElementBindings(livingEntity);
    }
}
```

# 工具类使用说明

## ElementHelper 工具类

### 快速元素绑定
```Java
// 为单个实体添加元素
ElementHelper.addElementToEntity(entity, "mymod:lightning", 30.0);

// 为生物类型添加默认绑定
ElementHelper.addElementToEntityType(EntityType.ZOMBIE, "mymod:lightning", 15.0);

// 批量添加多个元素
Map<String, Double> elements = new HashMap<>();
elements.put("mymod:lightning", 20.0);
elements.put("mymod:storm", 10.0);
ElementHelper.addElementsToEntityType(EntityType.SKELETON, elements);
```

### 条件绑定
```Java
// 带条件的生物绑定
Map<String, Object> conditions = new HashMap<>();
conditions.put("dimension", "minecraft:the_end");
conditions.put("time", "night");

ElementHelper.addElementToEntityType(
    EntityType.ENDERMAN, 
    "mymod:void", 
    25.0, 
    true, 
    1, 
    conditions
);
```

### 挂载效果工具
```Java
// 快速挂载
ElementHelper.applyMountEffect(target, "mymod:shock", 8.0, 80);

// 高级挂载构建器
IElementMountSystem.AdvancedMountData advancedMount = 
    ElementHelper.createAdvancedMount("mymod:chain_lightning", 12.0, 120)
        .withProbability(0.75)
        .withStackBehavior("add")
        .withMaxStacks(3)
        .build();

mountSystem.applyAdvancedMount(target, advancedMount);
```

### 批量操作
```Java
// 批量为多个实体添加元素
List<LivingEntity> entities = // 获取实体列表
ElementHelper.addElementToEntities(entities, "mymod:aura", 5.0);

// 查询绑定统计
EntityElementBindingLoader.RuntimeBindingStats stats = ElementHelper.getBindingStats();
```


## 条件和环境变量

### 支持的条件类型
|字段 | 解析|
|:----:|:----:|
|  biome  |   生物群系 ("minecraft:desert")  |
|  dimension |   维度 ("minecraft:the_nether")  |
|  weather |   天气 ("rain", "clear", "thunder")|
|  time  |时间 ("day", "night", 或范围 {"min": 12000, "max": 24000})|
|  moon_phase  |月相 (0-7 或 {"full_moon": true})|
|  health  |生命值 ({"min": 10.0}, {"percentage": 0.5})|
|  difficulty |难度 ("hard")|
|  elements |元素条件（最小值、最大值要求）|

### 堆叠行为类型
|字段 | 解析|
|:----:|:----:|
|  refresh  |   刷新持续时间，不叠加效果 |
|  add |   叠加效果值和持续时间 |
|  independent|   独立计算每个挂载|
|  max |只保留效果最强的挂载|


# 调试和开发工具

## 调试命令
```text
/elementdebug reload          # 重载所有数据
/elementdebug checkcombinations # 检查当前组合
/elementdebug listcombinations  # 列出所有组合
```

## 客户端调试界面
ALT+E: 切换调试界面

R: 属性屏幕

ALT+I: 实体检查

ALT+T: 反应屏幕
