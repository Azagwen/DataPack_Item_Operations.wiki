# Datapack Item Operations Wiki

Welcome to the wiki, here you can find some informations on how the mod works and can be used to create your own item operations using Datapacks!

Some of the stuff explained here can also be observed in [the Example Datapack](https://github.com/Azagwen/DataPack_Item_Operations/tree/master/example_datapack).

## Datapack folder hierarchy

Datapack Item Operations adds a `dp_item_ops` folder to the `data` folder present in vanilla and datapacks, from there item operation JSONs are stored in another folder labelled `item_operations`

## JSON structures of Item Operations

For the time being, there is only one type of Item Operation, and that type is `dp_item_ops:block_top_block`.

`dp_item_ops:block_top_block` will look for the following arguments :

- [`data_type`](https://github.com/Azagwen/DataPack_Item_Operations/wiki#data_type) (obligatory)
- [`item_used` OR `tag_used`](https://github.com/Azagwen/DataPack_Item_Operations/wiki#item_used-and-tag_used) (obligatory, both can't be used at the same time)
- [`targets`](https://github.com/Azagwen/DataPack_Item_Operations/wiki#targets) (obligatory)

## `data_type`

`data_type` is what tells the decoder what type of data will be found in the file, for the time being, this parameter will always be set to `dp_item_ops:block_top_block`.
```json
"data_type": "dp_item_ops:block_top_block"
```

## `item_used` and `tag_used`

`item_used` and `tag_used` are JSON objects, they are formatted as follows
```json
"item_used": {
    "item": "item_identifier",
    "damage": 1,
    "decrement": 1
}
```
```json
"tag_used": {
    "tag": "tag_identifier",
    "damage": 1,
    "decrement": 1
}
```
`damage` and `decrement` are optional parameters, they will specify if the item should be damaged (in the case of a tool) or decremented on use.

## `targets`

`targets` is where the target blocks are specified, it is formatted as follows
```json
"targets": {
    "target_block_id": {
        "result": "result_block_id",
        "loot": "loot_item_id",
        "sound": "soundevent_id"
    },
    "other_target_block_id": {
        "result": "result_block_id",
        "sound": "soundevent_id"
    },
    "...": {
    }
}
```
Each target block has a `result` parameter which is obligatory, and two optional parameters labelled `loot` and `sound`.
- `result` specifies the block that will replace the `target` when the operation is executed
- `loot` specifies what item will be looted by the block when replaced (i.e roots for rooted dirt)
- `sound` specifies what sound event will be played when the operation is executed (i.e `minecraft:item.axe.strip` for logs)

