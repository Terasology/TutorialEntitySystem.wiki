In Terasology, _everything_ is represented as an entity, including blocks. While blocks are not necessarily _only_ entities, every block has its own entity which can be used to store components. (These entities aren't always present since that would be bad for performance; they are created only when they need to be used.) This can be used to allow blocks to respond to events, such as being interacted with, placed, damaged, etc.

Block entities always have a `BlockComponent`. This component stores both a `Block` object for the block the entity represents, and a `Vector3i` with the block's location. Its presence can also be used to test whether or not an entity represents a block, which is very useful with events.

There are a few different ways to get the entity for a block. This is only necessary if its `EntityRef` wasn't passed through an event handler. The simplest way is to use the `BlockEntityRegistry`, added to systems using the `@In` annotation (explained in [[Creating Systems]]). Using the method `getExistingEntityAt` with a `Vector3i` location will return the entity which represents that block. While there are other ways as well, this is the simplest and all that is necessary for most situations.

## Related Pages
* [[Creating Entities]]
* [[Creating Systems]]