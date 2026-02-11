---

# ElementEndow KubeJS Integration Documentation (English)

This document provides a detailed guide on how to use the ElementEndow library's KubeJS integration to dynamically create elemental reactions, combinations, and mount effects in KubeJS scripts. With KubeJS, you can register, modify, or remove runtime data without writing Java code, greatly facilitating custom configuration for modpack developers.

---

## 📦 Requirements

- Minecraft 1.20.1
- KubeJS (Forge)
- ElementEndow (KubeJS integration built-in)

No additional configuration is needed; ElementEndow automatically registers the global `ElementEndow` binding when KubeJS starts.

---

## 🌐 Global API Object

In KubeJS scripts, all API methods are accessible via the global `ElementEndow` variable.

```javascript
// ElementEndow global object
ElementEndow.createCombination(id);          // Create a combination builder
ElementEndow.createReaction(id, elementA, elementB); // Create a reaction builder
ElementEndow.createAdvancedMountBuilder(elementId, baseAmount, baseDuration); // Create an advanced mount builder

ElementEndow.clearAllRuntimeData();          // Clear all runtime reactions and combinations
ElementEndow.reload();                      // Reload datapack data (runtime data preserved)

ElementEndow.getRuntimeCombinationCount();  // Get current runtime combination count
ElementEndow.getRuntimeReactionCount();     // Get current runtime reaction count
ElementEndow.getTotalCombinationCount();    // Get total combinations (datapack + runtime)
ElementEndow.getTotalReactionCount();       // Get total reactions (datapack + runtime)
```

---

## 🔧 Combination Builder

Used to dynamically create element combinations, supporting persistent effects, trigger effects, and mounts.

### 1. Basic Setup

```javascript
let combo = ElementEndow.createCombination("mymod:fire_aura")
    .requires("element_endow:fire", "element_endow:heat")   // Required elements
    .forbids("element_endow:water", "element_endow:ice")   // Forbidden elements
    .minValue("element_endow:fire", 20.0)                  // Minimum element value
    .minValue("element_endow:heat", 15.0);
```

### 2. Activation Conditions

Supports the same condition fields as datapacks.

```javascript
// Single condition
combo.conditions({
    dimension: "minecraft:the_nether",
    time: "day"
});

// Element percentage conditions
combo.elementPercentage("element_endow:fire", 40.0, 60.0, false);  // min, max, allowZero
combo.elementExactPercentage("element_endow:air", 30.0, true);
combo.elementDominance("element_endow:fire", 50.0);               // Dominant element (≥50%)
combo.elementMinor("element_endow:water", 20.0);                 // Minor element (≤20%)

// Batch percentage conditions
combo.elementPercentages({
    "element_endow:fire": { min: 40, max: 60 },
    "element_endow:lightning": { exact: 30 }
});

// Element balance condition (all specified elements' percentages within tolerance)
combo.elementBalance(["element_endow:fire", "element_endow:ice"], 5.0);
```

### 3. Persistent Effects

```javascript
// Attribute modifiers (persistent)
combo.addAttributeEffect("minecraft:generic.attack_damage", 3.0, "add");
combo.addAttributeEffect("minecraft:generic.attack_speed", 0.1, "multiply_total");

// Status effects (continuously applied)
combo.addStatusEffect("minecraft:fire_resistance", 100, 0);  // effect, duration, amplifier
```

### 4. Trigger Effects (Attack/Defense)

```javascript
// Attack trigger
combo.attackTrigger()
    .damageMultiplier(1.3)
    .extraDamage(3.0)
    .probability(0.7)
    .addTargetEffect("minecraft:wither", 80, 0)
    .addSelfEffect("minecraft:strength", 100, 1)
    .addTargetAttributeModifier("minecraft:generic.movement_speed", "multiply_total", -0.2, 200)
    .addMountApplication("element_endow:ember", 8.0, 120, 0.4);   // Basic mount

// Defense trigger
combo.defenseTrigger()
    .defenseMultiplier(0.7)
    .damageReduction(5.0)
    .probability(0.5)
    .addSelfEffect("minecraft:regeneration", 60, 1)
    .addAdvancedMountApplication(advancedMount);                 // Advanced mount (pre-built)
```

**Trigger Effect Supported Methods:**

| Method | Parameters | Description |
|--------|-----------|-------------|
| `damageMultiplier(mult)` | double | Damage multiplier |
| `defenseMultiplier(mult)` | double | Defense multiplier |
| `extraDamage(damage)` | double | Extra damage |
| `damageReduction(reduction)` | double | Damage reduction |
| `probability(prob)` | double (0-1) | Trigger probability |
| `addTargetEffect(effect, duration, amplifier)` | String, int, int | Apply status effect to target |
| `addSelfEffect(effect, duration, amplifier)` | String, int, int | Apply status effect to self |
| `addTargetAttributeModifier(attr, op, value, duration)` | String, String, double, int | Apply attribute modifier to target |
| `addSelfAttributeModifier(attr, op, value, duration)` | String, String, double, int | Apply attribute modifier to self |
| `addMountApplication(element, amount, duration, probability)` | String, double, int, double | Add basic mount |
| `addAdvancedMountApplication(advancedMount)` | AdvancedMountData | Add advanced mount |

### 5. Mount Effects (Directly Added to Trigger)

You can also directly add mounts to the combination's trigger list:

```javascript
// Attack trigger mounts
combo.addAttackMount("element_endow:ember", 8.0, 120, 0.4);
combo.addAttackAdvancedMount(advancedMount);

// Defense trigger mounts
combo.addDefenseMount("element_endow:water", 5.0, 100, 0.6);
combo.addDefenseAdvancedMount(advancedMount);
```

### 6. Register Combination

```javascript
let success = combo.register();
if (success) console.log("Combination registered successfully!");
```

---

## ⚡ Reaction Builder

Used to dynamically create elemental reactions, supporting attack/defense effects, mounts, and conditions.

### 1. Basic Setup

```javascript
let reaction = ElementEndow.createReaction("mymod:overcharge", "element_endow:lightning", "element_endow:fire")
    .priority(10);   // Priority (optional)
```

### 2. Attack/Defense Effects

```javascript
// Attack effects
reaction.attackMultiplier(1.5)
    .attackExtraDamage(5.0)
    .addAttackTargetEffect("minecraft:slowness", 100, 1)
    .addAttackSelfEffect("minecraft:speed", 200, 0);

// Defense effects
reaction.defenseMultiplier(0.8)
    .defenseReduction(3.0)
    .addDefenseTargetEffect("minecraft:weakness", 60, 0)
    .addDefenseSelfEffect("minecraft:resistance", 80, 0);
```

### 3. Mount Effects

```javascript
// Basic mount
reaction.withMount("element_endow:steam", 15.0, 300, 0.8);

// Advanced mount (pass a pre-built object)
let advMount = ElementEndow.createAdvancedMountBuilder("element_endow:plasma", 12.0, 180)
    .withProbability(0.6)
    .withStackBehavior("add")
    .withMaxStacks(3)
    .build();
reaction.withAdvancedMount(advMount);

// Shortcut (auto-create advanced mount)
reaction.withAdvancedMount("element_endow:shock", 10.0, 200);
reaction.withAdvancedMount("element_endow:shock", 10.0, 200, 0.9, "add", 5); // Full parameters
```

### 4. Reaction Conditions

Supports conditions for attacker and target.

```javascript
// Attacker element percentage conditions
reaction.attackerElementPercentage("element_endow:fire", 50.0, 100.0);
reaction.attackerElementDominance("element_endow:fire", 60.0);   // Dominant
reaction.attackerElementMinor("element_endow:water", 30.0);      // Minor

// Target element percentage conditions
reaction.targetElementPercentage("element_endow:water", 20.0, 80.0);
reaction.targetElementMinor("element_endow:ice", 10.0);

// Attacker element balance condition
reaction.attackerElementBalance(["element_endow:fire", "element_endow:lightning"], 5.0);
```

You can also manually construct a `conditions` object (same structure as datapacks), but the builder currently provides dedicated methods for percentage conditions.

### 5. Register Reaction

```javascript
let success = reaction.register();
```

---

## 🧱 Advanced Mount Builder

Used to create complex advanced mount configurations, which can be built independently and then used in reactions or combinations.

```javascript
let advMount = ElementEndow.createAdvancedMountBuilder("mymod:plasma", 12.0, 180)
    .withProbability(0.7)                     // Trigger probability
    .withStackBehavior("add")                // Stacking behavior
    .withMaxStacks(5)                       // Maximum stacks
    .withScaling("linear", 0.5, "stacks")   // Scaling type, factor, based-on property
    .withDecay("exponential", 0.02, 100)    // Decay type, rate, start time
    .build();                               // Generate AdvancedMountData object
```

**Method Descriptions:**

| Method | Parameters | Default | Description |
|--------|-----------|---------|-------------|
| `withProbability(prob)` | double | 1.0 | Trigger probability |
| `withStackBehavior(behavior)` | String | "refresh" | Stacking behavior (refresh/add/independent/max) |
| `withMaxStacks(max)` | int | 1 | Maximum stack count |
| `withScaling(type, factor, basedOn)` | String, double, String | null | Scaling configuration |
| `withDecay(type, rate, decayStart)` | String, double, int | null | Decay configuration |
| `build()` | - | - | Returns `IElementMountSystem.AdvancedMountData` object |

**Scaling Types (type):** `"linear"`, `"exponential"`, `"logarithmic"`  
**Based On (basedOn):** `"stacks"`, `"time"`, `"element_value"`  
**Decay Types (type):** `"none"`, `"linear"`, `"exponential"`

---

## 📋 Other API Methods

```javascript
// Clear all runtime data (combinations and reactions)
ElementEndow.clearAllRuntimeData();

// Reload datapack data (runtime data preserved)
ElementEndow.reload();

// Get runtime combination/reaction count
let runtimeCombos = ElementEndow.getRuntimeCombinationCount();
let runtimeReactions = ElementEndow.getRuntimeReactionCount();

// Get total counts (datapack + runtime)
let totalCombos = ElementEndow.getTotalCombinationCount();
let totalReactions = ElementEndow.getTotalReactionCount();
```

---

## 🧪 Complete Example Script

A full KubeJS script example demonstrating the creation and registration of combinations, reactions, and advanced mounts.

```javascript
// element_endow_example.js (place in kubejs/server_scripts or startup_scripts)

// 1. Build an advanced mount object
let plasmaMount = ElementEndow.createAdvancedMountBuilder("mymod:plasma", 15.0, 200)
    .withProbability(0.8)
    .withStackBehavior("add")
    .withMaxStacks(4)
    .withScaling("linear", 0.4, "stacks")
    .withDecay("linear", 0.01, 50)
    .build();

// 2. Create combination "Elemental Fury"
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

// 3. Create reaction "Overcharge"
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

console.log("ElementEndow KubeJS example script executed successfully!");
```

---

## ⚠️ Important Notes

1. **Runtime Data Lifecycle**: Combinations/reactions registered via KubeJS are valid only during the current game session. 
2. **Elements Must Be Registered**: When adding conditions, mounts, or reactions, the referenced element IDs must already be registered via configuration file or Java code; otherwise registration will fail.
3. **Condition Field Validity**: Condition keys must comply with datapack specifications. The builder methods encapsulate commonly used conditions; direct use is recommended.
4. **Advanced Mount Objects Are Reusable**: An `AdvancedMountData` instance can be used in multiple reactions or combinations.
5. **Priority**: Reaction priority only determines the processing order within the same combat event; higher values are processed first.
