Components are defined by Java classes. In order to be a component, a class must have a name ending in `Component` (the rest of the name is used as the name of the component) and implement the interface `org.terasology.entitySystem.Component`. 

Components are subject to some restrictions:
1. Although components can technically hold methods, it is not recommended because it violates the boundaries of ECS. Components are for storing data, not executing code.
2. Components are allowed to create their own constructors; however, they must keep a default constructor (one with no parameters) for internal use by the entity system.