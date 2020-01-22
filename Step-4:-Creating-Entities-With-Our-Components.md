Now we will create three new entities: one with the `SayComponent`, one with the `DisplayComponent`, and one with both. First, the `SayEntity` will contain the following code:

```JSON
{
    "parent": "TutorialEntitySystem:SampleEntity",
    
    "Say": {
        "message": "Hello from SayEntity!"
    }
}
```

The `parent` field makes this entity inherit all of the components from `SampleEntity`, giving it the correct model and collision data. The `Say` field represents a `SayComponent`. When a `SayEntity` is created in game, it will be given a `SayComponent`