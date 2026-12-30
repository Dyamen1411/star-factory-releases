*[Version française](Acces-des-assistants)*

# Assistant access

With **Assistant access**, an AI app on your computer, such as **Claude Desktop** or **Claude Code**, can use Star Factory for you. Ask it how to make something in your pack, or to size a line: it reads your pack's own recipes, tries its design in the planner and adds the plan to your [Library](Library). With your OK, it can also fix what you have: change, file or delete plans, and change your factories. Star Factory calls such an AI app an **Assistant**.

It is in the desktop app only: the [web version](Installation#web-version) doesn't have it. It is off until you turn it on.

## What an Assistant can do

Once access is on, an Assistant can:

- **read the open modpack:** its recipes, with their machine, EU/t, duration, chances and circuit, the items and fluids by the names you use, and tags such as `#forge:oxygen`;
- **read what you made:** every plan, component and template of the Library with its results, the plan open on screen, and your factories with their balance;
- **try designs:** it describes a plan, and the planner solves it as the editor would. It gets the machines, the power, and what is missing or left unlinked. Nothing is saved;
- **add new plans** to your Library: plans, components and templates, in the folder it chooses;
- **create factories,** empty or as a copy of one of yours;
- **try changes to a factory:** add or remove lines, change their copies or how they run, and see how the factory would run then. Nothing is saved;
- **change, move or delete** the plans, components and templates you have, and **change a factory**, but only once you accept, in Star Factory. See [When an Assistant asks to change something](#when-an-assistant-asks-to-change-something).

### Its tools

Your AI app shows these names when the Assistant uses them.

| Tool | What it gives the Assistant |
|---|---|
| `get_modpack` | The open modpack's name, its recipe types, and the **Max unlocked tier** of the plan open on screen |
| `find_resources` | The items, fluids and tags whose name or id has the words it asks for |
| `search_recipes` | The recipes that make or take something, of one recipe type, or that one machine can run, up to a tier, one page at a time. For a machine, it also finds the recipes of the other recipe types the machine accepts, as for a multiblock that runs several kinds of recipes |
| `get_recipe` | One recipe in full: machines, tier, EU/t, duration, inputs and outputs with their chances, circuit, and conditions such as the coil temperature |
| `list_plans` | Every item of the Library: its name, its kind (plan or component, template or not), its folder, its labels and its version |
| `list_factories` | Your factories, and which one the **Factory** screen shows |
| `get_factory` | One factory as its screen shows it: its lines with their load and pace, the balance of each resource, shared inputs, chance outputs and power. Short by default: it leaves out what is zero, and can give only some lines, or only the problems. For a slowed line, it gives the chain behind it: what it lacks, which line makes that, and what that line lacks in turn. It can also give the factory as it would run with a list of changes, without saving them |
| `get_plan` | A plan of the Library, or the plan open on screen, with its results and problems |
| `solve_draft` | The results and problems of a plan it describes. Nothing is saved |
| `save_plan` | Adds a plan it describes, or one it tried by its key, to the Library as a new plan, in a folder if it chooses one |
| `create_factory` | Creates a factory, empty or as a copy of one of yours |
| `update_plan` | Changes plans, components or templates of the Library, once you accept |
| `move_plans` | Moves plans, components or templates to a folder, once you accept |
| `delete_plans` | Deletes plans, components or templates, once you accept |
| `propose_factory_changes` | Changes a factory with a list of changes, once you accept |
| `get_change` | Whether you accepted a change, when you took longer to answer than the call waits |

Figures are always per second, in EU/t, ticks and mB, whatever units you chose in the app. The Assistant converts them for you.

The tools that change something are marked as such for your AI app, so it may ask you before it uses them too.

### Designs that use your parts

A design can place your [components](Components-and-factory#components) as you do in the editor, adapting, in whole copies or in a fixed number of copies, and your [templates](Components-and-factory#templates) for the materials it chooses. It can bring new components with it, be a component or a template itself, or be a plan that follows a template.

The planner tells the Assistant what is wrong with its design:

- inputs and outputs it left unlinked, and inputs that would be missing;
- recipes, items, fluids, machines or materials your pack doesn't have, with those it may have meant;
- settings the machines can't run the recipe with;
- a component placed inside itself, and materials a template lacks a step for.

The planner never links two ports by itself: a guessed link would hide a mistake. The Assistant fixes its design until it works, then saves it.

A design can use what the editor has, such as a [machine that feeds itself](Building-a-plan#linking-machines) or a [top-up supply](Results-and-modes#top-up-supplies).

### What the Result tells it

Besides what you see in the results panel, the Assistant gets for each machine:

- **what it needs but never uses up,** such as a catalyst, a mold or a lens. That takes no link and no supply: you put it in the machine once. A link into it is refused, with this reason;
- **its headroom:** the rate of the plan's targets at which those machines would be full. Asking for that rate fills them to 100 %.

### Its shortcuts

An Assistant has a few shortcuts that you don't have in the editor. You never see them: the plan it saves has them written out in full, as if it had set each node itself.

- **Defaults:** one tier, energy hatch, coil and overclock for all the machines of a design, instead of on each one. Each machine takes only what applies to it: a hatch only on a multiblock, a coil only where the coil matters for the recipe.
- **A target for every unlinked output:** a machine with many outputs, such as a distillation tower, can send each output that nothing else takes to its own surplus target, named after the resource.
- **Designs by key:** each design it tries gets a key, such as `draft:3`. A later design can place it as a component by that key, without writing it out again. Keys last until Star Factory closes: saving is how a design is kept, and it can save a design it tried by its key, without writing it out again.

## What it never does

- It never changes, moves or deletes a plan, component, template or factory you have unless you accept it in Star Factory. Adding asks nothing, since it never replaces anything: a new plan or factory whose name you already have gets a number.
- It never switches the open modpack, the open plan or the screen you are on. When it adds a plan or a factory, you only get a notice.
- It never opens Star Factory or a window by itself.
- It only reads the modpack open in the app.
- While access is off, it reads nothing at all.

## What goes to the AI's service

Assistant access sends nothing over the network: Star Factory talks only to AI apps on this computer, through a channel that only your user account can open, without any network port. The only thing the app itself does online is look for a [newer version](Installation#updates) when it starts, and that sends none of your plans or recipes.

But what an Assistant reads, such as recipes, plan names and figures, becomes part of your conversation. Your AI app sends it to its AI service, as it does with everything you write to it. For Claude Desktop and Claude Code, that is Anthropic. Turn access on only if you are fine with that.

## Turning it on

1. Open **⚙ → Assistant access…**.
2. Tick **Let Assistants use Star Factory**.

It stays on for every modpack, even after a restart, until you untick it.

**Connected now** lists the Assistants connected at the moment, by name. Several can be connected at once, such as Claude Desktop and Claude Code. An Assistant shows up there even while access is off, but it can't read anything then.

## Setting up your AI app

Your AI app starts Star Factory's own program in a mode without any window, which passes its messages on to the open app. Under **Set up an Assistant**, the dialog shows, after **Assistants start**, the path that AI apps start, and copies what each one needs. You do it once. If you move Star Factory, or start it from another file, copy it again.

### Claude Desktop

1. Click **Copy for Claude Desktop**. What you copy looks like this, with the path of your Star Factory:

   ```json
   {
     "mcpServers": {
       "star-factory": {
         "command": "C:\\Users\\you\\AppData\\Local\\Star Factory\\star-factory.exe",
         "args": ["--mcp"]
       }
     }
   }
   ```

2. In Claude Desktop, open **Settings → Developer → Edit Config**. It shows the file `claude_desktop_config.json`: open it with a text editor, such as Notepad on Windows or TextEdit on macOS. Use this button rather than looking for the file yourself: where it is depends on how Claude Desktop was installed.
3. Add what you copied to the file. It usually already has other settings of Claude Desktop: keep them.
   - **Other settings, but no `"mcpServers"`:** paste the lines from `"mcpServers"` to the `}` that closes it just after the file's first `{`, with a comma after them:

     ```
     {
       "mcpServers": {
         "star-factory": {
           "command": "C:\\Users\\you\\AppData\\Local\\Star Factory\\star-factory.exe",
           "args": ["--mcp"]
         }
       },
       "preferences": { … }
     }
     ```

   - **Already a `"mcpServers"`**, because another tool is set up: paste only the `"star-factory"` entry inside it, with a comma after the entry before it:

     ```
     {
       "mcpServers": {
         "another-tool": { … },
         "star-factory": {
           "command": "C:\\Users\\you\\AppData\\Local\\Star Factory\\star-factory.exe",
           "args": ["--mcp"]
         }
       },
       "preferences": { … }
     }
     ```

   - **An empty file:** paste everything.
4. Save the file. Quit Claude Desktop completely, then start it again: closing its window isn't enough. On Windows, right-click its icon near the clock, then **Quit**. On macOS, press `⌘Q` in it.

Star Factory then works in Claude Desktop's chats and in its **Code** tab: the Code tab needs no setup of its own. If Claude Desktop says it can't read its settings when it starts, a comma or a brace is out of place: compare the file with the examples above.

### Claude Code

1. Click **Copy for Claude Code**. It copies a command such as `claude mcp add --scope user star-factory "--" "C:\…\star-factory.exe" --mcp`.
2. Paste it into PowerShell on Windows, or into a terminal on Linux and macOS, and press `Enter`.

Claude Code then finds Star Factory in every folder. Type `/mcp` in Claude Code to see whether it is connected. On Windows, the quotes around `--` are on purpose: without them, PowerShell keeps it for itself.

To set it up again, after you moved Star Factory for example, first remove the old entry:

```sh
claude mcp remove --scope user star-factory
```

### After an update

An AI app reads Star Factory's tools when it connects to it. After you update Star Factory, its new tools show only once the app connects again:

- **Claude Code:** type `/mcp` and reconnect `star-factory`, or start a new session.
- **Claude Desktop:** quit it completely, then start it again.

### Other AI apps

Any app that can start a local MCP server (the "stdio" kind) can use Star Factory. Give it:

- the command: the path shown after **Assistants start**;
- one argument: `--mcp`;
- a name, such as `star-factory`.

Many apps take an entry like Claude Desktop's: **Copy for Claude Desktop** gives you one.

Connectors that an AI service reaches over the internet can't reach Star Factory, since it doesn't listen to the network.

## Using it

Keep Star Factory open, with access on, while you talk to the Assistant. Then ask in your own words, for example:

- "How do I make stainless steel in my pack, with what I can build in HV?"
- "Look at the plan I have open: why does it lack oxygen?"
- "Which line of my factory falls behind?"
- "Design a line that makes 2 steel ingots per second with my Oxygen component, then save it."
- "Put my oil plans in a Refinery folder, and fix the notes of the cracking plan."
- "Try two more copies of the oxygen line in my factory, and propose it if the shortage goes away."

Your AI app may ask you before each tool the Assistant uses. That is a setting of the AI app.

### When an Assistant adds a plan

- A notice appears in the bar at the top of the window, next to the name of the recipe file, such as *Claude Code added Steel line*. **Open** opens the plan. Until you click it, the open plan and your screen stay as they are. The notice stays until you open the plan, close it with **×**, or another one replaces it.
- The plan has a label with the Assistant's name, such as **Claude Desktop** or **Claude Code**. Click that label in the Library to see everything it added.
- The new components it brings come with the plan, with the same label, all together or not at all.
- Its nodes are laid out in columns, from supplies to targets, as **Tidy** (`L`) does. A plan that follows a template is laid out as its template.
- If your Library already has a plan with that name, the new one gets a number, such as *Steel line (2)*. Nothing is replaced.
- If it chose a folder, the plan and its new components are filed there. Folders you don't have yet are made.
- From then on it is your plan: open it, change it, move it or delete it like any other. The Assistant can change it only as it changes any of yours: by asking you first.

A design is saved as it is written, or not at all: one that names something your pack doesn't have, or has a link that doesn't fit, is refused. Unlinked ports, missing inputs and machine setup problems don't stop it: the plan shows them to you, as any plan does.

### When an Assistant creates a factory

- The same notice appears, such as *Claude Code added the Factory North base*. **Open** opens it on the **Factory** screen. Until then, the factory you have open stays open.
- The factory is empty, or a copy of one of yours: its lines with their copies and how they run, what never runs out, **Count what is planned** and its folders. The copy then changes on its own.
- If you already have a factory with that name, the new one gets a number.
- To add lines to it, the Assistant asks you, as for any change to a factory.

### When an Assistant asks to change something

Each time an Assistant wants to change, move or delete something you have, Star Factory asks you, once for all the items of that request. A window shows over every screen, such as *Claude Code asks to change your Library*, or *… asks to change a Factory*. For each item, it says:

- what changes, in words: *Renamed to Hydrogen line*, *Node hydrogen changed*, *Moved from Refinery to Gas*, *Deleted*, *Oxygen: 2 copies instead of 1*…;
- for a deleted plan, the factory lines that build it and the plans that use it;
- for a plan, its results before and after: machines, energy and missing inputs;
- for a factory, its balance before and after: energy, lines that lack something, and shortages.

Click **Accept** to make all the changes at once, or **Decline** to make none. `Esc` doesn't close the window: it waits for your answer. When several questions come, it says how many more follow and shows them one at a time.

**If Star Factory isn't in front,** its icon in the taskbar asks for your attention, so you notice the question while you are in your AI app.

**Take your time.** The Assistant waits about 45 seconds for your answer, because AI apps give up on a call that takes longer. After that it is told that you haven't answered yet. The question stays on screen, and the Assistant can ask Star Factory later what you chose. If Star Factory closes first, the question is gone, and nothing changes.

**If you changed it in the meantime.** The Assistant gives the version of each item it read. If you edited the plan or the factory since, Star Factory refuses the change without asking you, and the Assistant reads it again. If you edit it, or move a plan to another folder, while the question is open, accepting changes nothing, and the Assistant is told why. It is all or nothing: if one plan of a delete can't be deleted, none is.

**Undo.** An accepted change is one step of the undo history, named after the Assistant, such as *Changed Steel line for Claude Code*: in the [Library](Library) for plans, on the **Factory** screen for a factory. If it changed the plan open in the planner, the planner shows the new version at once, and `Ctrl+Z` there goes back too.

What each kind of change does:

- **A changed plan** stays the same item: the factory lines that build it and the plans that place it follow it. A line shows **Plan changed** until you click **I built the change**, as after your own edit. Nodes that stay keep their place on the canvas, and new ones go under the others.
- **A moved plan** only changes folder. Folders you don't have yet are made.
- **A deleted plan** goes as when you delete it yourself: the lines that built it show **Plan deleted**, and **Undo** brings it back with its folder and labels.
- **A factory** can get these changes: add a line (a plan, its copies built and planned, how it runs), change a line's copies or how it runs, remove a line, tick or untick **Never runs out** for a resource, and tick or untick **Count what is planned**. If the **Factory** screen shows another factory, the window says so: *Accepting opens North base on the Factory screen, where it is one step you can undo.* When you accept, the **Factory** screen shows that factory. The screen you are on doesn't change.

Before it proposes changes to a factory, the Assistant can try them on its own and see how the factory would run, without saving anything.

## When something goes wrong

### What the Assistant tells you

The Assistant may say it in its own words.

| The Assistant says | What to do |
|---|---|
| Star Factory isn't open | Start the Star Factory desktop app, check that access is on, then ask again. The Assistant never opens it for you |
| Assistant access is off | Open **⚙ → Assistant access…** and tick **Let Assistants use Star Factory** |
| No modpack is open, or no modpack recipes are open | Open a modpack, or import its recipes with **⚙ → Import recipes…**: see [Importing recipes](Importing-recipes) |
| No plan is open | Open the plan you mean, or tell the Assistant its name |
| The open modpack has no item, fluid, tag, recipe or recipe type "…", or there is no plan or factory with that id | Usually nothing: the Assistant looks for it again. If you are sure your pack has it, your recipe file may be old: run `/starfactory dump` again |
| Nothing was saved: the planner can't take this draft as it is written | Nothing: the Assistant fixes its design and saves it again. Your Library didn't change |
| Nothing was saved: Star Factory's storage is full | Delete plans you no longer need in the [Library](Library), then ask again |
| Star Factory stopped this solve before it ended | Ask it to try again |
| It is waiting for the player | A question is waiting for you in Star Factory: answer it, then tell the Assistant. It asks Star Factory what you chose |
| Nothing was asked: an item changed since it was read | Nothing: you changed it since, so the Assistant reads it again before it asks you |
| You accepted, but nothing changed: it changed while you were asked | You edited the item while the question was open. Ask the Assistant to read it again and propose the change again |
| Star Factory knows no change "…" | Star Factory was closed since it asked you, and the question went with it. Ask it to check the items and ask again |
| Star Factory could not do that, or the planner could not solve this plan | [Report the problem](Troubleshooting#reporting-a-problem), with the message |

Other messages, about what a tool was given, are for the Assistant: it corrects itself.

**The AI app doesn't show Star Factory's tools,** or says that it failed to start. Check that the path after **Assistants start** still exists, or copy the setup again. For Claude Desktop, also check the file: a missing comma or brace breaks it. Then quit the AI app completely and start it again.

### What the dialog tells you

| The dialog says | What it means, and what to do |
|---|---|
| Another Star Factory window answers Assistants | Two Star Factory windows are open, and Assistants use the other one. This one takes over when that one closes |
| Assistants can't reach this window | Restart Star Factory. On Linux or macOS, if the message names a folder in `/tmp` that only this user should open, delete that folder and start Star Factory again. If it goes on, [report the problem](Troubleshooting#reporting-a-problem) |
| Star Factory runs from a folder that changes each time it starts | Linux AppImage: start Star Factory from its AppImage file, then copy again |
| Star Factory runs from a temporary place | macOS: move Star Factory to Applications, open it from there, then copy again |
| The path of Star Factory has characters that an Assistant's settings can't hold | Move Star Factory to a folder with a plainer name, then copy again |
| Star Factory can't tell where it runs from | Set up your AI app by hand, as in [Other AI apps](#other-ai-apps), with the path of the Star Factory program |
| The clipboard refused it | Select the text in the box below it and copy it with `Ctrl+C` (`Cmd+C` on macOS) |

If a notice says that a plan *isn't in the Library any more*, or that a factory *isn't there any more*, it was deleted before you clicked **Open**.
