Welcome to the Element-Endow wiki!
ElementEndow Lib - For Developers
ElementEndow is a Minecraft mod that adds elemental attributes and reactions to the game. Now it has been refactored into a library mod, allowing other developers to easily create add-ons or integrate elemental systems into their own mods.

Main Interfaces and Methods
1. Element System
The element system manages the registration of elements and the manipulation of element values on entities.

ElementSystemAPI: The main entry point for the element system.

getElementSystem(): Returns the instance of IElementSystem.

getReactionManager(): Returns the instance of IReactionManager.

IElementSystem: The core interface for the element system.

registerElement(String elementId, String displayName, double defaultValue, double minValue, double maxValue): Registers a new element. Returns true if successful.

getElementValue(LivingEntity entity, String elementId): Gets the value of the specified element on the entity.

setElementBaseValue(LivingEntity entity, String elementId, double value): Sets the base value of the element on the entity (clamped to min/max).

hasElementAttribute(LivingEntity entity, String elementId): Checks if the entity has the specified element attribute.

getRegisteredElements(): Returns a collection of all registered element IDs.

2. Reaction System
The reaction system handles the processing of internal and induced reactions.

IReactionManager: The core interface for the reaction system.

processInternalReaction(Player player, List<String> activeElements): Processes internal reactions for a player with the given active elements. Returns a list of IReactionResult.

processInducedReaction(Player attacker, LivingEntity target, String attackingElement): Processes induced reactions when an attacker with an element attacks a target. Returns a list of IReactionResult.

registerReactionHandler(IReactionHandler handler): Registers a custom reaction handler.

IReactionHandler: Interface for custom reaction handlers.

canHandleInternal(Player player, List<String> activeElements): Checks if the handler can process internal reactions for the given active elements.

processInternalReaction(Player player, List<String> activeElements): Processes internal reactions and returns a list of IReactionResult.

canHandleInduced(Player attacker, LivingEntity target, String attackingElement): Checks if the handler can process induced reactions for the given context.

processInducedReaction(Player attacker, LivingEntity target, String attackingElement): Processes induced reactions and returns a list of IReactionResult.

3. Events
The library provides events for element and reaction interactions.

ElementAttributeEvent: Events related to element attributes.

ElementRegisteredEvent: Fired when an element is registered.

ElementUnregisteredEvent: Fired when an element is unregistered.

ElementValueChangedEvent: Fired when an element value changes on an entity.

ElementReactionEvent: Events related to reactions.

Pre: Fired before a reaction is processed, can be canceled.

Post: Fired after a reaction is processed.