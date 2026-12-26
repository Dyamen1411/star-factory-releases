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

The **Factory** screen adds up several plans, as if they shared one storage. Tick the plans you run.

![Two plans added up in the factory](images/factory.png)

**Resources**, **Power** and **Build list** each have their own search, which only hides rows: the totals always count the whole factory. Click the arrow of a row to see the plans behind it, and the name of a plan to open it.

### Resources

For each resource, the table shows what is **made**, what is **used** and the **balance**:

- **short:** nothing covers it, shown in red;
- **from supplies:** a supply node in a plan brings it;
- **left over:** made but not used;
- **Covered:** other plans make enough.

Here, *Oxygen maker* gives 150 mB/s and *Steel ingots* needs 200, so 50 are short. Click a resource to see every line that makes or uses it, and in which plan. **Open** next to a plan takes you to it, and the totals follow your changes.

If a plan is already used as a component of another ticked plan, tick it only if you also build it on its own. Otherwise it counts twice. **All** leaves these out.

Search by the name or id of an item or fluid. While you search, **Made inside plans** also lists what a plan makes and uses up itself, which the totals don't count.

### Power

Compares the power used and made by all ticked plans, per tier. Dynamos have no tier, so they get a line of their own.

Unfold a tier to see what each plan draws or makes there, then a plan to see its machines and generators. Unfold **Total** to compare whole plans, the hungriest first. Search a tier, a plan, a machine or a generator: what is found unfolds by itself.

![Power per tier, plan and machine](images/power.png)

### Build list

Lists every machine to build, by type and tier, and the Augments to put in your Dynamos. Unfold a machine to see how many each plan needs. Search by machine and tier, such as `macerator hv`.

**Copy as text** puts the list in your clipboard. During a search, it copies only the machines shown.

![The build list](images/build-list.png)

### Saving the factory (desktop app)

**Save** (`Ctrl+S` on this screen) writes the factory to a `.sffactory.json` file and saves the ticked plans too. Each goes to its own file, or next to the factory if it has none yet. **Open…** brings them all back. To move or share the factory, keep its plans in the same folder and copy the whole folder.
