*[Version française](Composants-et-usine)*

# Components and factory

## Components

A component is one of your plans, placed inside another plan as a single node. Build "Oxygen maker" once, then use it everywhere.

![An oxygen component feeding a blast furnace](images/component.png)

**To add one:**

- choose it in the **Plans** tab of the left panel; or
- drag from a port: the components that fit are in the **Plans** tab of the window; or
- select machines in a plan and click **Make a component**. They move into a new plan, and one node takes their place. Supplies and targets stay outside.

**How it behaves:**

- Its inputs are the inner plan's supplies and missing inputs. Its outputs are the inner plan's targets and byproducts.
- Its machines are sized for each place it is used. The rates of the inner plan's supplies and targets are ignored, but fixed machine counts and set link rates still apply.
- **Open to edit** opens the inner plan in its own tab, and **← Back to …** returns. A change applies **everywhere** the component is used.
- **Unpack here** replaces the node with a copy of its machines, to change them in this place only.
- Its [notes](Building-a-plan#notes) are those of the inner plan. A ✎ on the node says that there are some: point at it to read them, or select the node to edit them.
- A port drawn in red no longer exists in the component. Delete its link.

## Factory

The **Factory** screen holds what you really built, as **lines**. A line is one of your plans, built once or several times. The screen shows how all the lines run together, and warns you when one can't keep up.

![A factory with an overloaded line and a slowed one](images/factory.png)

### Adding a line

Click **Add a line…**, or **Plan → Add to factory…** above a plan. Choose how many identical copies there are, whether they are already built, and how the line runs:

| Runs | What it means |
|---|---|
| **Fixed rate** | Always at the rates of its plan |
| **Absorbing** | Processes what the factory sends it, up to what its machines can take. For a dust or ore processing line, for example |
| **On demand** | Makes what the other lines ask for |

Click a line's name to see its details. **Open plan**, at the end of its row, opens its plan as it is now in the planner. **← Back to Factory** then returns to the same place, with your search and the line still selected. **Sets its pace** marks the inputs an absorbing line follows, or the outputs a line on demand answers for.

The same plan can be several lines, each with its own name, settings and notes.

**Notes of this line**, in its details, is for what concerns this line only: where it stands, or what is left to do. The start of it shows in the list. The notes of its plan are shown below it.

### Planning before you build

A new line, or a copy you add with **+**, is **planned**: it changes no figure. Tick **Count what is planned** to see what the factory would do with it, alerts included. Once it stands in the game, open the line and click **I built it**.

**Changing a plan doesn't change the factory** either. The line keeps the plan as you built it and shows **Plan changed**. **See changes** compares the machines, the capacity and the power you have with those of the plan as it is now. From there:

- **Try it in the factory** ticks **Count what is planned**;
- **I built the change** makes the factory count the new version for good;
- **Later** leaves everything as it is.

![What changed in a plan since it was built](images/changes.png)

In the planner, **changed since** above the plan opens the same comparison.

### Components in the factory

If a plan is already a component of another line's plan, add it only if you also build it on its own. Otherwise it counts twice.

### Load and alerts

The **load** compares what a line is asked to do with what its machines can do. A line under 100 % has room left. Sort by **Most room left** to find where to send more.

Everything to know is at the top, and the **Factory** tab shows how many problems there are:

- **Overloaded:** the line gets, or is asked for, more than it can do. **Make it ×2** plans the copies that are missing.
- **Slowed:** the line lacks an input, which the message names. What it no longer makes can slow other lines too.
- **Not enough power:** your generators make less than the lines draw. This doesn't slow the lines in the figures.
- **To set up in the game:** several lines share a resource. Set the same split in your pipes. Lines that need a set amount are served first, and absorbing lines share the rest.

In the picture, *Ore crushing* gets 11 items per second and can take 5, and *Steel* runs at 66.7 % because it lacks oxygen. What no line takes is counted as stored, and stops nothing.

### Map

**Map**, next to the search, shows the lines as boxes and what flows between them. Arrows go from the line that makes to the one that takes. Red arrows carry a resource that is short, and dashed arrows are for lines that send nothing for now, such as planned ones.

![The map of a factory](images/map.png)

Click a box to see its details and only its own arrows. Drag the background to move, use the wheel to zoom, and **Fit** to see everything. A search dims the lines that don't match.

### Resources

For each resource, the table shows what is **made**, what is **used** and the **balance**:

- **short:** the lines don't make enough, shown in red;
- **from supplies:** it never runs out;
- **left over:** made but not used;
- **Covered:** the lines make enough.

Tick **Never runs out** for what your base always has, such as water. Everything else has to come from a line. To make an exception for one plan only, click its supply in the planner and tick **Never runs out in the factory**, then **I built the change** if the plan is already a line.

Click a resource to see every line that makes or uses it. Search by the name or id of an item or fluid. While you search, **Made inside lines** also lists what a line makes and uses up itself, which the totals don't count.

### Power

Compares the power used and made by all lines, per tier. Dynamos have no tier, so they get a line of their own.

Unfold a tier to see what each line draws or makes there, then a line to see its machines and generators. Unfold **Total** to compare whole lines, the hungriest first. Search a tier, a line, a machine or a generator: what is found unfolds by itself.

![Power per tier, line and machine](images/power.png)

### Build list

Lists the machines you built, by type and tier, and the Augments to put in your Dynamos. What is planned has its own lists: **To build**, and **To take away** when a changed plan no longer needs a machine. Unfold a machine to see how many each line has. Search by machine and tier, such as `macerator hv`.

**Copy as text** puts the list in your clipboard. During a search, it copies only the machines shown.

![The build list](images/build-list.png)

### Several factories

A modpack can have several factories, such as one per base. They all use the same plans, and each has its own lines, totals and resources that never run out. Nothing flows from one factory to another.

The menu with the factory's name, at the top of the window, switches between them. It also makes, renames and deletes them. Deleting a factory deletes its lines, never a plan.

![The menu of the factories](images/factories.png)

To use a line elsewhere, open its details and click **To another factory…**. **Copy it** leaves the line here, and the copy is planned in the other factory. **Move it** takes the line there as it stands.

### Factories from older versions

The plans you had ticked become lines, each built once at a fixed rate. What their supplies brought and no ticked plan made is marked **Never runs out**. Untick it in **Resources** for what your factory should make.

### Saving the factory (desktop app)

**Save…** (`Ctrl+S` on this screen) writes the lines, their settings and the plans as you built them to a `.sffactory.json` file, and saves the plans too. Each goes to its own file, or next to the factory if it has none yet.

You only save once. **From then on, every change is written by itself**, to the factory's file and to the files of the plans its lines use. If a file can't be written, the screen says so. Your changes stay in the app, which tries again on the next change. Changes made to these files outside the app are overwritten.

**Open…** opens a factory file in the factory it was saved from, or in a new one. To move or share the factory, keep its plans in the same folder and copy the whole folder. Files from older versions still open.
