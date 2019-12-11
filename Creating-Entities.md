Entities are created using prefabs. These are files with the `.prefab` extension found in the `assets/prefabs` folder of each module. Note that all prefabs don't necessarily represent entities; some are used just to store data.

# File format

Prefabs use the JSON file format with the addition of comments using `//` or `/*`+`*/` just like in Java. The file consists of a root object with a separate object for each component.

```JSON
{
    "TODO": "add example"
}
```

Each component contains its own information, described in [[Creating Components]].