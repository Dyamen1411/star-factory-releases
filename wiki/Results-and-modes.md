*[Version française](Lire-le-bilan)*

# Results and modes

The app recalculates the plan after every change.

<a name="limits"></a>

## What you ask of supplies and targets

Click a supply or a target to choose what it asks for. You can set both ends of a line at once: "I bring exactly 10 iron, and I want at least 2 steel."

| Supply | What it means |
|---|---|
| **No limit** | The plan takes what it needs |
| **At most** | The plan can't take more than this rate |
| **Exactly** | All of this rate has to be used up |

| Target | What it means |
|---|---|
| **At least** | This rate, or more when the supplies bring more |
| **Exactly** | This rate, never more |
| **As much as possible** | Up to what the supplies allow |
| **Only the surplus** | What the other links leave |

![A supply that has to be used up, and a target that gets more than it asks for](images/limits.png)

The title of each node sums it up: `≤` at most, `≥` at least, `=` exactly. A target that gets more than it asks for shows the extra, like **(+8)**.

- **Keep proportions** between several targets set to **As much as possible** with their **Share**: shares of 2 and 1 give twice as much of the first.
- **A new target takes as much as possible.** On a machine that already runs, it takes only the surplus. An output of a component starts at a trial rate.
- **As much as possible needs a limit somewhere:** give a supply a rate, or fix a machine count. The machines of such a target need a supply on each input.
- **When you ask for too much,** targets with a rate come first, then the supplies to use up. **Why?** names what can't go together.
- **Without any target,** or with only surplus ones, the plan uses its limited supplies as far as they go. Its generators then make as much power as they can. Otherwise they only cover what the plan draws, unless you type how many run.

Loops work too, such as a solvent that comes back to the start of the line, or a machine that [feeds itself](Building-a-plan#linking-machines).

**Plans made before this version** open with the same figures. The **Backward** and **Forward** buttons are gone: what they meant is now set on each target.

### Top-up supplies

A supply costs the plan nothing, so when it brings the same thing as your own machines, the plan takes it from the supply first. Tick **Top-up only** on the supply to turn that around: the plan uses it only for what its machines can't make. They run first, machines with a set count are used in full, and the supply covers the rest.

In a [component](Components-and-factory#components), a top-up supply makes that input a top-up too: the plan that places the component fills it last, from its own supplies or links, so the machines inside run first.

## The top bar

- **Solved:** everything works out.
- **… missing:** some inputs come from nowhere. Click to list them.
- **… not met · Why?:** a rate or machine count you set is impossible. See below.
- **Not solved:** the plan could not be worked out, or took more than 5 seconds. The figures on screen are the ones from before your last change; hover over the message to see why.

**Rate** switches between seconds, minutes and hours, and **Energy** between EU, RF and FE.

## The results panel

| Tab | What it shows |
|---|---|
| **Summary** | Inputs, outputs and energy at a glance |
| **Missing inputs** | What nothing provides, with **Pick recipe…** and **Add supply** |
| **Outputs** | Targets and byproducts, with **Make target** and **Trash it** |
| **Expected byproducts** | [Chance outputs](Machines-and-power#chance-outputs) nothing uses, on average |
| **Voided** | What is thrown away |
| **Energy** | Power by tier, machine by machine, and the balance with your generators |
| **Requirements** | Coils, cleanrooms, research and computation (CWU/t) to have ready |
| **Not met** | Only when a setting is impossible |

Click a machine in **Energy** or **Requirements** to find it on the canvas.

<a name="why"></a>

## "Why?": when the plan can't do what you ask

Click **Why?** in the top bar. The app names what gets in the way, shows it in red on the canvas and offers changes that would each solve it.

![Why a target is not met](images/why.png)

Here, oxygen is held back because the electrolyzer also makes hydrogen, and exactly 50 mB/s of hydrogen is wanted. You can:

- keep the extra hydrogen as an output, or trash it;
- set the hydrogen target to **At least**;
- raise the hydrogen target or lower the oxygen one, with **Apply**.

## Surplus: the most common cause

**A linked output can't pile up.** If a machine makes more than its links take, it slows down, as in the game when its output is full. An output with no link never blocks anything.

Two boxes in the **Ports** list of a linked output solve this. They only take what the links leave:

- **Trash surplus** throws it away.
- **Surplus to a target** keeps it as an output of the plan.

Both show the rate and the share of the output they take. A target can also be set to **Only the surplus**.

In the same way, a linked input only gets what its links bring. If a loop loses a little each time, link a supply to it as well.
