*[Version française](Composants-et-usine)*

# Components and factory

## Components

A component is one of your plans, placed inside another plan as a single node. Build "Oxygen maker" once, then use it everywhere.

![An oxygen component feeding a blast furnace](images/component.png)

**To add one:**

- choose it under **Your plans, as components** in the recipe panel; or
- drag from a port: the components that fit are listed with the recipes; or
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

### Resources

For each resource, the table shows what is **made**, what is **used** and the **balance**:

- **short:** nothing covers it, shown in red;
- **from supplies:** a supply node in a plan brings it;
- **left over:** made but not used;
- **Covered:** other plans make enough.

Here, *Oxygen maker* gives 150 mB/s and *Steel ingots* needs 200, so 50 are short. Click a resource to see every line that makes or uses it. **Open** next to a plan takes you to it, and the totals follow your changes.

If a plan is already used as a component of another ticked plan, tick it only if you also build it on its own. Otherwise it counts twice. **All** leaves these out.

### Power

Compares the power used and made by all ticked plans, per tier. Dynamos have no tier, so they get a line of their own.

### Build list

Lists every machine to build, by type and tier, and the Augments to put in your Dynamos. **Copy as text** puts the list in your clipboard.

![The build list](images/build-list.png)

### Saving the factory (desktop app)

**Save** (`Ctrl+S` on this screen) writes the factory to a `.sffactory.json` file and saves the ticked plans too. Each goes to its own file, or next to the factory if it has none yet. **Open…** brings them all back. To move or share the factory, keep its plans in the same folder and copy the whole folder.
