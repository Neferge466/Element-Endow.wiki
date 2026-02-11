***

# ElementEndow Library - Developer Documentation (English)

ElementEndow is a Minecraft mod that adds elemental attributes and reaction systems. It has been refactored into a library mod, allowing other developers to easily create extensions or integrate the elemental system into their own mods.

## Configuration File

Add and modify elements in `config/element_endow_elements.properties`:

```
# Element Endow Configuration
# Add elements in format: modid:element_name
elements=
```

Added elements will automatically register corresponding Attributes, which can be queried in-game using the `/attribute` command. The mod automatically adds registered elemental attributes to players and all living entities.

***

# Core System Components

## 1. Element System (IElementSystem)
Core management system responsible for element registration, attribute management, and subsystem coordination.

## 2. Reaction System (IElementReactionSystem)
Handles instantaneous elemental reactions, including elemental interactions during attacks and defense.

## 3. Combination System (IElementCombinationSystem)
Manages persistent effects from elemental combinations, activating specific combinations based on an entity's current elemental state.

## 4. Mount System (IElementMountSystem)
Handles temporary elemental attachment effects, supporting basic mounts and advanced mounts (with stacking, scaling, and decay mechanisms).

***

# 📦 Datapack Field Details

## 1. Reaction Datapack (reactions)

**File Location**: `data/element_endow/reactions/*.json`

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

### Reaction Field Details

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `id` | String | ✓ | - | Unique reaction identifier |
| `elementA` | String | ✓ | - | First element ID participating in reaction |
| `elementB` | String | ✓ | - | Second element ID participating in reaction |
| `priority` | Integer |  | 0 | Priority, higher values processed first |
| `conditions` | Object |  | - | Trigger condition group |
| `conditions.attackerConditions` | Object |  | - | Conditions that attacker must satisfy |
| `conditions.targetConditions` | Object |  | - | Conditions that target must satisfy |
| `conditions.worldConditions` | Object |  | - | World environment conditions |
| `attackEntry` | Object |  | - | Effects triggered on attack |
| `defenseEntry` | Object |  | - | Effects triggered on defense |
| `mountData` | Object |  | - | Basic mount effect configuration |
| `advancedMountData` | Object |  | - | Advanced mount effect configuration |

### Effect Field Details

#### Attack/Defense Effects (attackEntry/defenseEntry)
| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `damageMultiplier` | Double | 1.0 | Damage multiplier |
| `defenseMultiplier` | Double | 1.0 | Defense multiplier |
| `extraDamage` | Double | 0.0 | Extra damage |
| `damageReduction` | Double | 0.0 | Damage reduction |
| `targetEffects` | Array | [] | Status effects applied to target |
| `selfEffects` | Array | [] | Status effects applied to self |
| `targetAttributeModifiers` | Array | [] | Attribute modifiers for target |
| `selfAttributeModifiers` | Array | [] | Attribute modifiers for self |

#### Basic Mount (mountData)
| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `elementId` | String | - | Mounted element ID |
| `amount` | Double | - | Amount of element to mount |
| `duration` | Integer | - | Duration in ticks |
| `probability` | Double | 1.0 | Trigger probability (0.0-1.0) |

#### Advanced Mount (advancedMountData)
| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `elementId` | String | - | Mounted element ID |
| `baseAmount` | Double | - | Base element amount |
| `baseDuration` | Integer | - | Base duration in ticks |
| `probability` | Double | 1.0 | Trigger probability |
| `stackBehavior` | String | "refresh" | Stacking behavior type |
| `maxStacks` | Integer | 1 | Maximum stacking layers |
| `scaling` | Object | - | Scaling configuration |
| `decay` | Object | - | Decay configuration |

#### Scaling Configuration (scaling)
| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `type` | String | "linear" | Scaling type (linear, exponential, logarithmic) |
| `factor` | Double | 1.0 | Scaling factor |
| `basedOn` | String | "stacks" | What to base scaling on (stacks, time, element_value) |

#### Decay Configuration (decay)
| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `type` | String | "none" | Decay type (none, linear, exponential) |
| `rate` | Double | 0.0 | Decay rate |
| `decayStart` | Integer | 0 | Decay start time (ticks after mount start) |

## 2. Combination Datapack (combinations)

**File Location**: `data/element_endow/combinations/*.json`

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

### Combination Field Details

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `id` | String | ✓ | - | Unique combination identifier |
| `requiredElements` | Array |  | [] | List of elements that must be present |
| `forbiddenElements` | Array |  | [] | List of elements that must not be present |
| `minValues` | Object |  | {} | Minimum value requirements for elements |
| `conditions` | Object |  | - | Activation conditions |
| `attributeEffects` | Array |  | [] | Persistent attribute bonus effects |
| `statusEffects` | Array |  | [] | Persistent status effects |
| `attackTrigger` | Object |  | - | Effects triggered on attack |
| `defenseTrigger` | Object |  | - | Effects triggered on defense |

#### Attribute Effects (attributeEffects)
| Field | Type | Description |
|-------|------|-------------|
| `attribute` | String | Attribute ID (e.g., "minecraft:generic.attack_damage") |
| `value` | Double | Effect value |
| `operation` | String | Operation type (add, multiply_base, multiply_total) |

#### Status Effects (statusEffects)
| Field | Type | Description |
|-------|------|-------------|
| `effect` | String | Status effect ID |
| `duration` | Integer | Duration in ticks |
| `amplifier` | Integer | Effect level (0 = level 1) |
| `showParticles` | Boolean | Whether to show particle effects |

#### Trigger Effects (attackTrigger/defenseTrigger)
Contains the same fields as reaction effects, supporting:
- Damage/defense multipliers
- Extra damage/reduction
- Status effects
- Attribute modifiers
- Basic mounts (mountApplications)
- Advanced mounts (advancedMountApplications)

## 3. Entity Binding Datapack (entity_bindings)

**File Location**: `data/element_endow/entity_bindings/*.json`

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

### Entity Binding Field Details

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `entityType` | String | ✓ | - | Entity type ID |
| `elements` | Object | ✓ | - | Element initial value mapping |
| `persistent` | Boolean |  | true | Whether to persist (retain when entity respawns) |
| `priority` | Integer |  | 0 | Binding priority, higher values override lower ones |
| `conditions` | Object |  | - | Application conditions, empty means unconditional |

***

# Developer Interfaces and Methods

## 1. API Entry Point

```java
import com.element_endow.api.ElementSystemAPI;
import com.element_endow.api.IElementSystem;
import com.element_endow.api.IElementReactionSystem;
import com.element_endow.api.IElementCombinationSystem;
import com.element_endow.api.IElementMountSystem;

// Initialize system (must be called during mod initialization)
ElementSystemAPI.initialize(new ElementSystemImpl());

// Get system instances
IElementSystem elementSystem = ElementSystemAPI.getElementSystem();
IElementReactionSystem reactionSystem = ElementSystemAPI.getReactionSystem();
IElementCombinationSystem combinationSystem = ElementSystemAPI.getCombinationSystem();
IElementMountSystem mountSystem = ElementSystemAPI.getMountSystem();

// Reload all data (including datapack and runtime data)
ElementSystemAPI.reloadAllData();
```

## 2. Element System Interface (IElementSystem)

### Element Management
```java
// Register new element
elementSystem.registerElement("mymod:lightning", "Lightning", 0.0, 0.0, 1024.0);

// Disable/enable element
elementSystem.disableElement("mymod:lightning");
elementSystem.enableElement("mymod:lightning");

// Query registered elements
Collection<String> registeredElements = elementSystem.getRegisteredElements();
Collection<String> enabledElements = elementSystem.getEnabledElements();
boolean isRegistered = elementSystem.isElementRegistered("mymod:lightning");
boolean isManaged = elementSystem.isElementManaged("mymod:lightning");
```

### Entity Element Operations
```java
// Get/set element value
double value = elementSystem.getElementValue(entity, "mymod:lightning");
elementSystem.setElementValue(entity, "mymod:lightning", 25.0);

// Check if entity has element
boolean hasElement = elementSystem.hasElement(entity, "mymod:lightning");
```

### Attribute System
```java
// Get attribute instance
Optional<Attribute> attribute = elementSystem.getAttributeById("mymod:lightning");
Optional<Attribute> attribute2 = elementSystem.getElementAttribute("mymod:lightning");

// Get/set attribute value
double attrValue = elementSystem.getAttributeValue(entity, "mymod:lightning");
elementSystem.setAttributeBaseValue(entity, "mymod:lightning", 30.0);

// Apply attribute modifiers
AttributeModifier modifier = new AttributeModifier(
    UUID.randomUUID(), "custom_modifier", 10.0, AttributeModifier.Operation.ADDITION
);
// Permanent modifier
elementSystem.applyAttributeModifier(entity, "mymod:lightning", modifier);
// Timed modifier (lasts 200 ticks)
elementSystem.applyTimedAttributeModifier(entity, "mymod:lightning", modifier, 200);

// Remove modifier
elementSystem.removeAttributeModifier(entity, "mymod:lightning", modifier.getId());

// Check and remove expired modifiers
elementSystem.checkAndRemoveExpiredModifiers(entity);
```

### System Accessors
```java
// Get other system instances
IElementReactionSystem reactionSystem = elementSystem.getReactionSystem();
IElementCombinationSystem combinationSystem = elementSystem.getCombinationSystem();
IElementMountSystem mountSystem = elementSystem.getMountSystem();
```

## 3. Reaction System Interface (IElementReactionSystem)

```java
// Process attack reaction
ReactionResult attackResult = reactionSystem.processAttackReaction(attacker, target, baseDamage);

// Process defense reaction
ReactionResult defenseResult = reactionSystem.processDefenseReaction(attacker, defender, incomingDamage);

// Get reaction loader
ReactionLoader loader = reactionSystem.getReactionLoader();

// Reload reaction data
reactionSystem.reloadReactions();

// Runtime register/remove reactions
ReactionLoader.ElementReaction reaction = new ReactionLoader.ElementReaction();
reaction.id = "custom_reaction";
// ... configure reaction
reactionSystem.registerReaction(reaction);
reactionSystem.unregisterReaction("custom_reaction");

// Get runtime/datapack reactions
Collection<ReactionLoader.ElementReaction> runtimeReactions = reactionSystem.getRuntimeReactions();
Collection<ReactionLoader.ElementReaction> datapackReactions = reactionSystem.getDatapackReactions();
```

## 4. Combination System Interface (IElementCombinationSystem)

```java
// Check and apply combination effects (typically called in entity tick events)
combinationSystem.checkAndApplyCombinations(entity);

// Get currently active combinations for entity
Collection<String> activeCombinations = combinationSystem.getActiveCombinations(entity);

// Remove specific combination effects from entity
combinationSystem.removeCombinationEffects(entity, "fire_aura");

// Process attack/defense trigger effects
CombinationTriggerResult attackTrigger = combinationSystem.processAttackTrigger(attacker, target);
CombinationTriggerResult defenseTrigger = combinationSystem.processDefenseTrigger(attacker, defender);

// Reload combination data
combinationSystem.reloadCombinations();

// Runtime register/remove combinations
CombinationLoader.ElementCombination combination = new CombinationLoader.ElementCombination();
combination.id = "custom_combination";
// ... configure combination
combinationSystem.registerCombination(combination);
combinationSystem.unregisterCombination("custom_combination");
```

## 5. Mount System Interface (IElementMountSystem)

```java
// Basic mount
mountSystem.applyMount(target, "mymod:shock", 10.0, 100, 0.8, "refresh");

// Advanced mount
IElementMountSystem.AdvancedMountData advancedMount = new IElementMountSystem.AdvancedMountData(
    "mymod:shock", 15.0, 150
);
advancedMount.probability = 0.9;
advancedMount.stackBehavior = "add";
advancedMount.maxStacks = 3;

// Scaling configuration
IElementMountSystem.ScalingData scaling = new IElementMountSystem.ScalingData();
scaling.type = "linear";
scaling.factor = 0.5;
scaling.basedOn = "stacks";
advancedMount.scaling = scaling;

// Decay configuration
IElementMountSystem.DecayData decay = new IElementMountSystem.DecayData();
decay.type = "linear";
decay.rate = 0.01;
decay.decayStart = 50;
advancedMount.decay = decay;

mountSystem.applyAdvancedMount(target, advancedMount);

// Remove mount
mountSystem.removeMount(entity, "mymod:shock");

// Query mount status
Map<String, IElementMountSystem.MountData> activeMounts = mountSystem.getActiveMounts(entity);
Map<String, IElementMountSystem.MountStackInfo> stackInfo = mountSystem.getMountStacks(entity);

// Timed update (call in server tick)
mountSystem.tick();
```

***

# Event Timing and Usage Methods

## Combat Event Handling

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
        
        // 1. Process elemental reactions
        ReactionResult attackReaction = reactionSystem.processAttackReaction(attacker, target, event.getAmount());
        ReactionResult defenseReaction = reactionSystem.processDefenseReaction(attacker, target, event.getAmount());
        
        // 2. Process combination trigger effects
        CombinationTriggerResult comboAttack = combinationSystem.processAttackTrigger(attacker, target);
        CombinationTriggerResult comboDefense = combinationSystem.processDefenseTrigger(attacker, target);
        
        // 3. Combine and apply all results
        ReactionResult combinedResult = combineResults(attackReaction, defenseReaction, comboAttack, comboDefense);
        
        // Apply damage adjustments
        float originalDamage = event.getAmount();
        float finalDamage = (float) ((originalDamage * combinedResult.damageMultiplier) + combinedResult.extraDamage);
        finalDamage = (float) Math.max(0, finalDamage - combinedResult.damageReduction);
        event.setAmount(finalDamage);
        
        // Apply status effects
        for (MobEffectInstance effect : combinedResult.targetEffects) {
            target.addEffect(effect);
        }
        for (MobEffectInstance effect : combinedResult.selfEffects) {
            attacker.addEffect(effect);
        }
        
        // Apply attribute modifiers
        for (ReactionResult.AttributeModifierApplication modifierApp : combinedResult.targetAttributeModifiers) {
            if (modifierApp.duration > 0) {
                elementSystem.applyTimedAttributeModifier(target, modifierApp.attributeId, 
                    modifierApp.modifier, modifierApp.duration);
            } else {
                elementSystem.applyAttributeModifier(target, modifierApp.attributeId, modifierApp.modifier);
            }
        }
        
        // Apply mount effects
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

## Periodic Combination Checks

```java
import net.minecraftforge.event.entity.living.LivingEvent;
import net.minecraftforge.eventbus.api.SubscribeEvent;

@SubscribeEvent
public static void onLivingUpdate(LivingEvent.LivingTickEvent event) {
    LivingEntity entity = event.getEntity();
    
    // Check combination status every 40 ticks (2 seconds)
    if (entity.tickCount % 40 == 0) {
        try {
            IElementCombinationSystem combinationSystem = ElementSystemAPI.getElementSystem().getCombinationSystem();
            combinationSystem.checkAndApplyCombinations(entity);
        } catch (Exception e) {
            // Error handling
        }
    }
    
    // Update mount system every tick
    try {
        IElementMountSystem mountSystem = ElementSystemAPI.getElementSystem().getMountSystem();
        mountSystem.tick();
    } catch (Exception e) {
        // Error handling
    }
}
```

## Entity Spawn Events

```java
import net.minecraftforge.event.entity.EntityJoinLevelEvent;
import net.minecraftforge.eventbus.api.SubscribeEvent;
import com.element_endow.event.EntitySpawnHandler;

@SubscribeEvent
public static void onEntityJoinLevel(EntityJoinLevelEvent event) {
    if (!(event.getEntity() instanceof LivingEntity livingEntity)) {
        return;
    }
    
    // Automatically apply entity bindings defined in datapacks
    EntitySpawnHandler.applyEntityElementBindings(livingEntity);
}
```

***

# Conditions and Environment Variables

## Supported Condition Types

| Condition Field | Type | Example | Description |
|-----------------|------|---------|-------------|
| `biome` | String or Array | `"minecraft:desert"` or `["minecraft:desert", "minecraft:badlands"]` | Biome condition |
| `dimension` | String or Array | `"minecraft:the_nether"` | Dimension condition |
| `weather` | String or Object | `"rain"` or `{"raining": true, "thundering": false}` | Weather condition |
| `time` | String or Object | `"day"` or `{"min": 12000, "max": 24000}` | Time condition |
| `moon_phase` | Integer or Object | `0` or `{"full_moon": true}` | Moon phase condition (0-7) |
| `health` | Object | `{"min": 10.0, "percentage": 0.5}` | Health condition |
| `difficulty` | String | `"hard"` | Difficulty condition |
| `elements` | Array | `[{"element": "fire", "min_value": 10.0}]` | Element value condition |
| `element_percentages` | Array | `[{"element": "fire", "min": 30.0, "max": 70.0}]` | Element percentage condition |

## Element Percentage Conditions

Element percentage conditions allow conditional checks based on an element's proportion of total elemental value:

```json
"element_percentages": [
  {
    "element": "element_endow:fire",
    "exact": 50.0,          // Exact percentage
    "allow_zero": false     // Whether element value of 0 is allowed
  },
  {
    "element": "element_endow:water",
    "min": 20.0,            // Minimum percentage
    "max": 40.0,            // Maximum percentage
    "allow_zero": true      // Allow element value of 0
  },
  {
    "element": "element_endow:air",
    "range": {              // Range representation
      "min": 10.0,
      "max": 30.0
    }
  }
]
```

## Stacking Behavior Types

| Type | Description |
|------|-------------|
| `refresh` | Refresh duration, effects don't stack |
| `add` | Stack effect values and durations |
| `independent` | Calculate each mount independently |
| `max` | Keep only the strongest effect |

## Scaling Types

| Type | Formula | Description |
|------|---------|-------------|
| `linear` | `baseAmount × (1 + factor × (stacks - 1))` | Linear scaling |
| `exponential` | `baseAmount × (1 + factor)^(stacks - 1)` | Exponential scaling |
| `logarithmic` | `baseAmount × (1 + factor × log(stacks))` | Logarithmic scaling |

## Decay Types

| Type | Formula | Description |
|------|---------|-------------|
| `none` | No decay | No decay |
| `linear` | `amount × max(0, 1 - rate × decayTime)` | Linear decay |
| `exponential` | `amount × exp(-rate × decayTime)` | Exponential decay |

***

# Debugging and Development Tools

## Debug Commands

| Command | Description |
|---------|-------------|
| `/elementdebug reload` | Reload all datapack data |
| `/elementdebug checkcombinations` | Check current player's combination status |
| `/elementdebug listcombinations` | List all loaded combinations |
| `/elementdebug forcecheck` | Force check and apply combination effects |

## Client Debug Interface

| Shortcut | Function |
|----------|----------|
| `ALT + E` | Toggle debug interface main screen |
| `R` | Open attribute screen |
| `ALT + I` | Open entity inspection screen |
| `ALT + T` | Open reaction screen |

### Debug Interface Features

1. **Main Screen**: Shows player's current element values, active combinations, and status effects
2. **Attribute Screen**: Displays all registered attributes and current values
3. **Entity Inspection**: Shows detailed information about the entity under cursor (elements, combinations, status effects, etc.)
4. **Reaction Screen**: Displays all loaded reactions and their effects

## Jade Integration

ElementEndow integrates with Jade (HWYLA) mod to display in entity hover tooltips:
- Currently active element values
- Active combination effects
- Current mount status

Enable/disable specific information display in Jade configuration.