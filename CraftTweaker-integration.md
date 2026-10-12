Every station has a `mods.minefantasy.*` class. Scripts add, replace and remove recipes; `/mt reload` rebuilds
everything from the mod's own recipes, so nothing stale is left behind. A bad line is refused with the reason in the
log and changes nothing.

## Ids and commands

- Your recipe is `crafttweaker:<station>/<name>`, where `name` is the first argument.
- The mod's own are `minefantasy2:<station>/...`. `/mf recipes [station]` lists what a station (the one you look at,
  or for the held item) would use, with ids, priorities and why each one loses. `/mf zs` writes the held item as a
  script expression. `/mt mf materials`, `/mt mf skills`, `/mt mf tools` and `/mt mf designs` list the names.
- `replace(id, ...)` keeps a recipe's place; `remove(id)`, `removeByOutput(output)` and `removeAccepting(stack)` take
  recipes out. The optional count removes nothing when a different number matches: a guard against surprises.
- `priority` (optional, last) puts a recipe before others the same items fit.

## Materials

Tools, weapons, armour and parts carry their materials: a main one (head, blade, bar, plank) and for hafted items a
haft wood. `MF.stack` makes an item of materials, for outputs. `MF.input` accepts only those materials, for inputs:
`withTag` on an input restricts nothing in CraftTweaker.

```zenscript
import mods.minefantasy.MF;

// MF.input(item, main, haft?)  MF.inputNoHaft(item, main)  MF.stack(item, main, haft?)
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
        // Anvil.shaped(name, output).pattern(rows).key(symbol, input).tool(type, tier).stationTier(tier)
        //     .skill(skill).research(id).time(work).hot().register()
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
    // CarpenterBench.shapeless(name, output).ingredients([inputs]).tool(type, tier).time(work)
    //     .skill(skill).sound(sound).experience(xp).register()
    CarpenterBench.shapeless("cut_" + wood, MF.stack(<minefantasy2:MF_Com_plank_cut>, wood) * 2)
        .ingredients([MF.input(<minefantasy2:MF_Com_plank>, wood)])
        .tool("knife", 0).time(20)
        .skill("construction").sound("dig.wood").experience(0.5)
        .register();
}

// KitchenBench.shaped(name, output).pattern(rows).key(symbol, input).tool(type, tier).time(work)
//     .dirt(amount).anywhere().priority(n).register()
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

// Forge.add(name, input, workable, unstable, ruined, priority?); -1 takes the material's value
Forge.add("iron_bars", <minecraft:iron_bars>, 600, 1000, 1400);
// One material of a shared item needs a priority to be checked before the native profile
Forge.add("mithril_bar", mods.minefantasy.MF.input(<minefantasy2:custom_bar>, "mithril"), -1, -1, -1, 10);

// SpecialForging.setOrnate(base, output)  setDragonforge(base, output)  set(design, base, output)
SpecialForging.setOrnate(<minefantasy2:standard_waraxe>, <minefantasy2:ornate_waraxe>);
SpecialForging.set("ornate", <minecraft:iron_sword>, <minecraft:golden_sword>);
```

## Smelting

- `Crucible.recipe(name, output, ingredients)` with `tier(n)` and `ratio(n)`: with ratio 2 the alloy is also made from
  twice the ingredients for twice the result, as far as the nine slots allow.
- `MF.carbon()` is any carbon the furnaces burn (coal counts as two).
// BigFurnace.add(name, output, input, tier?)
- `Bloomery.add(name, output, input, research?)`, `BigFurnace.add(name, output, input, tier?)`,
// BlastFurnace.add(name, output, input)
// Fuel.addCarbon(item, uses)
  `BlastFurnace.add(name, output, input)`, `Fuel.addCarbon(item, uses)`.
- `Fuel.addBlastFuel(item, ticks)` makes an item burn that many ticks in the blast furnace heater;
  `Fuel.removeBlastFuel(item)` takes one out, the mod's own included. Built in: coal dust 100, coal and charcoal 300,
  coke 600, a block of coal 2700. The latest script line for an item wins, and a reload undoes them.
- `Fuel.addFirepitFuel(item, ticks)` and `Fuel.removeFirepitFuel(item)` do the same for the firepit. Built in: a
  stick 300, a plank or cut plank 200, a pane 600; material planks and panes burn longer or shorter by their wood.
- `Fuel.addForgeFuel(item, units, temperature, lights?, refined?)` and `Fuel.removeForgeFuel(item)` change forge fuel.
  Forge fuel is counted in units, not ticks: a forge burns 0.2 units a tick at the default fuel use, so a fourth of the
  units is seconds of burning (coal is 900 units, nearly four minutes). The big furnace heater burns an eighth of the
  units as ticks, and a cogwork suit takes only refined fuel. A fuel that lights sets an unlit forge burning when added.
- A fuel in a container, as lava in a bucket, leaves the container in the blast furnace heater's fuel slot.

```zenscript
import mods.minefantasy.Crucible;
import mods.minefantasy.Bloomery;
import mods.minefantasy.BigFurnace;
import mods.minefantasy.BlastFurnace;
import mods.minefantasy.Fuel;
import mods.minefantasy.MF;

// Crucible.recipe(name, output, [ingredients]).tier(n).ratio(n).priority(n).register()
Crucible.recipe("rich_bronze", MF.stack(<minefantasy2:custom_bar>, "bronze") * 4,
    [MF.input(<minefantasy2:custom_bar>, "copper") * 3, MF.input(<minefantasy2:custom_bar>, "tin")])
    .tier(1).ratio(2).register();
Crucible.recipe("crucible_steel", MF.stack(<minefantasy2:custom_bar>, "steel"),
    [MF.input(<minefantasy2:custom_bar>, "iron") * 2, MF.carbon()])
    .tier(2).register();

// The mod's own bloomery recipe for iron ore, giving two bars; its place in the lookup is kept
// Bloomery.replace(id, output, input, research?)  Bloomery.add(name, output, input, research?)
Bloomery.replace("minefantasy2:bloomery/minecraft.iron_ore", MF.stack(<minefantasy2:custom_bar>, "iron") * 2,
    <minecraft:iron_ore>);
Bloomery.add("iron_from_rails", MF.stack(<minefantasy2:custom_bar>, "iron"), <minecraft:rail>, "smeltIron");

BigFurnace.add("glass_panes", <minecraft:glass_pane> * 4, <minecraft:sand>, 1);
BlastFurnace.add("steel_from_block", MF.stack(<minefantasy2:custom_bar>, "steel") * 9, <minecraft:iron_block>);
Fuel.addCarbon(<minecraft:blaze_powder>, 4);
// Fuel.addBlastFuel(item, ticks)  Fuel.removeBlastFuel(item)
Fuel.addBlastFuel(<minecraft:blaze_rod>, 1200);
Fuel.removeBlastFuel(<minefantasy2:MF_Com_coalDust>);
```

## Cooking, quern, tanning

- Cooking needs `heat(min, max)` and `time(ticks)`. Above `max` food burns at once; left on the heat once cooked, it
  burns after `burnsAfter(ticks)` (half the cooking time by default). `noBurn()` never burns, `oven()` needs an oven;
  an oven and a spit recipe for the same food do not compete.
- Quern: `tier(n)`, `consumePot()`. Tanning needs `time(work)`; `tool(type, tier)` is a knife by default.
- Instead of `register()`, `replace(id)` or `replaceAccepting(stack, count?)` swaps the mod's recipe in its place
  (exactly one by default). Cooking replaces its burn stage too.

```zenscript
import mods.minefantasy.Cooking;
import mods.minefantasy.Quern;
import mods.minefantasy.TanningRack;

// Cooking.recipe(name, output, input).heat(min, max).time(ticks).burnsAfter(ticks) | .noBurn()
//     .oven().priority(n).register() | .replace(id) | .replaceAccepting(stack, count?)
Cooking.recipe("potato_spit", <minecraft:baked_potato>, <minecraft:potato>)
    .heat(100, 300).time(20).burnsAfter(10).register();
Cooking.recipe("bread_oven", <minecraft:bread>, <minecraft:wheat> * 3)
    .heat(150, 250).time(60).burnsAfter(20).oven().register();

// Quern.recipe(name, output, input).tier(n).consumePot().register() | .replace(id) | .replaceAccepting(stack)
Quern.recipe("wheat_flour", <minefantasy2:MF_Com_flour> * 2, <minecraft:wheat>)
    .replaceAccepting(<minecraft:wheat>);
Quern.recipe("bone_meal", <minecraft:dye:15> * 4, <minecraft:bone>).register();

// TanningRack.recipe(name, output, input).time(work).tool(type, tier).register()
TanningRack.recipe("flesh_leather", <minecraft:leather>, <minecraft:rotten_flesh> * 4)
    .time(2.0).tool("shears", 0).register();
```

Paint oil turns one block into another; an output with wildcard metadata keeps the input's:

```zenscript
// PaintOil.recipe(name, output, input).register()
mods.minefantasy.PaintOil.recipe("smooth_stone", <minecraft:stone>, <minecraft:cobblestone>).register();
```

The old positional `add`/`replace` of these stations and `Crucible.add` still work, with a deprecation warning. Old
`PaintOil.add` takes `(name, input, output)`, the reverse of every other station.

## Removing and salvage

```zenscript
import mods.minefantasy.Anvil;
import mods.minefantasy.Cooking;
import mods.minefantasy.Salvage;

// Every station: remove(id)  removeByOutput(output, count?)  removeAccepting(stack, count?)
Anvil.remove("minefantasy2:anvil/minefantasy2.mf_blastheater.0");
Anvil.removeByOutput(<minecraft:bucket>, 1);          // fails, changing nothing, unless exactly one matches
Cooking.removeAccepting(<minefantasy2:MF2_food_horse_raw>);

// Salvage.set(input, [parts])  Salvage.remove(input)  Salvage.removeByPart(part, input?)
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

// Quench.fluid(fluid, medium)  Quench.metal(material, oil, oilCrack, water, waterCrack, brine, brineCrack)
// Quench.justCools(material)
Quench.fluid("creosote", "oil");                          // oil, water, brine or none
Quench.metal("bronze", 3, 0, 5, 2, 7, 4);
Quench.justCools("copper");

// ItemTraits.armour(item, design, weightShare?, class?)  wornArmour(item, kg, suitBulk, class)
// damage(item, cutting, piercing, blunt)  projectileDamage(entity, ...)  crafter(item, type, efficiency, tier)
// hoe(item, efficiency)  clear(item)
ItemTraits.armour(<minecraft:golden_helmet>, "plate", 0.8, "medium");   // design, weight share, class
ItemTraits.wornArmour(<minecraft:chainmail_helmet>, 2.5, 1.0, "light"); // kg on the body, suit bulk
ItemTraits.damage(<minecraft:stick>, 0, 0, 1);                          // cutting, piercing, blunt
ItemTraits.crafter(<minecraft:blaze_rod>, "hammer", 3.0, 2);            // works as a tier 2 hammer
ItemTraits.hoe(<minecraft:bone>, 8.0);
```

Quench material names ignore case, as `MF.stack` does; unknown names are refused without changing a response.
`ItemTraits.armour(item, design)` uses weight modifier 1 and the design's class. With
`armour(item, design, weight, group?)`, the supplied modifier must be above 0 and at most 100: explicit zero is refused.
The three-argument form keeps the design's class. `/mt mf designs` lists armour designs, armour classes and special
forging designs; `/mt mf tools` lists built-in crafting tool types (mods may define more).
