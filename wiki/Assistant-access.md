*[Version française](Acces-des-assistants)*

# Assistant access

With **Assistant access**, an AI app on your computer, such as **Claude Desktop** or **Claude Code**, can use Star Factory for you. Ask it how to make something in your pack, or to size a line: it reads your pack's own recipes, tries its design in the planner and adds the plan to your [Library](Library). Star Factory calls such an AI app an **Assistant**.

It is in the desktop app only: the [web version](Installation#web-version) doesn't have it. It is off until you turn it on.

## What an Assistant can do

Once access is on, an Assistant can:

- **read the open modpack:** its recipes, with their machine, EU/t, duration, chances and circuit, the items and fluids by the names you use, and tags such as `#forge:oxygen`;
- **read what you made:** every plan, component and template of the Library with its results, the plan open on screen, and your factories with their balance;
- **try designs:** it describes a plan, and the planner solves it as the editor would. It gets the machines, the power, and what is missing or left unlinked. Nothing is saved;
- **add new plans** to your Library: plans, components and templates.

### Its tools

Your AI app shows these names when the Assistant uses them.

| Tool | What it gives the Assistant |
|---|---|
| `get_modpack` | The open modpack's name, its recipe types, and the **Max unlocked tier** of the plan open on screen |
| `find_resources` | The items, fluids and tags whose name or id has the words it asks for |
| `search_recipes` | The recipes that make or take something, or of one recipe type, up to a tier, one page at a time |
| `get_recipe` | One recipe in full: machines, tier, EU/t, duration, inputs and outputs with their chances, circuit, and conditions such as the coil temperature |
| `list_plans` | Every item of the Library: its name, its kind (plan or component, template or not), its folder and its labels |
| `list_factories` | Your factories, and which one the **Factory** screen shows |
| `get_factory` | One factory as its screen shows it: its lines with their load and pace, the balance of each resource, shared inputs, chance outputs and power |
| `get_plan` | A plan of the Library, or the plan open on screen, with its results and problems |
| `solve_draft` | The results and problems of a plan it describes. Nothing is saved |
| `save_plan` | Adds a plan it describes to the Library, as a new plan |

Figures are always per second, in EU/t, ticks and mB, whatever units you chose in the app. The Assistant converts them for you.

### Designs that use your parts

A design can place your [components](Components-and-factory#components) as you do in the editor, adapting, in whole copies or in a fixed number of copies, and your [templates](Components-and-factory#templates) for the materials it chooses. It can bring new components with it, be a component or a template itself, or be a plan that follows a template.

The planner tells the Assistant what is wrong with its design:

- inputs and outputs it left unlinked, and inputs that would be missing;
- recipes, items, fluids, machines or materials your pack doesn't have, with those it may have meant;
- settings the machines can't run the recipe with;
- a component placed inside itself, and materials a template lacks a step for.

The planner never links two ports by itself: a guessed link would hide a mistake. The Assistant fixes its design until it works, then saves it.

## What it never does

- It never changes, replaces or deletes a plan, component, template or factory you have.
- It never switches the open modpack, the open plan or the screen you are on. When it adds a plan, you only get a notice.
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

Your AI app may ask you before each tool the Assistant uses. That is a setting of the AI app.

### When an Assistant adds a plan

- A notice appears in the bar at the top of the window, next to the name of the recipe file, such as *Claude Code added Steel line*. **Open** opens the plan. Until you click it, the open plan and your screen stay as they are. The notice stays until you open the plan, close it with **×**, or another one replaces it.
- The plan has a label with the Assistant's name, such as **Claude Desktop** or **Claude Code**. Click that label in the Library to see everything it added.
- The new components it brings come with the plan, with the same label, all together or not at all.
- Its nodes are laid out in columns, from supplies to targets, as **Tidy** (`L`) does. A plan that follows a template is laid out as its template.
- If your Library already has a plan with that name, the new one gets a number, such as *Steel line (2)*. Nothing is replaced.
- From then on it is your plan: open it, change it, move it or delete it like any other. The Assistant can't change it.

A design is saved as it is written, or not at all: one that names something your pack doesn't have, or has a link that doesn't fit, is refused. Unlinked ports, missing inputs and machine setup problems don't stop it: the plan shows them to you, as any plan does.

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

If a notice says that a plan *isn't in the Library any more*, it was deleted before you clicked **Open**.
