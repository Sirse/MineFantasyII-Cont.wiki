MineFantasy 2 Unofficial provides to modpack creators, server administrators and map makers capability to customize crafting recipes and some mod feature's trough using ZenScript scripting language provided by [MineTweaker mod.](http://minetweaker3.powerofbytes.com/wiki/Main_Page)


***
_Note: We are strongly recommended to use [CraftTweaker mod](https://minecraft.curseforge.com/projects/crafttweaker) instead abandoned original MineTweaker mod._

***

### Quern tweaker

Quern recipes can be added by addRecipe() method with two required and two optional arguments.
First two args are input and output itemstacks, second two args are required quern tier (integer value) and boolean which determines is are required clay pot in recipe.


    import mods.minefantasy.Quern;
    Quern.addRecipe(<minecraft:sand>, <minecraft:glass>);
    Quern.addRecipe(<minecraft:planks>, <minecraft:log>, 0);
    Quern.addRecipe(<minecraft:sand>, <minecraft:cobblestone>, 0, false);