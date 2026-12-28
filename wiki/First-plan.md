*[Version française](Premier-plan)*

# Your first plan

This plan makes 0.5 steel ingots per second. The numbers below come from [sample-recipes.json](https://github.com/Dyamen1411/star-factory-releases/blob/master/examples/sample-recipes.json), so [import it](Importing-recipes) to get the same ones. With your own pack the steps are the same, but the numbers may differ.

## 1. Say what you want

1. Open **Planner**.
2. In the left panel, search for `steel` and click **Steel Ingot**.
3. Click **+ Target**. A target node appears. It takes as much as possible until you choose a rate.
4. In the panel on the right, choose **At least**, type `0.5` as the rate and press Enter.

## 2. Add the machine

The left panel still lists the recipes that make steel. Click the **Electric Blast Furnace** recipe that takes iron ingots.

![Recipes that make steel](images/picker.png)

It links itself to the target. The node now shows **13 × MV · 96.15 %**: you need 13 furnaces, and they are busy 96 % of the time.

## 3. Make the oxygen

The two red dots on the furnace are inputs that nothing provides.

1. Press the red dot next to **Oxygen**, drag it into empty space and let go. A window opens there with the recipes that make oxygen.
2. Click **Electrolyzer**. It is added and linked: 8 LV electrolyzers.

## 4. Supply the rest

Open the **Missing inputs** tab at the bottom. Water and iron ingots are left. Click **Add supply** for each: a supply is something you already have.

![The missing inputs tab](images/missing-inputs.png)

## 5. Deal with the byproduct

The electrolyzers also make 200 mB/s of hydrogen. In the **Outputs** tab, click **Make target** to keep it, or **Trash it** to throw it away.

## 6. Tidy up and read the result

Press `L` to arrange the nodes. Supplies and targets line up with the ports they are linked to.

![The finished plan](images/planner.png)

The top bar says **Solved**. The **Summary** tab gives the totals: 100 mB/s of water and 0.5 iron ingots per second go in, 21 machines draw 1,725 EU/t on average.

## Try this next

- Click the blast furnace and look at **Tier options** at the bottom of the right panel. At HV, 7 furnaces do the job of 13, for 2,850 EU/t instead of 1,500.
- Change **Rate** to **/min** in the top bar.
- Press `Ctrl+Z` to undo anything.

The plan is saved by itself. Next: [Building a plan](Building-a-plan).
