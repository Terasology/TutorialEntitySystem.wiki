Now we will create three new entities: one with the `SayComponent`, one with the `DisplayComponent`, and one with both. First, the `SayEntity` will contain the following code:

```JSON
{
    "parent": "TutorialEntitySystem:SampleEntity",
    
    "Say": {
        "message": "Hello from SayEntity!"
    }
}
```

The `parent` field makes this entity inherit all of the components from `SampleEntity`, giving it the correct model and collision data. The `Say` field represents a `SayComponent`. When a `SayEntity` is created in game, it will be given a `SayComponent` with the `message` value given in this prefab. The code for the `DisplayEntity` is similar:

```JSON
{
    "parent": "TutorialEntitySystem:SampleEntity",
    
    "Display": {
        "num": 5
    }
}
```

Just like the `SayEntity`, the `DisplayEntity` inherits model data from `SampleEntity` and contains a single component. Here, `Display` represents the `DisplayComponent` and its data will be used for that component when the entity is created.

Finally, we will also create an entity with both components called `BothEntity`. Here is the code for this entity:

```JSON
{
    "parent": "TutorialEntitySystem:SampleEntity",
    
    "Say": {
        "message": "Hello from BothEntity!"
    },
    "Display": {
        "num": 25
    }
}
```

The `BothEntity` still inherits from `SampleEntity`, but now contains both components. This means that it will exhibit the behavior of both of the other entities combined. However, it also has different data for each of the components' fields, so it will display a different number and print a different message to the console.

Once all of these entities are added, they can be tested in game. In game, you can open the console with `~` and spawn each entity with `spawnPrefab <entityName>`. Entities with the `SayComponent` should print their message to the in-game console and entities with the `DisplayComponent` should display their `num` when they are interacted with using `E`.

Previous: [[Step 3: Creating Entities: Preliminary Work]]