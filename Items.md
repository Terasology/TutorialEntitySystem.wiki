Items are also considered entities in Terasology. They are defined using prefabs just like other entities. There are 3 important fields to add to define items. Items can have components other than these as well.

## Parent

The parent of most items should be `engine:iconItem`. This can be done with the following line:

```JSON
"parent": "engine:iconItem"
```

This should be the first item in the file to make it clear that this is an item.

## DisplayNameComponent

Although not strictly necessary, the `DisplayNameComponent` gives the item a legible name for the player. The important field here is the `name`, although you can provide a `description` as well. This is what the component would look like:

```JSON
"DisplayName": {
    "name": "Item Name",
    "description": "(Optional) The description for this item"
}
```

## ItemComponent

The `ItemComponent` is what really makes this an item. It has several fields, but two are important: `name` and `icon`. The `name` should be the same one defined in the `DisplayNameComponent`, and `icon` can be either an atlas image or a texture. Here is an example:

```JSON
"Item": {
    "name": "Item Name",
    "icon": "module:atlas#name"
}
```

## Related Pages
* [[Creating Entities]]