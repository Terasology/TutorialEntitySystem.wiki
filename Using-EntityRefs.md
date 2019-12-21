In Terasology, entities are represented in code through `EntityRef` objects. These objects can be used to check and set the properties of the entity and add, remove, or modify its components.

## Getting an `EntityRef`

`EntityRef`s are typically passed through events, but there are other ways to get them. Block entities are discussed in the [[Block Entities]] page. Some components also contain other `EntityRef`s to keep track of links between entities. If nothing else works, you can use the `EntityManager` class with an `@In` annotation (explained in [[Creating Systems]]). Its `getEntitiesWith` method takes any number of components and returns an `Iterable` of all entities with those components.

## Dealing with components

The main use for an `EntityRef` is to interact with its components, since the components are what defines an entity in ECS. There are many methods for this purpose:

* `hasComponent` - Takes a component class as a parameter and returns whether or not that component is present on the entity.
* `hasAnyComponents`/`hasAllComponents` - Both take lists of component classes as parameters; the former returns true if any of them are present, the latter if all of them are present.
* `getComponent` - Takes a component class and returns the component object if it is present, or null if it isn't.
* `iterateComponents` - Returns an `Iterable` with all of the components in this entity.
* `addOrSaveComponent` - Used to add new components or save modified components. If you get a component from the `EntityRef` and modify it, you _must_ call this method to save it.

## Events

All events are sent through `EntityRef`s. This is done using the `send` method, which takes any event as a parameter. More information on events can be found [here](https://github.com/PAndaContron/TutorialEventsInteractions).

## Null

`EntityRef`s don't use Java's `null` keyword. Rather, they use the special constant `EntityRef.NULL` to represent a null. This helps to prevent `NullPointerException`s which can be very common with Java's `null`. When using entities, always use `EntityRef.NULL` wherever you would normally use `null`, including in placeholder values and null checks.

## Related Pages
* [[Creating Systems]]