# CraftTweaker

Every station has a `mods.minefantasy.*` class. Scripts add, replace and remove recipes; `/mt reload` rebuilds
everything from the mod's own recipes, so nothing stale is left behind. A bad line is refused with the reason in the
log and changes nothing.

## Ids and commands

- Your recipe is `crafttweaker:<station>/<name>`, where `name` is the first argument.
- The mod's own are `minefantasy2:<station>/...`. `/mf recipes [station]` lists what a station (the one you look at,
  or for the held item) would use, with ids, priorities and why each one loses. `/mf zs` writes the held item as a
  script expression. `/mt mf materials` and `/mt mf skills` list the names.
- `replace(id, ...)` keeps a recipe's place; `remove(id)`, `removeByOutput(output)` and `removeAccepting(stack)` take
  recipes out. The optional count removes nothing when a different number matches: a guard against surprises.
- `priority` (optional, last) puts a recipe before others the same items fit.

## Materials

Tools, weapons, armour and parts carry their materials: a main one (head, blade, bar, plank) and for hafted items a
haft wood. `MF.stack` makes an item of materials, for outputs. `MF.input` accepts only those materials, for inputs:
`withTag` on an input restricts nothing in CraftTweaker.

```zenscript
import mods.minefantasy.MF;

val steelBar   = MF.input(<minefantasy2:custom_bar>, "steel");
val oakPlank   = MF.input(<minefantasy2:MF_Com_plank>, "oakwood");
val steelSword = MF.stack(<minefantasy2:standard_sword>, "steel", "oakwood");   // blade and haft
val anyHaft    = MF.input(<minefantasy2:standard_sword>, "steel");              // steel blade, any haft
val noHaft     = MF.inputNoHaft(<minefantasy2:standard_sword>, "steel");        // steel blade, no haft at all
```

## Anvil, carpenter's bench, kitchen bench

The builder names each part; `register()` checks the whole recipe at once and reports every problem.

- Anvil grid 6×4, benches 4×4. A pattern stays in the top left corner unmirrored; `anywhere()` lets it shift and
  mirror.
- `tool(type, tier)` and `stationTier(tier)`: a tool or anvil below the tier still works, with a narrower window for
  good hits.
- `time` is work, not ticks: each strike adds the tool's efficiency.
- `hot()`: the result comes out hot and must be quenched. A heated piece counts as the item it carries, so a bar in the
  pattern also takes a hot bar of the same metal.

Swords of every metal with every wood, each at its metal's tier:

```zenscript
import mods.minefantasy.Anvil;
import mods.minefantasy.MF;

val metals = ["bronze", "iron", "steel"] as string[];
val tiers  = [1, 2, 3] as int[];
val woods  = ["oakwood", "sprucewood", "yewwood"] as string[];

for i, metal in metals {
    for wood in woods {
        Anvil.shaped("sword_" + metal + "_" + wood, MF.stack(<minefantasy2:standard_sword>, metal, wood))
            .pattern(["II H"])
            .key("I", MF.input(<minefantasy2:custom_bar>, metal))
            .key("H", MF.input(<minefantasy2:MF_Com_plank>, wood))
            .tool("hammer", tiers[i]).stationTier(tiers[i])
            .skill("artisanry").research("craftWeapons")
            .time(300).hot()
            .register();
    }
}
```

Benches: experience, sound, kitchen dirt, a recipe that may sit anywhere and wins over the mod's own:

```zenscript
import mods.minefantasy.CarpenterBench;
import mods.minefantasy.KitchenBench;
import mods.minefantasy.MF;

for wood in ["oakwood", "birchwood", "refinedwood"] as string[] {
    CarpenterBench.shapeless("cut_" + wood, MF.stack(<minefantasy2:MF_Com_plank_cut>, wood) * 2)
        .ingredients([MF.input(<minefantasy2:MF_Com_plank>, wood)])
        .tool("knife", 0).time(20)
        .skill("construction").sound("dig.wood").experience(0.5)
        .register();
}

KitchenBench.shaped("apple_mash", <minecraft:mushroom_stew>)
    .pattern(["AA", "B "])
    .key("A", <minecraft:apple>)
    .key("B", <minecraft:bowl>)
    .tool("spoon", 0).time(40).dirt(5)
    .anywhere().priority(10)
    .register();
```

## Heat and special forging

`Forge.add(name, input, workable, unstable, ruined)`: temperatures for heating an item; -1 takes each from the item's
main material. A design or dragon's heat on the anvil turns a base result into another item, which also salvages like
the base.

```zenscript
import mods.minefantasy.Forge;
import mods.minefantasy.SpecialForging;

Forge.add("iron_bars", <minecraft:iron_bars>, 600, 1000, 1400);
// One material of a shared item needs a priority to be checked before the native profile
Forge.add("mithril_bar", mods.minefantasy.MF.input(<minefantasy2:custom_bar>, "mithril"), -1, -1, -1, 10);

SpecialForging.setOrnate(<minefantasy2:standard_waraxe>, <minefantasy2:ornate_waraxe>);
SpecialForging.set("ornate", <minecraft:iron_sword>, <minecraft:golden_sword>);
```

## Smelting

- `Crucible.add(name, output, tier, ratio, ingredients)`: with `ratio` 2 the alloy is also made from twice the
  ingredients for twice the result, and so on as far as the nine slots allow.
- `MF.carbon()` is any carbon the furnaces burn (coal counts as two).
- `Bloomery.add(name, output, input, research?)`, `BigFurnace.add(name, output, input, tier?)`,
  `BlastFurnace.add(name, output, input)`, `Fuel.addCarbon(item, uses)`.

```zenscript
import mods.minefantasy.Crucible;
import mods.minefantasy.Bloomery;
import mods.minefantasy.BigFurnace;
import mods.minefantasy.BlastFurnace;
import mods.minefantasy.Fuel;
import mods.minefantasy.MF;

Crucible.add("rich_bronze", MF.stack(<minefantasy2:custom_bar>, "bronze") * 4, 1, 2,
    [MF.input(<minefantasy2:custom_bar>, "copper") * 3, MF.input(<minefantasy2:custom_bar>, "tin")]);
Crucible.add("crucible_steel", MF.stack(<minefantasy2:custom_bar>, "steel"), 2, 1,
    [MF.input(<minefantasy2:custom_bar>, "iron") * 2, MF.carbon()]);

// The mod's own bloomery recipe for iron ore, giving two bars; its place in the lookup is kept
Bloomery.replace("minefantasy2:bloomery/minecraft.iron_ore", MF.stack(<minefantasy2:custom_bar>, "iron") * 2,
    <minecraft:iron_ore>);
Bloomery.add("iron_from_rails", MF.stack(<minefantasy2:custom_bar>, "iron"), <minecraft:rail>, "smeltIron");

BigFurnace.add("glass_panes", <minecraft:glass_pane> * 4, <minecraft:sand>, 1);
BlastFurnace.add("steel_from_block", MF.stack(<minefantasy2:custom_bar>, "steel") * 9, <minecraft:iron_block>);
Fuel.addCarbon(<minecraft:blaze_powder>, 4);
```

## Cooking, quern, tanning

`Cooking.add(name, output, input, minTemp, maxTemp, time, burnTime, oven, canBurn?)`. An oven and a spit recipe for the
same food do not compete. Above `maxTemp` food that can burn turns burnt at once; left on the heat once cooked, it
burns after `burnTime`.

```zenscript
import mods.minefantasy.Cooking;
import mods.minefantasy.Quern;
import mods.minefantasy.TanningRack;

Cooking.add("potato_spit", <minecraft:baked_potato>, <minecraft:potato>, 100, 300, 20, 10, false, true);
Cooking.add("bread_oven", <minecraft:bread>, <minecraft:wheat> * 3, 150, 250, 60, 20, true, true);

Quern.replace("minefantasy2:quern/minecraft.wheat", <minefantasy2:MF_Com_flour> * 2, <minecraft:wheat>);
Quern.add("bone_meal", <minecraft:dye:15> * 4, <minecraft:bone>, 0, false);

TanningRack.add("flesh_leather", <minecraft:leather>, <minecraft:rotten_flesh> * 4, 2.0, 0, "shears");
```

## Removing and salvage

```zenscript
import mods.minefantasy.Anvil;
import mods.minefantasy.Cooking;
import mods.minefantasy.Salvage;

Anvil.remove("minefantasy2:anvil/minefantasy2.mf_blastheater.0");
Anvil.removeByOutput(<minecraft:bucket>, 1);          // fails, changing nothing, unless exactly one matches
Cooking.removeAccepting(<minefantasy2:MF2_food_horse_raw>);

Salvage.set(<minecraft:bucket>, [<minecraft:iron_ingot> * 2]);
Salvage.removeByPart(<minecraft:diamond>);            // nothing salvages into diamonds
```

## Quenching and other mods' items

`Quench` sets what a trough fluid quenches as and how a metal answers: quality gained and crack chance in oil, water and
brine. `ItemTraits` gives other mods' items what MineFantasy reads off its own: armour weight and class, damage types,
and `crafter`, which makes an item count as a crafting tool of a type (hammer, knife, saw...), tier and efficiency.

```zenscript
import mods.minefantasy.Quench;
import mods.minefantasy.ItemTraits;

Quench.fluid("creosote", "oil");                          // oil, water, brine or none
Quench.metal("Bronze", 3, 0, 5, 2, 7, 4);
Quench.justCools("Copper");

ItemTraits.armour(<minecraft:golden_helmet>, "plate", 0.8, "medium");   // design, weight share, class
ItemTraits.wornArmour(<minecraft:chainmail_helmet>, 2.5, 1.0, "light"); // kg on the body, suit bulk
ItemTraits.damage(<minecraft:stick>, 0, 0, 1);                          // cutting, piercing, blunt
ItemTraits.crafter(<minecraft:blaze_rod>, "hammer", 3.0, 2);            // works as a tier 2 hammer
ItemTraits.hoe(<minecraft:bone>, 8.0);
```
