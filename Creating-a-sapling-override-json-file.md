Both mega and single overrides follow the same format
### Json format
```
{
   "namespace:key_id" : "namespace:feature_id"
}
```
For multiple entries add commas between:
```
{
   "namespace:key_id" : "namespace:feature_id",
   "namespace:key_id" : "namespace:feature_id"
}
```
The key_id can be either a biome or a block. If it is a block it will check the block the sapling is on to determine the override. Blocks take precedent over biomes. 
### Finding biome id's
* If you are in the biome you want the id of, check the F3 debug menu. There is an entry labeled `Biome:`
* If you want to browse all biome id's in your game use the command `/locate biome ...`. The auto fill will show you all possible options as you type.
### Finding feature id's
* Use the command `/place feature ...` to show all currently registered features in the game. You can [create more](https://minecraft.fandom.com/wiki/Custom_feature) using datapacks
### Notes about override JSONs
* Biome tags do not currently work
* If you want to apply a default override to all biomes use the biome id of `treeplacer:all_biomes`
* If you have a file with both a default and biome specific override, it will attempt to locate a biome specific override before the default