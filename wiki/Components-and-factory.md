*[Version française](Composants-et-usine)*

# Components and factory

## Components

A component is a part of a production line that you use in several plans. Build "Oxygen maker" once, then place it as a single node wherever you need oxygen.

| | Plan (**P**) | Component (**C**) |
|---|---|---|
| What it is | A line that meets goals | A part to reuse |
| Its rates | What you want | Only a trial, to see it work |
| Where it goes | In the factory | In plans and in other components |

![An oxygen component feeding a blast furnace](images/component.png)

**To make one:**

- select machines in a plan and click **Make a component**: they move into a new component, and one node takes their place. Supplies and targets stay outside; or
- **Plan → New component** starts an empty one; or
- **Plan → Make a component** copies the whole plan as a component. The plan stays.

**To place one,** choose it in the **Components** tab of the left panel, or drag from a port: the components that fit are in the **Components** tab of the window. A plan can't go into another plan, so the tab offers to make a component of it. Its template can.

**How it behaves:**

- Its inputs are its **Input** nodes and what its machines miss. Its outputs are its **Output** nodes and its byproducts.
- The plan around it decides how much it runs. Its own trial rates are ignored there, but fixed machine counts and set link rates still apply.
- A change to a component applies **everywhere** it is used.
- **Unpack here** replaces the node with a copy of its machines, to change them in this place only.
- Its [notes](Building-a-plan#notes) are the same everywhere. A ✎ on the node says that there are some: point at it to read them, or select the node to edit them.
- A port drawn in red no longer exists in the component. Delete its link.

### Why it doesn't have the machines you simulated

The node shows `27 machines  reference: 9`. The **reference** is what the component needs in its own trial. The first number is what this plan needs, in yellow when it differs. The line below says what decides it, such as *set by the Steel Ingot target, 1/s*. Point at it to see every reason.

To see the details, select the node and click **Open as it runs here**. The component opens with the rates and machines it has in this plan, and *trial: 8* next to each machine whose count differs. **Its own trial** switches to the component alone, and **← Back to …** returns to the plan. In both views, your edits change the component everywhere.

![The component as it runs in the plan](images/component-as-it-runs.png)

### How many copies

Select the node to choose:

| Choice | What it does |
|---|---|
| **Adapts** | Each machine as many times as this plan needs |
| **Whole copies** | The component exactly as simulated, as many times as needed. For a module you build with a blueprint, for example |
| **Fixed number** | That many copies, never more. When it's too few, the plan slows down, and the node says how many it needs. **Set …** allows them |

<a name="templates"></a>

## Templates

A template (**T**) is a component or plan made for one material that you can use for others. Build the line of iron ore once, from crushed ore to dust, then use it for copper, gold or tin: the app finds the recipes of each material.

It needs a recipe file that says what things are made of. If the app warns about an **⚠ Old recipe file**, run `/starfactory dump` again.

**To make one,** open a line that works and choose **Make a template…** in its **Component** or **Plan** menu. The app shows what it found: the material that varies, the byproducts that follow it, and what stays the same. If there are several to choose from, choose which one varies. A single recipe is enough, such as a centrifuge that takes a dust apart: the dust's material varies, and what comes out follows it. A component or plan that is already used stays as it is, and the template is a copy. You can also start an empty template with **+** in the [Library](Library).

The material you built it with stays as the **example**: you edit and simulate the template with it. The button in the violet bar shows another one. What changes with the material is written in violet.

### Placing a template in a plan

Choose it under **Templates**, in the **Components** tab of the left panel. Templates of components and of plans are both there. The app asks for its materials:

![Choosing the materials of a template](images/template-materials.png)

- **Every step exists** comes first. The others can be used too: what is missing is in red.
- *1 link cut* means that the byproduct of this material doesn't suit the machine after it. The machine stays, without that link, and the node says why.
- **Several materials** can share the same machines, each at its own rate. The number of machines comes from the time they all take together.
- Without a rate, a material runs as much as its links ask for.
- **Share** says how several materials without a rate share the machines when a target takes *as much as possible*. With 1 everywhere, as it is at first, the same amount of each is handled; 2 and 1 handle twice as much of the first. When one runs short, the others take over its time. Empty the shares to give the machines to whatever makes the targets the most, which is often a single material.
- **Base tier** sets the tier of the machines, here only.

![Iron and copper on the same machines](images/template.png)

The node groups its ports by material. Click the name of a material to fold them into one line; its links stay visible. Select the node to change the rates, or to add or remove a material: the links of the others stay.

A change to the template applies everywhere it is used. **Detach** replaces the node with its own copy of the machines. A template can't be placed inside a template.

### Making a plan from a plan template

**Create a plan from it…**, in the menu of the template, asks for the materials and makes a plan that **follows** it. You can also press **+** in the Library and choose the template under **Start from**, or choose it in **Add a line…** to put the plan in the factory at once.

The plan says which template it follows, and its machines are changed there. **Materials and rates…** changes what it makes, and **Detach** makes it an ordinary plan. When the template changes, the lines you built from its plans show **Plan changed**. A template itself never counts in the factory.

## Factory

The **Factory** screen holds what you really built, as **lines**. A line is one of your plans, built once or several times. The screen shows how all the lines run together, and warns you when one can't keep up.

![A factory with an overloaded line and a slowed one](images/factory.png)

### Adding a line

Click **Add a line…** and choose a plan: search it by name, folder or label, or filter by what it takes and makes. **Plan → Add to factory…**, above a plan, adds that one. Choose how many identical copies there are, whether they are already built, and how the line runs:

| Runs | What it means |
|---|---|
| **Fixed rate** | Always at the rates of its plan |
| **Absorbing** | Processes what the factory sends it, up to what its machines can take. For a dust or ore processing line, for example |
| **On demand** | Makes what the other lines ask for |

A line on demand grows until the lines it feeds lack nothing, or until its machines are full: then it runs flat out, and the shortage shows. It makes only what other lines take, not what the targets of its own plan ask for. If no line takes what it makes, it makes nothing and says so: **Makes nothing: no line takes …**. Add a line that takes it, or make it run at a fixed rate.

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

Only plans go in the factory. To build a component on its own, use **Component → Create a plan with it**, or search it in **Add a line…**: the app makes a plan that holds it. Do it only if you build it apart from the lines that already use it. Otherwise it counts twice.

If a plan of yours was both in the factory and inside other plans, it became a component, and its line has a new plan around it, such as *Steel plan*. No figure changes.

### Load and alerts

The **load** compares what a line is asked to do with what its machines can do. A line under 100 % has room left. Sort by **Most room left** to find where to send more.

Everything to know is at the top, and the **Factory** tab shows how many problems there are:

- **Overloaded:** the line gets, or is asked for, more than it can do. **Make it ×2** plans the copies that are missing.
- **Slowed:** the line lacks an input, which the message names. What it no longer makes can slow other lines too.
- **Makes nothing:** a line on demand whose outputs no other line takes. On the map, its box says *No line takes …*.
- **Not enough power:** your generators make less than the lines draw. This doesn't slow the lines in the figures.
- **To set up in the game:** several lines share a resource. Set the same split in your pipes. Lines that need a set amount are served first, and absorbing lines share the rest.

In the picture, *Ore crushing* gets 11 items per second and can take 5, and *Steel* runs at 66.7 % because it lacks oxygen. What no line takes is counted as stored, and stops nothing.

### Map

**Map**, next to the search, shows the lines as boxes and what flows between them. Arrows go from the line that makes to the one that takes. Red arrows carry a resource that is short, and dashed arrows are for lines that send nothing for now, such as planned ones.

![The map of a factory](images/map.png)

Click a box to see its details and only its own arrows. Drag the background to move, use the wheel to zoom, and **Fit** to see everything. A search dims the lines that don't match.

### Folders in the factory

The panel on the left puts the lines of a factory away in folders, as in the [library](Library). Each factory has its own. They only sort the lines, and change nothing in how these run.

![The resources of one folder of a factory](images/factory-folders.png)

- **Make one** with **+** or `N`, then drag lines onto it, from the list or the map. You can also change the folder of a line in its details, or choose it in **Add a line…**.
- **Click a folder** to see only its lines: alerts, list, map, resources, power and build list. **Whole factory** shows everything again.
- **Problems** in other folders are counted at the top, such as *2 elsewhere*: click it to see them all. A red **!** marks the folders that hold one. The **Factory** tab always counts the whole factory.
- In **Resources**, **from elsewhere in the factory** is what the folder needs and other lines make. It isn't missing.
- **Rename** a folder or the selected line with `F2`, and delete it with `Delete`. A folder that isn't empty can be deleted alone, and its lines move to the folder above, or with everything in it: its lines then leave the factory, and their plans stay in the library. `Ctrl+Z` undoes all this, and also brings back a line you removed.

The arrow at the top of the panel hides it, to leave more room. **Folders** brings it back.

### Resources

For each resource, the table shows what is **made**, what is **used** and the **balance**:

- **short:** the lines don't make enough, shown in red;
- **from supplies:** it never runs out;
- **left over:** made but not used;
- **Covered:** the lines make enough.

Tick **Never runs out** for what your base always has, such as water. Everything else has to come from a line. To make an exception for one plan only, click its supply in the planner and tick **Never runs out in the factory**, then **I built the change** if the plan is already a line.

What a plan takes from its own supply marked **Never runs out in the factory** is never counted, even when other lines make it. The balance says so under the row, such as *20 mB/s not counted, endless in plans: Steel (20 mB/s)*, so that you know which plans don't ask your lines for it.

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

### Saving and sharing the factory

Your factories are saved with the rest of the modpack, in [one file](Saving-and-sharing#one-file-per-modpack). To give one to someone, use **Export…** in the menu of the factory: see [Giving a plan or a factory to someone](Saving-and-sharing#giving-a-plan-or-a-factory-to-someone).
