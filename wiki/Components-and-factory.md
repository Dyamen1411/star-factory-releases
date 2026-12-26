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
- **Open to edit** opens the inner plan, and **← Back to …** returns. A change applies **everywhere** the component is used.
- **Unpack here** replaces the node with a copy of its machines, to change them in this place only.
- A port drawn in red no longer exists in the component. Delete its link.

## Factory

The **Factory** screen holds what you really built, as **lines**. A line is one of your plans, built once or several times. The screen shows how all the lines run together, and warns you when one can't keep up.

![A factory with an overloaded line and a slowed one](images/factory.png)

### Adding a line

Click **Add a line…**, or **Add to factory…** above a plan. Choose how many identical copies you built, and how the line runs:

| Runs | What it means |
|---|---|
| **Fixed rate** | Always at the rates of its plan |
| **Absorbing** | Processes what the factory sends it, up to what its machines can take. For a dust or ore processing line, for example |
| **On demand** | Makes what the other lines ask for |

Click a line's name to see its details. **Sets its pace** marks the inputs an absorbing line follows, or the outputs a line on demand answers for.

The same plan can be several lines, each with its own name and settings.

**Changing a plan doesn't change the factory.** The line keeps the plan as you built it and shows **Plan changed**. Once you have changed the machines in the game, click **I built the change**.

If a plan is already a component of another line's plan, add it only if you also build it on its own. Otherwise it counts twice.

### Load and alerts

The **load** compares what a line is asked to do with what its machines can do. A line under 100 % has room left. Sort by **Most room left** to find where to send more.

Everything to know is at the top, and the **Factory** tab shows how many problems there are:

- **Overloaded:** the line gets, or is asked for, more than it can do. **Make it ×2** sets the number of copies that would be enough. Click it once they are built.
- **Slowed:** the line lacks an input, which the message names. What it no longer makes can slow other lines too.
- **Not enough power:** your generators make less than the lines draw. This doesn't slow the lines in the figures.
- **To set up in the game:** several lines share a resource. Set the same split in your pipes. Lines that need a set amount are served first, and absorbing lines share the rest.

In the picture, *Ore crushing* gets 11 items per second and can take 5, and *Steel* runs at 66.7 % because it lacks oxygen. What no line takes is counted as stored, and stops nothing.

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

Lists every machine of your lines, by type and tier, and the Augments to put in your Dynamos. Unfold a machine to see how many each line has. Search by machine and tier, such as `macerator hv`.

**Copy as text** puts the list in your clipboard. During a search, it copies only the machines shown.

![The build list](images/build-list.png)

### Factories from older versions

The plans you had ticked become lines, each built once at a fixed rate. What their supplies brought and no ticked plan made is marked **Never runs out**. Untick it in **Resources** for what your factory should make.

### Saving the factory (desktop app)

**Save** (`Ctrl+S` on this screen) writes the lines, their settings and the plans as you built them to a `.sffactory.json` file, and saves the plans too. Each goes to its own file, or next to the factory if it has none yet. **Open…** brings them all back. To move or share the factory, keep its plans in the same folder and copy the whole folder. Files from older versions still open.
