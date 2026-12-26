*[Version française](Lire-le-bilan)*

# Results and modes

The app recalculates the plan after every change.

## Backward or Forward

The two buttons in the top bar decide which question the plan answers.

| | **Backward** | **Forward** |
|---|---|---|
| Question | "I want this much. What do I need?" | "I have this much. What can I make?" |
| You set | Rates on the targets | Rates on the supplies |
| A target without a rate | Takes whatever arrives | Gets as much as possible |
| A target with a rate | Gets that rate | Its rate is a proportion: all targets with a rate grow together |
| Unlinked inputs | Listed as missing | Need a supply |

In forward mode, give at least one supply a rate, or fix a machine count. Otherwise nothing limits the plan.

**For a plan made for its power**, use forward mode without a target: its generators make as much as they can. In backward mode they only cover what the plan draws, unless you type how many run.

Loops work in both modes, such as a solvent that comes back to the start of the line.

## The top bar

- **Solved:** everything works out.
- **… missing:** some inputs come from nowhere. Click to list them.
- **… not met · Why?:** a rate or machine count you set is impossible. See below.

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

Here, oxygen is held back because the electrolyzer also makes hydrogen, and too little hydrogen is wanted. You can:

- keep the extra hydrogen as an output, or trash it;
- raise the hydrogen target or lower the oxygen one, with **Apply**.

## Surplus: the most common cause

**A linked output can't pile up.** If a machine makes more than its links take, it slows down, as in the game when its output is full. An output with no link never blocks anything.

Two boxes in the **Ports** list of a linked output solve this. They only take what the links leave:

- **Trash surplus** throws it away.
- **Surplus to a target** keeps it as an output of the plan.

Both show the rate and the share of the output they take. A target can also be set to **Only take the surplus**.

In the same way, a linked input only gets what its links bring. If a loop loses a little each time, link a supply to it as well.
