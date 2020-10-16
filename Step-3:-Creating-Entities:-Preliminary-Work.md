Although the `SayComponent` and `DisplayComponent` are the important parts of the entities we will make, we still need other components in order to make the entity appear in the world so that we can interact with it. First, we need a model and texture for it to use in game. Since modeling isn't the focus of this tutorial, we will copy some asset files from another module. The following files in the assets folder were copied directly from AdditionalRails:
* [materials/SampleEntity.mat](https://raw.githubusercontent.com/Terasology/TutorialEntitySystem/master/assets/materials/SampleEntity.mat)
* [mesh/SampleEntity.obj](https://raw.githubusercontent.com/Terasology/TutorialEntitySystem/master/assets/mesh/SampleEntity.obj)
* [mesh/bounds.obj](https://raw.githubusercontent.com/Terasology/TutorialEntitySystem/master/assets/mesh/bounds.obj)
* [textures/SampleEntity.png](https://raw.githubusercontent.com/Terasology/TutorialEntitySystem/master/assets/textures/SampleEntity.png)

These files provide the model, texture, and collision data for our entities.

Since all of our entities will use the same model, we will put all of that data into a "template" entity called `SampleEntity`. that we can inherit from in each individual entity so that we don't have to copy the same code everywhere. This will go in the assets/prefabs folder with the file name `SampleEntity.prefab`. Here is the code for this entity:

```JSON
{
    "Location": {
        "scale": 0.32
    },
    "Mesh": {
        "mesh": "TutorialEntitySystem:SampleEntity",
        "material": "TutorialEntitySystem:SampleEntity"
    },
    "HullShape": {
        "sourceMesh" : "TutorialEntitySystem:bounds"
    },
    "RigidBody": {
        "mass": 250,
        "collisionGroup": "engine:world",
        "collidesWith": [
            "engine:world",
            "engine:debris",
            "engine:character",
            "engine:default"
        ]
    },
    "Trigger": {
        "detectGroups": [
            "engine:world",
            "engine:debris",
            "engine:sensor",
            "engine:kinematic",
            "engine:default"
        ]
    }
}
```

These components give the entity its model and collision data. Next, we will create separate entities that inherit from this one to use our components.

Previous: [[Step 2: Creating the System]]

Next: [[Step 4: Creating Entities With Our Components]]