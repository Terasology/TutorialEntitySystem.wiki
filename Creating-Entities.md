Entities are created using prefabs. These are files with the `.prefab` extension found in the `assets/prefabs` folder of each module. Note that all prefabs don't necessarily represent entities; some are used just to store data.

## File format

Prefabs use the JSON file format with the addition of comments using `//` or `/*`+`*/` just like in Java. The file consists of a root object with a separate object for each component. Each component's name is its class's name with the `Component` at the end removed.

```JSON
"Display": {
    "num": 5
}
```

This example contains a single `DisplayComponent` with a numerical field named `num`.

Each component contains its own information, described in [[Creating Components]]. The types convert from Java to JSON as follows:

| Java                                   | JSON             |
|----------------------------------------|------------------|
| double, float, int, long, byte, short  | number           |
| boolean                                | boolean          |
| String                                 | string           |
| Enum                                   | string           |
| Map<String, T>                         | object           |
| List&lt;T>, Set&lt;T>                  | array of T       |
| EntityRef                              | string           |
| BlockFamily                            | string           |
| Color4f                                | array of numbers |
| Vector2i, Vector2f, Vector3i, Vector3f | array of numbers |
| Quat4f                                 | array of numbers |
| Texture                                | string           |
| Prefab                                 | string           |
| MappedContainer                        | object           |

Prefabs can also have a `parent` field, which defines another prefab which components should be inherited from. This can be used in cases where many entities have the same set of components to avoid typing them several times.

## Related Pages
* [[Block Entities]]
* [[Items]]