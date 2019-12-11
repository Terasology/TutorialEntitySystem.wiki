The Entity Component System (ECS) is a system that Terasology uses to govern in-game objects and their behaviors. The core idea of ECS is that each part of the system is responsible for a different thing. There are 3 core parts of ECS: Entities, Components, and Systems.

## Entities

Entities are the part of the model used to represent actual in-game objects. Virtually everything in Terasology is represented by an entity, including all blocks, players, creatures, items (in your inventory and in the physical world), and even some things that aren't physical objects. Entities themselves, however, do not actually directly contain any data or any code. Instead, entities contain components.

## Components

Components are the part of the model used to store data. Entities can indirectly store data through components. Components typically represent "attributes" or "behaviors" that a physical object has. For example, a block which can fall down might have a component called `GravityBlock` which contains data like the speed of the block falling. 