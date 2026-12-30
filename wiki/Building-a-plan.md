*[Version française](Construire-un-plan)*

# Building a plan

## The screen

- **Left:** the recipe panel, to find things and add them. `R` shows or hides it.
- **Middle:** the canvas, with your nodes and links.
- **Right:** the details of what is selected, or the plan's settings when nothing is. `I` shows or hides it.
- **Bottom:** the results. Click the open tab again to fold it.

Drag the borders between the panels to resize them.

**Help**, in the **⚙** menu at the top right, opens this wiki in your browser. The small round **?** links open the page about what is next to them. If your system is in French, they open the French pages.

## The nodes

| Node | What it is |
|---|---|
| **Recipe** | A group of machines that run a recipe |
| **Supply** | Something you already have. Leave it without a limit, or set how much of it the plan [may or must take](Results-and-modes#limits) |
| **Target** | Something you want. Give it a rate, or ask for [as much as possible or only the surplus](Results-and-modes#limits) |
| **Trash** | Throws away what is linked into it. **Add trash node** is in the recipe panel |
| **Component** | A part you reuse in several plans, placed as one node (see [Components](Components-and-factory#components)) |

On a recipe node, inputs are on the left and outputs on the right. `13 × MV · 96.15 %` reads: 13 machines at MV, 96 % busy. `1 OC` is one overclock, and `C2` a programmed circuit set to 2. A line such as *needs … (per machine)* lists what the machine keeps, such as a mold. Machine counts are always rounded up.

When you zoom out, nodes only show their product, machine count and tier.

## Finding a recipe

The left panel has four tabs, each with its own search and its own **Inputs** and **Outputs** filters: **Recipes** for everything, **Power** for [generators](Machines-and-power#generators), **Steam** for boilers and **Components** for your components and [templates](Components-and-factory#templates). In **Recipes**:

- **Search** by name or id (`N` jumps to the field), then click an item, a fluid or a machine. For an item or fluid, **Made by** lists the recipes that make it and **Used in** those that use it.
- **Inputs** and **Outputs** keep the recipes that use or make what you choose, several at once. They work as in [the recipe window](#the-recipe-window), and also without a search.
- When several machines appear, a list lets you keep only one. The number is how many recipes the filters leave it.
- **+ Supply** and **+ Target** add the searched resource to the plan. A target links itself to the machines that make it, or to the next one you add.

The **Recipes** screen has the same filters, the choice of machine included, and is for browsing: click any ingredient to jump to its recipes, and **←** to go back.

![The Recipes screen](images/recipes.png)

## Linking machines

- **Drag from one port to another** to link them.
- **Drag from an input into empty space** to choose a recipe that makes it, in the [recipe window](#the-recipe-window). If something in the plan already makes it, the window offers to link that first.
- **Drag from an output into empty space** to choose a recipe that uses it, or to make it a target or trash it.
- **Drop an output on a machine** (on its body, not a port) to link it there. If needed, a matching recipe of that machine is added to the node.
- **A machine can feed itself,** as the game allows: drag from one of its outputs to one of its own inputs. The link loops under the card. Use it when the same machines make something and then process it, such as a Large Chemical Reactor whose product goes back into its own input.

The **Ports** list in the details panel does the same with buttons. The machine stays selected when you add a supply or a target to it, so you can go on with its other ports.

Some inputs accept several items, such as any iron dust. The link decides which one is used.

### The recipe window

It opens where you let go of the link, and also from the buttons of the side panels.

- **The four tabs** are those of the left panel, for this item or fluid only: every recipe, the generators, the boilers, and your components that make or use it. The number is how many match your filters. In **Power** and **Steam**, the machine buttons choose the machine that is placed.
- **Inputs** and **Outputs** keep the recipes that use or make what you choose. Click a suggestion, or type a few letters and press `Enter`. You can choose several on each side: a recipe must have them all. The number is how many recipes are left. Click a chosen one to remove it.
- **The machine buttons** keep one machine. The number is how many recipes your filters leave it; a machine with none is dimmed.
- **Up to** folds the recipes above a tier at the end of the list. It is the plan's **Max unlocked tier**. If every match is above it, the window says so: click the folded line to see them.
- **Place at** is the tier of the machines you add, see [Choosing a tier](Machines-and-power#choosing-a-tier).
- **The star** marks your preferred recipe for this item or fluid, in every plan of the modpack. It comes first, then the recipes your plans already use.
- **With the keyboard:** `↑` and `↓` choose a recipe, `Enter` adds it, `Tab` goes from the inputs to the outputs, `Backspace` removes the last filter, `←` and `→` switch machine while nothing is typed, `Esc` closes.

**Hold `Ctrl` when you let go of a link** to add your starred recipe without opening the window, or the only recipe there is. If there is a choice to make, the window opens.

### Sharing an output between several links

An output can feed several links. Click a link and choose its **Stream**:

- **Automatic:** the app decides.
- **Set rate:** exactly this much.
- **Remainder:** whatever the others leave. One per output.

## Changing a machine

- **Change recipe…** swaps the recipe and keeps the links that still make sense.
- **Add recipe to this machine…** makes the same machines run several recipes, for example one group of furnaces smelting five ores. Their working time adds up into one machine count. Recipes that use a byproduct of the plan come first.
- **Fixed machine count** caps the number of machines.

For tiers, coils and the rest, see [Machines and power](Machines-and-power).

## Arranging the canvas

- **Shift-click** adds a node to the selection, and **Shift-drag** selects a box. You can then move, duplicate (`Ctrl+D`), [copy](#copy-cut-and-paste) or delete them together.
- `L` arranges the plan from left to right. `F` fits it in view.
- `Ctrl+Z` undoes and `Ctrl+Shift+Z` redoes any change to the open plan. Each open tab keeps its own history until you close it.

### Copy, cut and paste

`Ctrl+C`, `Ctrl+X` and `Ctrl+V`, or the icons above the canvas, take the selected nodes to another place, another plan or a component.

- Machine settings and the links between the copied nodes come along. A region comes too when you select it, or everything in it.
- They land at the mouse. Without the mouse on the canvas, they land below the rest of the plan.
- A component stays the same component: a change to it still applies everywhere. It can't be pasted inside itself.
- The copy is plain text. You can paste it in another window, or send it to someone, who presses `Ctrl+V` in a plan. Components they don't have come with it.

## Moving between plans

Plans open in tabs, above the canvas. Each tab keeps its zoom, its position and its selection, and your tabs are back the next time you start the app.

- `Ctrl+P`, or **+** after the tabs, searches your plans (**P**) and components (**C**) by name or by what they make. The last changed come first. Type a name that doesn't exist yet to start a new plan or component with it. It also works from the other screens, with the magnifier at the top.
- Choose with the arrow keys and `Enter`, or click.
- A component opened from a plan has its own tab, which says where it comes from. It first shows [how it runs in that plan](Components-and-factory#why-it-doesnt-have-the-machines-you-simulated).
- **×** or a middle click closes a tab. The plan stays in the app, with all your changes.

### Regions

A region is a named, colored frame, to tell the parts of a line apart. It doesn't change the results.

![A region around two machines](images/region-and-energy.png)

Select nodes and press `G` to frame them, or press `G` alone and draw one. Drag its title or border to move it **with what is inside**. Double-click the title to rename it. The details panel has its color, **Fit to nodes** and **Select nodes**. Deleting a region keeps its nodes.

### Notes

Write down what a plan is for, or how to build it: click an empty part of the canvas, then type in **Notes** in the details panel. They also show in its details in the [Library](Library).

Notes are plain text. They are saved with the plan, in its file and in its share string, and don't change the results.
