MineFantasy 2 Unofficial provides to modpack creators, server administrators and map makers capability to customize crafting recipes and some mod feature's trough using ZenScript scripting language provided by [MineTweaker mod.](http://minetweaker3.powerofbytes.com/wiki/Main_Page)


***
_Note: We are strongly recommended to use [CraftTweaker mod](https://minecraft.curseforge.com/projects/crafttweaker) instead abandoned original MineTweaker mod._

***

### Quern tweaker

    import mods.minefantasy.Quern;
    Quern.addRecipe(<minecraft:sand>, <minecraft:glass>);
    Quern.addRecipe(<minecraft:planks>, <minecraft:log>, 0);
    Quern.addRecipe(<minecraft:sand>, <minecraft:cobblestone>, 0, false);