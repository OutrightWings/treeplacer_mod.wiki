Treeplacer's ability is completely reliant upon a [datapack](https://minecraft.fandom.com/wiki/Data_pack).

### Datapack Structure

`{datapack Folder Name}/data/{datapack namespace}/sapling_overrides/mega/{your files here for 2x2 saplings}`

`{datapack Folder Name}/data/{datapack namespace}/sapling_overrides/single/{your files here for single saplings}`

### Where to place user defined files
* First determine what sapling you want to override. Gather both its namespace and item id. Both of these show with advance tooltips(f3+h to toggle) in game as `namespace:item_id`

* Let's say we are creating a sapling override for Windswept's chestnut tree. In game it shows as `windswept:chestnut_sapling`.

* In either mega or single create a new directory as the namespace of the mod: in this case `windswept`.

* Then create a json file for each sapling id in that namespace you want an override for: in this case `chestnut_sapling.json`.

* The final path of this file is `{datapack Folder Name}/data/{datapack namespace}/sapling_overrides/mega/windswept/chestnut_sapling.json`

### Notes about datapacks
* You can have as many namespaces and saplings in those namespaces as you wish
* Minecraft saplings must be inside the minecraft namespace