# ElementEndow KubeJS 集成文档

本文档详细说明如何在 KubeJS 脚本中使用 ElementEndow 库模组提供的 API 动态创建元素反应、组合及挂载效果。通过 KubeJS，您可以在不编写 Java 代码的情况下，实时注册、修改或移除运行时数据。

---

## 📦 安装要求

- Minecraft 1.20.1 
- KubeJS （Forge）
- ElementEndow （已内置 KubeJS 集成）


---

## 🌐 全局 API 对象

在 KubeJS 脚本中，可通过 `ElementEndow` 全局变量访问所有 API 方法。

```javascript
// ElementEndow 全局对象
ElementEndow.createCombination(id);          // 创建组合构建器
ElementEndow.createReaction(id, elementA, elementB); // 创建反应构建器
ElementEndow.createAdvancedMountBuilder(elementId, baseAmount, baseDuration); // 创建高级挂载构建器

ElementEndow.clearAllRuntimeData();          // 清空所有运行时注册的反应和组合
ElementEndow.reload();                      // 重新加载数据包数据（保留运行时数据）

ElementEndow.getRuntimeCombinationCount();  // 获取当前运行时组合数量
ElementEndow.getRuntimeReactionCount();     // 获取当前运行时反应数量
ElementEndow.getTotalCombinationCount();    // 获取总组合数（数据包 + 运行时）
ElementEndow.getTotalReactionCount();       // 获取总反应数（数据包 + 运行时）
```

---

## 🔧 组合构建器 (CombinationBuilder)

用于动态创建元素组合，支持持续效果、触发效果及挂载。

### 1. 基础设置

```javascript
let combo = ElementEndow.createCombination("mymod:fire_aura")
    .requires("element_endow:fire", "element_endow:heat")   // 必需元素
    .forbids("element_endow:water", "element_endow:ice")   // 禁止元素
    .minValue("element_endow:fire", 20.0)                  // 元素最低值
    .minValue("element_endow:heat", 15.0);
```

### 2. 激活条件

支持与数据包相同的条件字段。

```javascript
// 单一条件
combo.conditions({
    dimension: "minecraft:the_nether",
    time: "day"
});

// 元素百分比条件
combo.elementPercentage("element_endow:fire", 40.0, 60.0, false);  // min, max, allowZero
combo.elementExactPercentage("element_endow:air", 30.0, true);
combo.elementDominance("element_endow:fire", 50.0);               // 主导元素（≥50%）
combo.elementMinor("element_endow:water", 20.0);                 // 次要元素（≤20%）

// 批量百分比条件
combo.elementPercentages({
    "element_endow:fire": { min: 40, max: 60 },
    "element_endow:lightning": { exact: 30 }
});

// 元素平衡条件（所有指定元素百分比差值在 tolerance 内）
combo.elementBalance(["element_endow:fire", "element_endow:ice"], 5.0);
```

### 3. 持续效果

```javascript
// 属性修饰符（持续存在）
combo.addAttributeEffect("minecraft:generic.attack_damage", 3.0, "add");
combo.addAttributeEffect("minecraft:generic.attack_speed", 0.1, "multiply_total");

// 状态效果（持续施加）
combo.addStatusEffect("minecraft:fire_resistance", 100, 0);  // effect, duration, amplifier
```

### 4. 触发效果（攻击/防御）

```javascript
// 攻击触发
combo.attackTrigger()
    .damageMultiplier(1.3)
    .extraDamage(3.0)
    .probability(0.7)
    .addTargetEffect("minecraft:wither", 80, 0)
    .addSelfEffect("minecraft:strength", 100, 1)
    .addTargetAttributeModifier("minecraft:generic.movement_speed", "multiply_total", -0.2, 200)
    .addMountApplication("element_endow:ember", 8.0, 120, 0.4);   // 普通挂载

// 防御触发
combo.defenseTrigger()
    .defenseMultiplier(0.7)
    .damageReduction(5.0)
    .probability(0.5)
    .addSelfEffect("minecraft:regeneration", 60, 1)
    .addAdvancedMountApplication(advancedMount);                 // 高级挂载（需预先构建）
```

**触发效果支持的方法：**

| 方法 | 参数 | 说明 |
|------|------|------|
| `damageMultiplier(mult)` | double | 伤害乘数 |
| `defenseMultiplier(mult)` | double | 防御乘数 |
| `extraDamage(damage)` | double | 额外伤害 |
| `damageReduction(reduction)` | double | 伤害减免 |
| `probability(prob)` | double (0-1) | 触发概率 |
| `addTargetEffect(effect, duration, amplifier)` | String, int, int | 对目标施加状态效果 |
| `addSelfEffect(effect, duration, amplifier)` | String, int, int | 对自身施加状态效果 |
| `addTargetAttributeModifier(attr, op, value, duration)` | String, String, double, int | 对目标施加属性修饰符 |
| `addSelfAttributeModifier(attr, op, value, duration)` | String, String, double, int | 对自身施加属性修饰符 |
| `addMountApplication(element, amount, duration, probability)` | String, double, int, double | 添加普通挂载 |
| `addAdvancedMountApplication(advancedMount)` | AdvancedMountData | 添加高级挂载 |

### 5. 挂载效果（直接添加至触发效果）

除了在触发器中添加，您也可以直接将挂载添加到组合的触发列表：

```javascript
// 攻击触发挂载
combo.addAttackMount("element_endow:ember", 8.0, 120, 0.4);
combo.addAttackAdvancedMount(advancedMount);

// 防御触发挂载
combo.addDefenseMount("element_endow:water", 5.0, 100, 0.6);
combo.addDefenseAdvancedMount(advancedMount);
```

### 6. 注册组合

```javascript
let success = combo.register();
if (success) console.log("组合注册成功！");
```

---

## ⚡ 反应构建器 (ReactionBuilder)

用于动态创建元素反应，支持攻击/防御效果、挂载及条件。

### 1. 基础设置

```javascript
let reaction = ElementEndow.createReaction("mymod:overcharge", "element_endow:lightning", "element_endow:fire")
    .priority(10);   // 优先级（可选）
```

### 2. 攻击/防御效果

```javascript
// 攻击效果
reaction.attackMultiplier(1.5)
    .attackExtraDamage(5.0)
    .addAttackTargetEffect("minecraft:slowness", 100, 1)
    .addAttackSelfEffect("minecraft:speed", 200, 0);

// 防御效果
reaction.defenseMultiplier(0.8)
    .defenseReduction(3.0)
    .addDefenseTargetEffect("minecraft:weakness", 60, 0)
    .addDefenseSelfEffect("minecraft:resistance", 80, 0);
```

### 3. 挂载效果

```javascript
// 普通挂载
reaction.withMount("element_endow:steam", 15.0, 300, 0.8);

// 高级挂载（直接传入构建好的对象）
let advMount = ElementEndow.createAdvancedMountBuilder("element_endow:plasma", 12.0, 180)
    .withProbability(0.6)
    .withStackBehavior("add")
    .withMaxStacks(3)
    .build();
reaction.withAdvancedMount(advMount);

// 快捷方式（自动创建高级挂载）
reaction.withAdvancedMount("element_endow:shock", 10.0, 200);
reaction.withAdvancedMount("element_endow:shock", 10.0, 200, 0.9, "add", 5); // 完整参数
```

### 4. 反应条件

支持为攻击者、目标添加条件。

```javascript
// 攻击者元素百分比条件
reaction.attackerElementPercentage("element_endow:fire", 50.0, 100.0);
reaction.attackerElementDominance("element_endow:fire", 60.0);   // 主导
reaction.attackerElementMinor("element_endow:water", 30.0);      // 次要

// 目标元素百分比条件
reaction.targetElementPercentage("element_endow:water", 20.0, 80.0);
reaction.targetElementMinor("element_endow:ice", 10.0);

// 攻击者元素平衡条件
reaction.attackerElementBalance(["element_endow:fire", "element_endow:lightning"], 5.0);
```

您也可以手动构造 `conditions` 对象（与数据包结构一致），但目前构建器未提供直接设置全部条件的方法，建议使用上述百分比专用方法。

### 5. 注册反应

```javascript
let success = reaction.register();
```

---

## 🧱 高级挂载构建器 (AdvancedMountBuilder)

用于创建复杂的高级挂载配置，可独立构建后用于反应或组合。

```javascript
let advMount = ElementEndow.createAdvancedMountBuilder("mymod:plasma", 12.0, 180)
    .withProbability(0.7)                     // 触发概率
    .withStackBehavior("add")                // 堆叠行为
    .withMaxStacks(5)                       // 最大堆叠层数
    .withScaling("linear", 0.5, "stacks")   // 缩放类型、因子、基于属性
    .withDecay("exponential", 0.02, 100)    // 衰减类型、速率、开始时间
    .build();                               // 生成 AdvancedMountData 对象
```

**方法说明：**

| 方法 | 参数 | 默认值 | 描述 |
|------|------|--------|------|
| `withProbability(prob)` | double | 1.0 | 触发概率 |
| `withStackBehavior(behavior)` | String | "refresh" | 堆叠行为（refresh/add/independent/max） |
| `withMaxStacks(max)` | int | 1 | 最大堆叠层数 |
| `withScaling(type, factor, basedOn)` | String, double, String | null | 缩放配置 |
| `withDecay(type, rate, decayStart)` | String, double, int | null | 衰减配置 |
| `build()` | - | - | 返回 `IElementMountSystem.AdvancedMountData` 对象 |

**缩放类型 (type):** `"linear"`, `"exponential"`, `"logarithmic"`  
**基于属性 (basedOn):** `"stacks"`, `"time"`, `"element_value"`  
**衰减类型 (type):** `"none"`, `"linear"`, `"exponential"`

---

## 📋 其他 API 方法

```javascript
// 清空所有运行时数据（组合和反应）
ElementEndow.clearAllRuntimeData();

// 重新加载数据包数据（保留运行时数据）
ElementEndow.reload();

// 获取运行时组合/反应数量
let runtimeCombos = ElementEndow.getRuntimeCombinationCount();
let runtimeReactions = ElementEndow.getRuntimeReactionCount();

// 获取总数量（数据包+运行时）
let totalCombos = ElementEndow.getTotalCombinationCount();
let totalReactions = ElementEndow.getTotalReactionCount();
```

---

## 🧪 完整示例脚本

以下是一个完整的 KubeJS 脚本示例，展示了组合、反应、高级挂载的创建与注册。

```javascript
// element_endow_example.js (放置于 kubejs/server_scripts 或 startup_scripts)

// 1. 构建高级挂载对象
let plasmaMount = ElementEndow.createAdvancedMountBuilder("mymod:plasma", 15.0, 200)
    .withProbability(0.8)
    .withStackBehavior("add")
    .withMaxStacks(4)
    .withScaling("linear", 0.4, "stacks")
    .withDecay("linear", 0.01, 50)
    .build();

// 2. 创建组合 "元素狂暴"
ElementEndow.createCombination("mymod:elemental_fury")
    .requires("element_endow:fire", "element_endow:lightning")
    .forbids("element_endow:water")
    .minValue("element_endow:fire", 25.0)
    .minValue("element_endow:lightning", 15.0)
    .conditions({
        dimension: "minecraft:the_nether",
        time: "day"
    })
    .elementPercentage("element_endow:fire", 40.0, 60.0, false)
    .addAttributeEffect("minecraft:generic.attack_damage", 4.0, "add")
    .addStatusEffect("minecraft:fire_resistance", 100, 0)
    .attackTrigger()
        .damageMultiplier(1.3)
        .extraDamage(3.0)
        .probability(0.7)
        .addTargetEffect("minecraft:wither", 80, 0)
        .addMountApplication("element_endow:ember", 8.0, 120, 0.4)
        .addAdvancedMountApplication(plasmaMount)
    .defenseTrigger()
        .defenseMultiplier(0.7)
        .damageReduction(5.0)
        .probability(0.5)
        .addSelfEffect("minecraft:regeneration", 60, 1)
    .register();

// 3. 创建反应 "过载"
ElementEndow.createReaction("mymod:overcharge", "element_endow:lightning", "element_endow:fire")
    .priority(5)
    .attackMultiplier(1.5)
    .attackExtraDamage(6.0)
    .addAttackTargetEffect("minecraft:slowness", 100, 2)
    .addAttackSelfEffect("minecraft:speed", 200, 1)
    .defenseMultiplier(0.7)
    .defenseReduction(4.0)
    .withAdvancedMount(plasmaMount)
    .attackerElementDominance("element_endow:lightning", 60.0)
    .targetElementMinor("element_endow:water", 30.0)
    .register();

console.log("ElementEndow KubeJS 示例脚本执行完毕！");
```

---

## ⚠️ 注意事项

1. **运行时数据生命周期**：通过 KubeJS 注册的组合/反应仅在游戏会话期间有效。
2. **元素必须已注册**：在添加条件、挂载或反应时，引用的元素 ID 必须已经通过配置文件或 Java 代码注册，否则注册将失败。
3. **条件字段有效性**：条件中的键名需与数据包规范一致，构建器方法已封装常用条件，直接使用即可。
4. **高级挂载对象可复用**：一个 `AdvancedMountData` 实例可同时用于多个反应或组合。
5. **优先级**：反应优先级仅在同一次战斗事件中决定处理顺序，数值越大越先处理。