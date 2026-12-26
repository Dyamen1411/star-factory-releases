*[Version française](Machines-et-courant)*

# Machines and power

Click a machine to see its settings in the details panel. Only the settings that apply to it are shown.

![Machine settings and tier options](images/machine-settings.png)

## Choosing a tier

- **Voltage tier** sets the tier of a single-block machine. Multiblocks get theirs from their [energy hatches](#energy-hatches).
- **Tier options** lists every tier the machine can use, with the machines, average EU/t and amps for the current rate. `▲ machines` marks the fewest machines, and `▼ energy` the lowest energy. Click a row to use it.
- **Suggest tiers for every machine**, in the plan's settings, applies **Fewest machines** or **Lowest energy** to the whole plan. Click an empty part of the canvas to see the plan's settings.
- **Max unlocked tier**, in the same place, limits both to what you can build. It also folds the recipes above it in the recipe window.
- **Place machines at**, in the same place, is the tier of the machines you add from then on, or higher when their recipe needs it. **Recipe's tier** takes the lowest one that works. Generators stop at the highest tier they exist in. Machines already in the plan keep theirs, and a new plan starts with the same two settings.

When a machine runs several recipes, its settings have to suit all of them:

- **Choices that don't work are grayed out**, with the reason, such as `needs EV`. Tiers marked `not unlocked` are above your **Max unlocked tier**. You can still pick them, to plan ahead.
- **What depends on a change follows it.** If a lower tier leaves the coil too cold, or fewer hatches are too weak, the coil or the hatch tier goes up. Nothing you chose is ever lowered.
- **What can't work is written in red** on the machine and in its details. A saved plan opens exactly as it was, so an older one can show such a problem. Changing any setting of the machine fixes what can be fixed.
- **If one of its recipes is no longer in your recipe file**, its settings are locked until you remove that recipe from the machine or import a file that has it.

## Overclocking

A machine above the recipe's tier overclocks. Each step costs 4 times the EU/t and halves the time, or quarters it on machines with perfect overclocks. ULV recipes get one overclock fewer.

**Overclock** starts at what the machine does in your pack. You can force **Standard**, **Perfect** or **None**.

## Coils

- **Electric Blast Furnace and similar:** the coil must be hot enough. Coils that are too cold can't be picked. Above MV, each tier adds 100 K. Every 900 K above the recipe's temperature saves 5 % of the energy, and every 1,800 K makes one overclock perfect.
- **Cracker, Pyrolyse Oven, Large Chemical Reactor:** any coil works, and better ones save energy or time. The list shows the bonus of each.
- **Multi Smelter:** the coil sets how many items are smelted at once.

The coils of your pack are read from the recipe file.

## Energy hatches

For multiblocks, enter the number of hatches **per machine**, their tier and their amperage (2, 4, 16 or 64 A). The app then says which recipes the machine accepts, how far it overclocks, and how many amps it can draw.

Example: two LV 2 A hatches run an MV recipe, and draw up to 4 A of LV. When a tier is too low but more hatches would do, the list says how many: `needs EV, or 2 × HV`.

The number of hatches stops at what the structure takes, often 2: see [Hatch limits](#hatch-limits). A saved plan with more keeps them and shows a problem.

## Hatch limits

A multiblock's structure takes only so many input buses, fluid input hatches and energy hatches. The app reads these limits from your recipe file and checks every recipe of the machine against them, counting the biggest parts allowed. Generators and boilers are checked too, with the lubricant, boost or water they add. Single-block machines are never checked.

What a recipe needs:

- **Fluids:** one per different fluid input, used up or not.
- **Item slots:** one per 64 of each different item, rounded up: 100 plates take 2 slots. Molds, lenses and other items that aren't used up take a slot. Programmed circuits don't: they go in the bus's own circuit slot.
- **Tags:** an input given as a tag counts once, not once per item it allows.

**When a recipe doesn't fit**, the machine shows **problem**, and its details say what is needed and what the structure holds, such as `Needs 2 fluid inputs; its hatches hold 1 at most (biggest part: HV Input Hatch)` or `Has 3 energy hatches; its structure takes 2 at most`. The recipe can't run on that multiblock at any tier, so **Tier options** offers none.

**Hatch limits of the structure**, in a multiblock's details, lists **Input buses**, **Fluid input hatches** and **Energy hatches**, such as `exactly 1` or `at most 2; biggest part: HV Input Bus (16 slots), 32 slots in all`. A kind can also read:

- **unlimited:** any number. It is never a problem.
- **unknown:** the app doesn't know the limit, so it doesn't check it. It never guesses one.
- **none:** the structure takes none.

A limit is unknown when the structure keeps its inputs in the controller, when it is set per layer, or when a part allowed there has no fixed size. With Applied Energistics 2, ME pattern buffers fit in many places and hold whole patterns, so those places are unknown: in Star Technology, the Distillation Tower's fluid hatch is one of them.

If your recipe file is older than this check, **⚠ Old recipe file** says so and nothing is checked: run `/starfactory dump` again. If the file is up to date but **⚠ Incomplete recipe file** appears, the script couldn't read the limits in your pack. Dumping again won't change that: [report it](Troubleshooting#reporting-a-problem) with the `[starfactory]` warnings from the game log.

## Parallels

**Parallels per machine** is the setting of a parallel hatch, or the parallels a multiblock has by itself. The real number can be lower, because voltage and incoming items limit it. The panel then says so.

## Running on another machine

Many recipes can run on a multiblock of your pack, such as smelting on the Multi Smelter. When there is a choice, a **Machine** list appears.

Multiblocks that can't hold the machine's recipes, or its number of energy hatches, are marked, such as `Distillation Tower (doesn't fit: Needs 2 fluid inputs; …)`. You can still pick them. See [Hatch limits](#hatch-limits).

A **⚠** on a node means the machine has a rule the app doesn't know or doesn't count. Hover over it to read which. It also marks a machine that can't run one of its recipes. For an unknown rule, set the tier, overclock and parallels by hand if needed.

## Chance outputs

A yellow percentage, such as `~10 %`, marks an output that isn't made every time. The chance shown is the one at the machine's tier.

- **Not linked,** it is listed under **Expected byproducts** and nothing depends on it.
- **Linked,** it counts at its average rate, and the app adds enough machines to reach what you asked for.

An input can have a percentage too, such as the bone meal of the Crop Greenhouse: it isn't used up every time. It counts at its average rate. In Star Technology, higher tiers often use up less.

## Generators

The **Power** tab of the left panel lists every machine that makes power. Search it by machine or by fuel, click a machine, then its fuel.

- **How many:** leave **Generators running** empty to get enough for what the plan draws on average. Type a number to run exactly that many.
- **Large turbines:** choose the rotor holder, and copy the rotor's power and efficiency from its tooltip in game. The app assumes full speed.
- **Combustion engines and the pack's own generators:** choose a boost, such as oxygen. Lubricant and boost fluids become inputs of the node.
- **Compound Generator** (Star Technology): choose the number of slices.
- **Lapidary Dynamo** (Thermal): see [below](#lapidary-dynamos).

The **Energy** tab then compares, for each tier, the EU made and used. Only the total has to balance, since transformers move power between tiers.

## Lapidary Dynamos

Click **Lapidary Dynamo** in the **Power** tab, then pick the gem it burns. One node burns one kind of gem, which you can link to your own production. Dynamos need recipes exported with a recent script: if they are missing, [export again](Importing-recipes).

- **Augments:** fill the slots as in game. Every Dynamo of the node gets the same ones. Only the best **× power** Augment counts. The effects of the others are combined.
- **How many:** leave **Dynamos running** empty to cover what the plan draws on average, or type a number.
- **One Dynamo** and **One fuel item** show the EU/t it makes, what one gem gives and how long it lasts. A Dynamo burns at most one gem per tick, which limits its power.

Dynamos have no tier, so the **Energy** tab gives them a line of their own. They make RF, shown in EU at your pack's rate. Converting it in game is up to you.

## Boilers

Pick a boiler in the **Steam** tab of the left panel, then its fuel. The node takes the fuel and water and makes steam, following your pack's settings. Boilers count as hot and at full throttle.

## Reading the energy figures

- **Avg** is the average use, with machines idle part of the time. **Peak** is every machine running at once.
- **Amps** are for every machine running, at the tier the power is drawn at: the machine's tier, or its hatches' tier.
- **Energy** in the top bar switches between EU, RF and FE. **EU → RF/FE ratio**, in the plan's settings, sets the conversion (4 by default).

These rules come from GregTech's own code, as shipped with Star Technology. What is not counted is listed in [Troubleshooting](Troubleshooting#what-the-planner-does-not-count).
