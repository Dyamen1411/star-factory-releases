*[Version française](README.fr.md)*

# Star Factory planner

**Plan your GregTech production lines before you build them.** Star Factory is an app for modpacks built on GregTech CEu Modern (Minecraft 1.20.1). Wire recipes together, say how much you want, and it tells you how many machines to build, at which tier, how much power they draw and what is still missing.

**[⬇ Download](https://github.com/Dyamen1411/star-factory-releases/releases/latest)** · **[📖 Wiki: how to use it](https://github.com/Dyamen1411/star-factory-releases/wiki)** · **[Report a problem](https://github.com/Dyamen1411/star-factory-releases/issues)**

![A steel line in the planner](wiki/images/planner.png)

## What it does

- **Your pack's recipes.** They are exported from your own game, with your pack's changes and icons.
- **From both ends.** Set what you want, what you have, or both at once. Loops work too.
- **Machines sized for you.** Tiers, overclocks, coils, energy hatches and parallels, with a table to compare tiers.
- **Power.** EU/t and amps per tier, generators, Thermal's Lapidary Dynamos and boilers, in EU, RF or FE.
- **Answers when it doesn't work.** **Why?** names what blocks the plan and offers fixes.
- **Big projects.** Reuse a plan inside others, see which line of your factory falls behind, and copy the list of machines to build.
- **Your AI app, on your pack.** In the desktop app, Claude Desktop, Claude Code and other MCP apps can read your recipes, plans and factories, try designs in the planner, add new plans and factories, and, once you accept in the app, fix what you have. Off until you turn it on. See [Assistant access](https://github.com/Dyamen1411/star-factory-releases/wiki/Assistant-access).
- **Private.** Plans are files on your computer. No account. The app only goes online to look for updates.

## Install

| System | File in the [latest release](https://github.com/Dyamen1411/star-factory-releases/releases/latest) | What to do |
|---|---|---|
| Windows | `Star.Factory_…_x64-setup.exe` | Run it. `…-windows-portable.exe` runs without installing |
| macOS | `Star.Factory_…_universal.dmg` | Drag the app to Applications. If the file isn't there, the page links to the last version that has it |
| Linux | `Star.Factory_…_amd64.AppImage` | Make it executable, then run it. Or install the `.deb` |

The apps are not code-signed, so the first launch shows a warning:

- **Windows:** click **More info → Run anyway**.
- **macOS:** right-click the app and choose **Open**.

More in [Installation](https://github.com/Dyamen1411/star-factory-releases/wiki/Installation), including the web version.

## Get started

1. In the app, open **⚙ → Import recipes** and choose your modpack's folder. The pack needs the KubeJS mod.
2. Start the game and open a world. Return to the title screen, open the world again, and type `/starfactory dump` in chat.
3. Go back to the app: your recipes are there.
4. Follow [Your first plan](https://github.com/Dyamen1411/star-factory-releases/wiki/First-plan).

No game at hand? Import [sample-recipes.json](examples/sample-recipes.json) to try the app.

## Which modpacks work

Packs for Minecraft 1.20.1 with **GregTech CEu Modern** and **KubeJS**. The app is developed and tested with **Star Technology**. Others should work, but have not been tested yet.

## In this repository

- **[Releases](https://github.com/Dyamen1411/star-factory-releases/releases):** the apps, the web version and the two scripts for the game. Installed apps look here for updates.
- **`wiki/`:** the source of the [wiki](https://github.com/Dyamen1411/star-factory-releases/wiki). Edit the pages here, not on the wiki: each change on `master` replaces the whole wiki.
- **`examples/`:** the sample recipes.

The app's source code is not public.

*Star Factory is a fan project, not affiliated with Mojang, GregTech CEu or Star Technology.*
