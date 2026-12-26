*[English version](Machines-and-power)*

# Machines et courant

Cliquez sur une machine pour voir ses réglages dans le panneau de détails. Seuls ceux qui la concernent sont affichés.

![Réglages d'une machine et choix du tier](images/machine-settings.png)

## Choisir un tier

- **Voltage tier** règle le tier d'une machine d'un seul bloc. Celui des multiblocs vient de leurs [trappes d'énergie](#trappes-dénergie).
- **Tier options** montre tous les tiers possibles, avec le nombre de machines, les EU/t moyens et les ampères pour le débit actuel. `▲ machines` signale le moins de machines, et `▼ energy` le moins d'énergie. Cliquez sur une ligne pour l'utiliser.
- **Suggest tiers for every machine**, dans les réglages du plan, applique **Fewest machines** (moins de machines) ou **Lowest energy** (moins d'énergie) à tout le plan. Cliquez sur une zone vide du canevas pour voir les réglages du plan.
- **Max unlocked tier**, au même endroit, limite ces deux outils à ce que vous pouvez construire. Il replie aussi les recettes au-dessus dans la fenêtre des recettes.
- **Place machines at** (poser les machines en), au même endroit, est le tier des machines que vous ajoutez ensuite, ou plus haut si leur recette l'exige. **Recipe's tier** prend le plus bas possible. Les générateurs s'arrêtent au plus haut tier où ils existent. Les machines déjà dans le plan gardent le leur, et un nouveau plan reprend ces deux réglages.

Quand une machine fait plusieurs recettes, ses réglages doivent convenir à toutes :

- **Les choix qui ne marchent pas sont grisés**, avec la raison, comme `needs EV` (il faut EV). Les tiers marqués `not unlocked` (pas débloqué) dépassent votre **Max unlocked tier**. Vous pouvez quand même les choisir, pour prévoir la suite.
- **Ce qui dépend d'un changement s'adapte.** Si un tier plus bas rend la bobine trop froide, ou si moins de trappes ne suffisent plus, la bobine ou le tier des trappes monte. Ce que vous avez choisi ne baisse jamais.
- **Ce qui ne peut pas marcher est écrit en rouge** sur la machine et dans ses détails. Un plan enregistré s'ouvre exactement comme il était, donc un ancien plan peut montrer un tel problème. Changer n'importe quel réglage de la machine corrige ce qui peut l'être.
- **Si une de ses recettes n'est plus dans votre fichier de recettes**, ses réglages sont bloqués jusqu'à ce que vous retiriez cette recette de la machine ou importiez un fichier qui la contient.

## Overclock

Une machine au-dessus du tier de la recette fait des overclocks. Chacun multiplie les EU/t par 4 et divise le temps par 2, ou par 4 sur les machines à overclock parfait. Les recettes ULV ont un overclock de moins.

**Overclock** commence par ce que fait la machine dans votre pack. Vous pouvez imposer **Standard**, **Perfect** (parfait) ou **None** (aucun).

## Bobines

- **Electric Blast Furnace et machines semblables :** la bobine doit être assez chaude. Celles qui sont trop froides ne peuvent pas être choisies. Au-dessus de MV, chaque tier ajoute 100 K. Chaque tranche de 900 K au-dessus de la température de la recette économise 5 % d'énergie, et chaque tranche de 1 800 K rend un overclock parfait.
- **Cracker, Pyrolyse Oven, Large Chemical Reactor :** toutes les bobines conviennent, et les meilleures économisent de l'énergie ou du temps. La liste indique le bonus de chacune.
- **Multi Smelter :** la bobine fixe le nombre d'objets fondus à la fois.

Les bobines de votre pack sont lues dans le fichier de recettes.

## Trappes d'énergie

Pour les multiblocs, indiquez le nombre de trappes **par machine**, leur tier et leur ampérage (2, 4, 16 ou 64 A). L'application dit alors quelles recettes la machine accepte, jusqu'où elle fait des overclocks et combien d'ampères elle peut tirer.

Exemple : deux trappes LV 2 A font tourner une recette MV, et tirent jusqu'à 4 A de LV. Quand un tier est trop bas mais que plus de trappes suffiraient, la liste dit combien : `needs EV, or 2 × HV` (il faut EV, ou 2 × HV).

## Parallèles

**Parallels per machine** est le réglage d'une trappe de parallélisme, ou les parallèles propres à un multibloc. Le nombre réel peut être plus bas, car la tension et les ressources qui arrivent le limitent. Le panneau le signale alors.

## Utiliser une autre machine

Beaucoup de recettes peuvent tourner sur un multibloc de votre pack, comme la fonte sur le Multi Smelter. S'il y a un choix, une liste **Machine** apparaît.

Un **⚠** sur un nœud signale une règle de la machine que l'application ne connaît pas ou ne compte pas. Passez la souris dessus pour la lire. Il signale aussi une machine qui ne peut pas faire une de ses recettes. Pour une règle inconnue, réglez le tier, l'overclock et les parallèles à la main.

## Sorties aléatoires

Un pourcentage jaune, comme `~10 %`, signale une sortie qui n'est pas produite à chaque fois. La chance affichée est celle au tier de la machine.

- **Non reliée,** elle figure dans **Expected byproducts** et rien n'en dépend.
- **Reliée,** elle compte à son débit moyen, et l'application ajoute assez de machines pour atteindre ce que vous demandez.

Une entrée peut aussi avoir un pourcentage, comme la poudre d'os de la Crop Greenhouse : elle n'est pas consommée à chaque fois. Elle compte à son débit moyen. Dans Star Technology, les tiers supérieurs en consomment souvent moins.

## Générateurs

Quand la recherche est vide, le panneau de gauche liste toutes les machines qui produisent du courant sous **Make power**, et les chaudières sous **Make steam**. Cliquez sur l'une d'elles, puis sur son combustible. Vous pouvez aussi chercher un combustible, ou un générateur par son nom.

- **Combien :** laissez **Generators running** vide pour en avoir assez pour la consommation moyenne du plan. Tapez un nombre pour en faire tourner exactement autant.
- **Grandes turbines :** choisissez le porte-rotor, et recopiez la puissance et l'efficacité du rotor depuis son infobulle en jeu. L'application suppose qu'il tourne à pleine vitesse.
- **Moteurs à combustion et générateurs propres au pack :** choisissez un boost, comme l'oxygène. Le lubrifiant et les fluides de boost deviennent des entrées du nœud.
- **Compound Generator** (Star Technology) : choisissez le nombre de tranches (*slices*).
- **Lapidary Dynamo** (Thermal) : voir [plus bas](#dynamos-lapidaires).

L'onglet **Energy** compare alors, pour chaque tier, les EU produits et consommés. Seul le total doit s'équilibrer, car les transformateurs déplacent le courant entre les tiers.

## Dynamos lapidaires

Cliquez sur **Lapidary Dynamo** sous **Make power**, puis choisissez la gemme à brûler. Un nœud brûle une seule sorte de gemme, que vous pouvez relier à votre propre production. Les dynamos demandent des recettes exportées avec un script récent : s'il n'y en a pas, [refaites l'export](Importer-les-recettes).

- **Augments** (améliorations) : remplissez les emplacements comme en jeu. Toutes les dynamos du nœud reçoivent les mêmes. Seule la meilleure amélioration **× power** compte. Les effets des autres se cumulent.
- **Combien :** laissez **Dynamos running** vide pour couvrir la consommation moyenne du plan, ou tapez un nombre.
- **One Dynamo** et **One fuel item** donnent les EU/t d'une dynamo, ce que rapporte une gemme et combien de temps elle dure. Une dynamo brûle au plus une gemme par tick, ce qui limite sa puissance.

Les dynamos n'ont pas de tier : l'onglet **Energy** leur donne une ligne à part. Elles produisent des RF, affichés en EU au taux de votre pack. La conversion en jeu reste à votre charge.

## Chaudières

Cherchez `steam` ou un combustible. Le nœud prend le combustible et l'eau et fait de la vapeur, selon les réglages de votre pack. Les chaudières sont comptées chaudes et à plein régime.

## Lire les chiffres d'énergie

- **Avg** est la consommation moyenne, avec des machines parfois à l'arrêt. **Peak** suppose que toutes tournent en même temps.
- **Amps** suppose aussi que toutes tournent, au tier où le courant est tiré : celui de la machine ou de ses trappes.
- **Energy**, dans la barre du haut, passe des EU aux RF ou aux FE. **EU → RF/FE ratio**, dans les réglages du plan, fixe la conversion (4 par défaut).

Ces règles viennent du code de GregTech, tel que fourni avec Star Technology. Ce qui n'est pas compté est listé dans [Questions et solutions](Questions-et-solutions#ce-que-lapplication-ne-compte-pas).
