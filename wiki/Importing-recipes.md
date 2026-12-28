*[Version française](Importer-les-recettes)*

# Importing recipes

The app needs the recipes of your modpack. A small script exports them from the running game to a file, which the app reads. Do this once, then again whenever the pack changes.

Just want to look around? Import [sample-recipes.json](https://github.com/Dyamen1411/star-factory-releases/blob/master/examples/sample-recipes.json) (use the download button on that page). It holds 6 recipes, enough for the [first plan](First-plan).

## With the desktop app (recommended)

1. Open the **⚙** menu at the top right, choose **Import recipes…**, and click **Choose the instance folder…**.
2. Pick your modpack's folder, the one that holds `mods` and `kubejs`. The folder above it works too with launchers such as Prism. The app installs its two scripts there.
3. Start the game (restart it if it was running) and open a world.
4. **Return to the title screen and open the world again.** The first time a world opens after launch, some boiler fuels, such as planks and logs, are not ready yet. `/reload` does not help.
5. Type `/starfactory dump` in chat.
6. Go back to the app. It imports the recipes and icons by itself.

From then on, the app imports each new dump when you come back to its window, and keeps the scripts up to date. When it says **Dump script updated: run the dump again**, restart the game and repeat steps 3 to 6.

- **Import from the instance** reads the files again.
- **Change…** picks another folder.
- **Unlink** stops all this. Nothing is deleted from the modpack.

The app replaces its own two scripts when it updates them, so don't edit them. It touches nothing else in the pack.

## By hand (web version, or if you prefer)

1. Download `starfactory_dump.js` from the [latest release](https://github.com/Dyamen1411/star-factory-releases/releases/latest) into `<instance>/kubejs/server_scripts/`.
2. For icons (optional), download `starfactory_icons.js` into `<instance>/kubejs/client_scripts/`. Note the different folder.
3. Follow steps 3 to 5 above.
4. In the app, open **⚙ → Import recipes…** and pick both files from `<instance>/kubejs/exported/starfactory/`: `recipes.json`, and `icons.json` if you want icons. You can also drop them on the page.

## Several modpacks

Each modpack has its own recipes, icons, plans and factories. The first import creates one. Its name is at the top of the window, on every screen.

- **Add one:** open **⚙ → Import recipes…** and import the other pack's files. The app asks where they go: **Update** the open modpack, or **New modpack**. In the desktop app, use **Change…** to choose the other pack's folder. Each modpack keeps its own folder.
- **Switch:** click the name at the top and pick another. Your plan is saved, and the app reopens the plan you last had open there. In the web version, each browser tab can have a different modpack open.
- **Rename…** and **Delete…** are in the same menu. Deleting a modpack also deletes its plans from the app for good. The app tells you how many first. [Its file](Saving-and-sharing#one-file-per-modpack) stays on your disk.

If you used the app before it had modpacks, everything you had is in one modpack. Rename it if you like.

## Good to know

- **On a server**, the command needs operator rights. `recipes.json` is written on the server, so your game can't make the icons. Use a single-player world with the same pack instead.
- **Icons** of items, fluids and machines are drawn by your own game, with your resource packs. A machine shows the block of its tier, and a multiblock its controller. If machines have no icon, your files are from an older script: run `/starfactory dump` again.
- The scripts do nothing until you run the command. You can leave them installed.
- **⚠ Old recipe file** at the top of the window means the file was made by an older script. It still works. Click it to see what is missing and how to renew it. The sample file always shows it.
- **⚠ Incomplete recipe file** means the script is up to date but couldn't read everything in your pack, such as [hatch limits](Machines-and-power#hatch-limits). The app still works. Dumping again won't change it: [report it](Troubleshooting#reporting-a-problem) with the `[starfactory]` warnings from the game log.
- After an import, the page lists the number of recipes, items, fluids, machines and icons. If the new recipes break the open plan, it says which nodes are affected.
- **Remove from browser** deletes the open modpack's recipes and icons from the app. Its plans and factories stay, ready for the next import.

## Next step

[Make your first plan](First-plan).
