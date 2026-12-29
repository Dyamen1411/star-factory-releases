*[Version française](Questions-et-solutions)*

# Troubleshooting

## Getting the recipes

**`/starfactory` is an unknown command.** Check that `starfactory_dump.js` is in `kubejs/server_scripts/`, then restart the game. On a server, you need operator rights.

**Planks, logs or other boiler fuels are missing.** The dump came from the first world opened after launch. Return to the title screen, open the world again and repeat `/starfactory dump`.

**There are no icons.** Check that `starfactory_icons.js` is in `kubejs/client_scripts/`, not `server_scripts/`. Restart the game and dump again in a single-player world.

**"No modpack found in this folder".** Pick the folder that holds `mods` and `kubejs`. If the app says the pack does not have KubeJS, add that mod: the script needs it.

**The command fails.** Create the file `kubejs/exported/starfactory/dump.flag` containing `{}`, then run `/reload`. This makes a dump without the command, but with GregTech machine recipes only: no furnace smelting and no Lapidary Dynamos. Delete the file afterwards.

**"This recipe file is too old" or "too new".** Too old: update the script and dump again. Too new: update the app.

## Planning

**A target gets nothing, or less than I asked for.** Click **Why?** in the top bar. Most often a machine is held back by a byproduct with nowhere to go: see [Surplus](Results-and-modes#surplus-the-most-common-cause).

**A machine says "idle".** Nothing asks for what it makes. Link it to a target with a rate, or give a supply a rate and set it to **Exactly**.

**A machine count differs from the game.** Check the tier, energy hatches, coil and overclock mode, and look for a **⚠** on the node. Also read the list below.

**A recipe I use is not listed.** The app reads GregTech machine recipes and furnace smelting. It doesn't have crafting table recipes or those of other mods' machines.

## The app

**"The recipe storage could not be opened".** The app's data was usually written by a build with a newer web engine.

1. Save each modpack to a file (`Ctrl+S`).
2. Close the app and move its data folder somewhere else:
   - Windows: `%LOCALAPPDATA%\io.github.dyamen1411.starfactory`
   - macOS: `~/Library/WebKit/io.github.dyamen1411.starfactory`
   - Linux: `~/.local/share/io.github.dyamen1411.starfactory`
3. Start the app, import your recipes again and open the files (`Ctrl+O`).

**An update fails.** Click **Open the download page** and install the new version by hand. Your plans are kept.

**An AI app says that Star Factory isn't open, or that Assistant access is off.** See [Assistant access](Assistant-access#when-something-goes-wrong).

## What the planner does not count

- **Cables, pipes and conveyors:** no losses, no limits. The app works out quantities, not the layout of your base.
- **Starting up and wear:** boilers heating up, turbines gaining speed, rotor durability, the ash boilers leave.
- **Thermal's other dynamos and machines**, and the gems a Lapidary Dynamo still burns when nothing uses its power.
- **Pollution** slowing machines down, and the EU some machines use to start a recipe.
- **Some special machines of Star Technology:** absolute parallel hatches, throughput boosting, bulking, threading, the Hellforge's heat parallels, and the extra overclocks of fusion reflectors.
- **Parallels of steam multiblocks,** and solar boilers.
- **Beyond [hatch limits](Machines-and-power#hatch-limits):** parallels cut short by the room in the buses, how many mB a hatch holds, items that stack to less than 64, output buses and hatches, and which energy hatch amperages a multiblock takes.

## Reporting a problem

[Open an issue](https://github.com/Dyamen1411/star-factory-releases/issues/new) with:

- what you did and what you expected;
- the plan, with **Plan → Copy as text**;
- your modpack, its version and the version of the app.

Issues are public.
