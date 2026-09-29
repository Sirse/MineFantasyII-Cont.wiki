# MineTweaker (CraftTweaker) integration

Every MineFantasy station has a `mods.minefantasy.*` class. Scripts add, replace and remove recipes; `/mt reload`
rebuilds them from the mod's own recipes, so a reload never leaves stale changes behind.

Every code block below is loaded by the game tests (`GuideTest`) and must run without errors.

## Ids

- A recipe you add is `crafttweaker:<station>/<name>`, where `name` is the first argument.
- The mod's own recipes are `minefantasy2:<station>/...`, named after their input on one-input stations and after
  their result on the grids and the crucible, sometimes with a variant suffix. Take the exact id from `/mf recipes`:
  it lists the recipes a station considers for what it holds (look at it) or for the held item
  (`/mf recipes quern`), with ids, priorities and why each loses.
- `replace(id, ...)` keeps the recipe's place in the lookup; `remove(id)` and `removeByOutput(output, input?)` take
  recipes out. The optional last argument, `priority`, puts a recipe before others the same items fit.
- A recipe a station cannot honour is refused with an error in log: unknown research, a tier the
  station does not have, amounts or reuse where the station takes one item at a time.

## Materials

Metal and wooden parts keep their material in the tag `MF_CustomMaterials`: `main_metal` for the head, or for a part
made of one material (a bar, a plank), and `haft_wood` for the handle. Material names are lower case: `bronze`,
`iron`, `steel`, `oakwood`, `sprucewood`, `yewwood`, ... (`/mt mf materials` writes them all to the log).

An input written with `onlyWithTag` takes only that material; `withTag` on an input is no condition in CraftTweaker and
takes any. An output gets exactly the tag you give it with `withTag`.

## Anvil

`Anvil.addShaped(name, output, skill, research, hot, tool, hammerTier, anvilTier, time, grid, priority?)`, a grid of
up to 6 by 4; `addShapeless` takes a list instead of the grid.

- **hot**: the result comes out hot and must be quenched before use.
- A heated piece counts as the item it carries while it is hot enough to work: a bar in the grid below also takes a
  heated bar of the same metal.
- A hammer or anvil below the tier still works, only harder: a narrower window for good hits.

Swords of every metal with every wood, each needing a hammer and an anvil of the metal's tier:

```zenscript
import mods.minefantasy.Anvil;

val metals = ["bronze", "iron", "steel"] as string[];
val tiers = [1, 2, 3] as int[];
val woods = ["oakwood", "sprucewood", "yewwood"] as string[];

for i, metal in metals {
    val bar = <minefantasy2:custom_bar>.onlyWithTag({MF_CustomMaterials: {main_metal: metal}});
    for wood in woods {
        val plank = <minefantasy2:MF_Com_plank>.onlyWithTag({MF_CustomMaterials: {main_metal: wood}});
        Anvil.addShaped("sword_" + metal + "_" + wood,
            <minefantasy2:standard_sword>.withTag({MF_CustomMaterials: {main_metal: metal, haft_wood: wood}}),
            "artisanry", "craftWeapons", true, "hammer", tiers[i], tiers[i], 300,
            [[bar, bar, bar, plank]]);
    }
}
```

## Heat

`Forge.add(name, input, workable, unstable, ruined, priority?)` makes an item heatable in the forge. A temperature of
-1 takes the value from the stack's main material.

Iron bars that can be heated and forged back into an ingot, cold:

```zenscript
import mods.minefantasy.Forge;
import mods.minefantasy.Anvil;

Forge.add("iron_bars", <minecraft:iron_bars>, 600, 1000, 1400);
Anvil.addShapeless("ingot_from_bars", <minecraft:iron_ingot>, "artisanry", "", false, "hammer", 0, 0, 100,
    [<minecraft:iron_bars> * 4]);
```

## Carpenter's and kitchen benches

`CarpenterBench.addShaped(name, output, skill, research, sound, experience, tool, toolTier, benchTier, time, grid,
priority?)`, a grid of up to 4 by 4. `KitchenBench.addShaped(name, output, skill, research, sound, tool, time,
dirtyAmount, grid, priority?)` has no tiers; a dirty amount of 0 takes the bench's default. With the kitchen bench
disabled in the config, kitchen recipes go to the carpenter's bench.

Cut planks keeping the wood they were cut from, and a simple dish:

```zenscript
import mods.minefantasy.CarpenterBench;
import mods.minefantasy.KitchenBench;

for wood in ["oakwood", "birchwood", "refinedwood"] as string[] {
    CarpenterBench.addShapeless("cut_" + wood,
        <minefantasy2:MF_Com_plank_cut>.withTag({MF_CustomMaterials: {main_metal: wood}}) * 2,
        "construction", "", "dig.wood", 0.0, "knife", 0, 0, 20,
        [<minefantasy2:MF_Com_plank>.onlyWithTag({MF_CustomMaterials: {main_metal: wood}})]);
}

KitchenBench.addShaped("apple_mash", <minecraft:mushroom_stew>, "provisioning", "", "step.wood", "spoon", 40, 0,
    [[<minecraft:apple>, <minecraft:apple>], [<minecraft:bowl>, null]]);
```

## Smelting

- `Crucible.add(name, output, crucibleTier, ratio, ingredients, priority?)`. With `ratio` above 1 the alloy is also
  made from 2x, 3x... its ingredients, as far as the nine slots allow (`<name>_x2`, ...).
- `Bloomery.add(name, output, input, research?, priority?)`, one item per input.
- `BlastFurnace.add(name, output, input, priority?)`.
- `BigFurnace.add(name, output, input, furnaceTier?, priority?)`.
- `Fuel.addCarbon(item, uses)` makes an item carbon for the bloomery and the blast furnace.

```zenscript
import mods.minefantasy.Crucible;
import mods.minefantasy.Bloomery;
import mods.minefantasy.BigFurnace;
import mods.minefantasy.Fuel;

Crucible.add("rich_bronze", <minefantasy2:custom_bar>.withTag({MF_CustomMaterials: {main_metal: "bronze"}}) * 4, 1, 2,
    [<minefantasy2:custom_bar>.onlyWithTag({MF_CustomMaterials: {main_metal: "copper"}}) * 3,
     <minefantasy2:custom_bar>.onlyWithTag({MF_CustomMaterials: {main_metal: "tin"}})]);

Bloomery.add("iron_from_rails", <minefantasy2:custom_bar>.withTag({MF_CustomMaterials: {main_metal: "iron"}}),
    <minecraft:rail>, "smeltIron");

BigFurnace.add("glass_panes", <minecraft:glass_pane> * 4, <minecraft:sand>, 1);

Fuel.addCarbon(<minecraft:blaze_powder>, 4);
```

## Cooking, quern, tanning, paint oil

- `Cooking.add(name, output, input, minTemp, maxTemp, time, burnTime, oven, canBurn?, priority?)`. An oven recipe and
  a spit recipe for the same food do not compete. Above `maxTemp` a recipe that can burn turns the food into burnt
  food at once; left on the heat once cooked, it burns after `burnTime` above `minTemp`, by its burn stage
  `<id>_burnt`.
- `Quern.add(name, output, input, quernTier?, consumePot?, priority?)`.
- `TanningRack.add(name, output, input, time, toolTier?, tool?, priority?)`, a knife by default.
- `PaintOil.add(name, input, output, priority?)`; both are blocks.

```zenscript
import mods.minefantasy.Cooking;
import mods.minefantasy.Quern;
import mods.minefantasy.TanningRack;

Cooking.add("baked_potato_spit", <minecraft:baked_potato>, <minecraft:potato>, 100, 300, 20, 10, false, true);
Cooking.add("bread_oven", <minecraft:bread>, <minecraft:wheat> * 3, 150, 250, 60, 20, true, true);

Quern.add("bone_meal", <minecraft:dye:15> * 4, <minecraft:bone>, 0, false);

TanningRack.add("flesh_leather", <minecraft:leather>, <minecraft:rotten_flesh> * 4, 2.0, 0, "shears");
```

## Changing the mod's recipes

```zenscript
import mods.minefantasy.Anvil;
import mods.minefantasy.Cooking;
import mods.minefantasy.Salvage;
import mods.minefantasy.SpecialForging;

Anvil.remove("minefantasy2:anvil/minecraft.flint_and_steel.0");
Anvil.removeByOutput(<minecraft:bucket>);
Cooking.remove("minefantasy2:cooking/minefantasy2.mf2_food_generic_meat_chunk_uncooked.0");

Salvage.set(<minecraft:bucket>, [<minecraft:iron_ingot> * 2]);
SpecialForging.setOrnate(<minecraft:iron_ingot>, <minecraft:gold_ingot>);
```
