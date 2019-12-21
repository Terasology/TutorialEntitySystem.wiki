Systems are Java classes with code triggered by [events](https://github.com/PAndaContron/TutorialEventsInteractions). Systems must extend the `org.terasology.entitySystem.systems.BaseComponentSystem` class and have the `@RegisterSystem` annotation.

There are far less restrictions on system classes than components. Although event handling methods must be public and cannot be static, private and/or static helper methods are allowed. Any types of variables are allowed, however, they should be used primarily for constants. Data should not be stored in variables in system classes because it does not get saved and because it violates the ECS. It's also very important to keep in mind that systems are internally instantiated, not used statically, so instance methods and variables are almost always used.

## Register Mode

The `@RegisterSystem` annotation can take an argument of the enum `RegisterMode`, which determines in what cases the system will be registered. There are four possible values:

|  `RegisterMode` |                                Usage                                |
|:---------------:|:-------------------------------------------------------------------:|
| `ALWAYS`        | System is always registered (default)                               |
| `AUTHORITY`     | System is only registered on the server or in single player         |
| `CLIENT`        | System is only registered on the client or in single player         |
| `REMOTE_CLIENT` | System is only registered on a remote client (not in single player) |

`RegisterMode.AUTHORITY` is typically used for server-side logic, which is the bulk of the logic in systems.

## Inherited methods

The `BaseComponentSystem` class defines several methods which can be overridden to perform actions at important points in the game. All of these methods are void and take no arguments.

* `initialise` - Called to initialize the system. Other systems may not necessarily be initialized yet, so avoid interacting with them. This method should be used only for initialization within this system.
* `preBegin` - Called after all systems are initialized but before the game is loaded.
* `postBegin` - Called after the game is loaded, right before the first frame.
* `preSave` - Called before the game is saved (potentially after shutdown).
* `postSave` - Called after the game is saved.
* `shutdown` - Called right before the game shuts down.

## Event handlers

The main way in which systems perform actions is in reaction to events. This is accomplished through methods which receive events, called handlers. In general, an event handler should have an event as its first parameter followed by an `EntityRef` for the entity sending the event, then a parameter for each component the entity sending the event must have in order to trigger the handler. Most importantly, in order to be recognized as an event handler, the method must be annotated with `@ReceiveEvent`. Event handlers should also have names starting with `on` followed by a verb or action (e.g., `onActivate`). This is not required for your code to work, but it is standard convention to do this. More information on events can be found [here](https://github.com/PAndaContron/TutorialEventsInteractions).

## The `@In` annotation

Often, one system needs to access the methods in another system in order to do things like place blocks, access entities, etc. However, since systems aren't used statically, simply calling the method with the name of the class won't work, nor will creating a new instance of the system. You need to obtain the actual instance of the system within the engine to use it.

This is where the `@In` annotation is useful. To use another compatible system, declare a non-static variable of the system's type and mark it with `@In`. This will automatically put a reference to the actual instance of that system in the variable when it is loaded. Note that this doesn't automatically work for all other systems; only certain designated systems can be filled in with `@In`. Some of these systems include `WorldProvider`, `BlockManager`, `BlockEntityRegistry`, and `EntityManager`, among others.

## Related Pages
* [[Using EntityRefs]]