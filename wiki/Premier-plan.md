*[English version](First-plan)*

# Votre premier plan

Ce plan produit 0,5 lingot d'acier par seconde. Les chiffres viennent de [sample-recipes.json](https://github.com/Dyamen1411/star-factory-releases/blob/master/examples/sample-recipes.json) : [importez-le](Importer-les-recettes) pour obtenir les mêmes. Avec votre pack, les étapes sont identiques, mais les chiffres peuvent changer.

## 1. Dire ce que vous voulez

1. Ouvrez **Planner**.
2. Dans le panneau de gauche, cherchez `steel` et cliquez sur **Steel Ingot**.
3. Cliquez sur **+ Target**. Un nœud objectif apparaît. Il prend le plus possible tant que vous ne choisissez pas de débit.
4. Dans le panneau de droite, choisissez **At least**, tapez `0.5` comme débit et appuyez sur Entrée.

## 2. Ajouter la machine

Le panneau de gauche affiche toujours les recettes qui font de l'acier. Cliquez sur la recette **Electric Blast Furnace** qui prend des lingots de fer.

![Les recettes qui font de l'acier](images/picker.png)

Elle se relie seule à l'objectif. Le nœud affiche maintenant **13 × MV · 96.15 %** : il faut 13 fours, occupés 96 % du temps.

## 3. Produire l'oxygène

Les deux points rouges du four sont des entrées que rien n'alimente.

1. Appuyez sur le point rouge à côté d'**Oxygen**, tirez-le vers une zone vide et relâchez. Une fenêtre s'ouvre à cet endroit avec les recettes qui font de l'oxygène.
2. Cliquez sur **Electrolyzer**. La machine est ajoutée et reliée : 8 électrolyseurs LV.

## 4. Fournir le reste

Ouvrez l'onglet **Missing inputs** en bas. Il reste l'eau et les lingots de fer. Cliquez sur **Add supply** pour chacun : un apport (*supply*) est une ressource que vous avez déjà.

![L'onglet des entrées manquantes](images/missing-inputs.png)

## 5. Gérer le sous-produit

Les électrolyseurs font aussi 200 mB/s d'hydrogène. Dans l'onglet **Outputs**, cliquez sur **Make target** pour le garder ou sur **Trash it** pour le jeter.

## 6. Ranger et lire le résultat

Appuyez sur `L` pour ranger les nœuds. Les apports et les objectifs s'alignent sur les ports auxquels ils sont reliés.

![Le plan terminé](images/planner.png)

La barre du haut affiche **Solved**. L'onglet **Summary** donne les totaux : il entre 100 mB/s d'eau et 0,5 lingot de fer par seconde, et 21 machines consomment 1 725 EU/t en moyenne.

## À essayer ensuite

- Cliquez sur le four et regardez **Tier options** en bas du panneau de droite. En HV, 7 fours font le travail de 13, pour 2 850 EU/t au lieu de 1 500.
- Passez **Rate** à **/min** dans la barre du haut.
- `Ctrl+Z` annule n'importe quelle action.

Le plan s'enregistre tout seul. La suite : [Construire un plan](Construire-un-plan).
