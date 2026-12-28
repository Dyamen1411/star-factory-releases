*[Version française](Enregistrer-et-partager)*

# Saving and sharing

## Plans kept in the app

The app keeps every plan and component, and saves them as you work. The [**Library**](Library) screen shows them all: search them, put them in folders, rename, duplicate or delete them. To open one quickly, press `Ctrl+P`: see [Moving between plans](Building-a-plan#moving-between-plans). **Plan → New plan** and **New component** start an empty one.

## One file per modpack

A `.sfmodpack` file holds everything you made in a modpack: plans, components, folders, labels, and the factories with their lines. It needs no other file, so you can move it, back it up or open it on another computer.

![The menu of the modpacks](images/modpack-menu.png)

In the menu with the name of the modpack, at the top of the window:

| Command | What it does |
|---|---|
| **Save to a file…** (`Ctrl+S`) | Writes the whole modpack to a file |
| **Save to another file…** (`Ctrl+Shift+S`) | Writes it elsewhere, and goes on with that file |
| **Export as JSON…** | Writes a copy as readable text, much bigger, for other tools |
| **Open a file…** (`Ctrl+O`) | Opens a modpack file. It also brings in a plan or a factory |

- **Desktop app:** you only choose the file once. **From then on, every change is saved to it by itself**, even after a restart.
- **Web version:** each save writes a copy. Save again when you want a newer one.

The file doesn't have the recipes, the icons or your starred recipes. On another computer, import the recipes of the same modpack too.

### When something goes wrong with the file

The top of the window shows it in red. Click it to choose what to do. Your work is always kept in the app too.

- **The file was changed outside the app**, for example on another computer that shares it. The app asks which version to keep, and shows what differs. It writes nothing until you answer.
- **The file is gone.** If you moved it, open it where it is now. Otherwise, write it again.
- **It can't be written**, because the disk is full for example. The file stays as it was, and the app tries again at the next change.

When you open a modpack file and the app has another version of that modpack, you choose: use the file, or add it as another modpack.

### If your file ends in `.sfmodpack.json`

It comes from an earlier version of the app. The desktop app goes on in a new `.sfmodpack` file, much smaller, right next to it. The old file stays as it is, as a backup; you can delete it whenever you want. If several computers share this file, update the app on each of them: earlier versions can't read the new files.

### If your plans had files of their own

Before, each plan and each factory had its own file. The app keeps its own version of everything, and tells you once which files say something else. It never changes or deletes these files.

## Giving a plan or a factory to someone

| Command | File |
|---|---|
| **Export…** in the **Plan** or **Component** menu, or in the **⋯** menu of the [Library](Library) | `.sfplan`: the plan, component or template, with the components and templates it uses |
| **Export…** in the menu of the factory | `.sffactory`: the lines, with every plan they use |

**Export as JSON…**, right below, writes the same as readable text. Use it for other tools, or for someone whose app isn't up to date.

To bring one in, use **Import…** in the Library or in the menu of the plan or factory, **Import from a file…** in the **Components** tab, or `Ctrl+O` anywhere. A factory always comes in as another factory of the modpack.

What you bring in is copied into your modpack. You can then move or delete the file.

If you already have some of these plans in another version, the app asks once for all of them:

![The question when a plan is there already](images/import-question.png)

- **Replace** puts the new version everywhere the plan is used. The lines you built keep what stands in your base, and show **Plan changed**.
- **Keep both** leaves yours alone and adds the new version under another name.

Files from older versions of the app can still be brought in.

## Sharing as text

**Plan → Copy as text** puts the whole plan in your clipboard as text that starts with `SFP1:`. Paste it in a chat, and the other person opens it with **Plan → Paste plan…**. If they have the plan already, they get the same question as for a file. To share only some machines, [copy them](Building-a-plan#copy-cut-and-paste).

They need the recipes of the same modpack.

## When the modpack changes

A plan remembers the recipes it was built with. If you import recipes that differ, a banner says how many nodes use recipes that changed or disappeared, and those nodes are outlined.

- Fix them with **Change recipe…**; or
- click **Accept loaded recipes** to keep the new versions.
