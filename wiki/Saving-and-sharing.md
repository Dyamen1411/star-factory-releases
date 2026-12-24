*[Version française](Enregistrer-et-partager)*

# Saving and sharing

## Plans kept in the app

The app keeps every plan and saves it as you work. **Plans**, in the top bar, lists them all.

![The list of plans](images/plans.png)

You can open, rename, duplicate or delete a plan there. Deleting is final, even with `Ctrl+Z`. **File → New plan** starts an empty one.

These plans live in the app's own storage. Save the important ones to files as a backup.

## Files

| In the **File** menu | What it does |
|---|---|
| **Save** (`Ctrl+S`) | Writes the plan to a `.sfplan.json` file, with the components it uses |
| **Save as…** (`Ctrl+Shift+S`) | Writes it to another file |
| **Open…** (`Ctrl+O`) | Adds a plan file to your plans and opens it |

- **Desktop app:** each plan remembers its file, even after a restart. Saving again updates that file.
- **Web version:** Chrome and Edge can write to the same file again while the page stays open. Firefox downloads a new copy each time.

To save a whole factory, see [Components and factory](Components-and-factory#saving-the-factory-desktop-app).

## Sharing as text

**File → Copy as text** puts the whole plan in your clipboard as text that starts with `SFP1:`. Paste it in a chat, and the other person opens it with **File → Paste plan…**.

They need the recipes of the same modpack.

## When the modpack changes

A plan remembers the recipes it was built with. If you import recipes that differ, a banner says how many nodes use recipes that changed or disappeared, and those nodes are outlined.

- Fix them with **Change recipe…**; or
- click **Accept loaded recipes** to keep the new versions.
