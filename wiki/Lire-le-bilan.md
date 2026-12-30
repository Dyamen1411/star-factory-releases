*[English version](Results-and-modes)*

# Lire le bilan

L'application recalcule le plan après chaque modification.

<a name="limits"></a>

## Ce que vous demandez aux apports et aux objectifs

Cliquez sur un apport ou un objectif pour choisir ce qu'il demande. Vous pouvez régler les deux bouts d'une ligne à la fois : « J'apporte exactement 10 fers, et je veux au moins 2 aciers. »

| Apport | Signification |
|---|---|
| **No limit** (sans limite) | Le plan prend ce qu'il lui faut |
| **At most** (au plus) | Le plan ne peut pas dépasser ce débit |
| **Exactly** (exactement) | Tout ce débit doit être consommé |

| Objectif | Signification |
|---|---|
| **At least** (au moins) | Ce débit, ou plus si les apports donnent plus |
| **Exactly** (exactement) | Ce débit, jamais plus |
| **As much as possible** (le plus possible) | Autant que les apports le permettent |
| **Only the surplus** (seulement le surplus) | Ce que laissent les autres liens |

![Un apport à consommer entièrement, et un objectif qui reçoit plus que demandé](images/limits.png)

Le titre de chaque nœud le résume : `≤` au plus, `≥` au moins, `=` exactement. Un objectif qui reçoit plus que demandé affiche le supplément, par exemple **(+8)**.

- **Pour garder des proportions** entre plusieurs objectifs réglés sur **As much as possible**, donnez-leur une part (**Share**) : des parts de 2 et 1 donnent deux fois plus du premier.
- **Un nouvel objectif prend le plus possible.** Sur une machine qui tourne déjà, il ne prend que le surplus. Une sortie de composant commence avec un débit d'essai.
- **As much as possible a besoin d'une limite quelque part :** donnez un débit à un apport, ou fixez un nombre de machines. Les machines d'un tel objectif ont besoin d'un apport sur chaque entrée.
- **Quand vous en demandez trop,** les objectifs qui ont un débit passent d'abord, puis les apports à consommer entièrement. **Why?** dit ce qui est incompatible.
- **Sans objectif,** ou avec seulement des objectifs de surplus, le plan utilise ses apports limités au maximum. Ses générateurs produisent alors le plus de courant possible. Sinon, ils couvrent seulement ce que le plan consomme, sauf si vous tapez combien en faire tourner.

Les boucles fonctionnent aussi, par exemple un solvant qui revient au début de la ligne, ou une machine qui [s'alimente elle-même](Construire-un-plan#relier-les-machines).

**Les plans faits avant cette version** s'ouvrent avec les mêmes chiffres. Les boutons **Backward** et **Forward** ont disparu : leur rôle se règle maintenant sur chaque objectif.

### Apports d'appoint

Un apport ne coûte rien au plan : quand il fournit la même chose que vos propres machines, le plan le prend d'abord dans l'apport. Cochez **Top-up only** (appoint seulement) sur l'apport pour inverser cela : le plan ne s'en sert que pour ce que ses machines ne peuvent pas fabriquer. Elles tournent d'abord, les machines dont le nombre est fixé sont utilisées en entier, et l'apport couvre le reste.

Dans un [composant](Composants-et-usine#composants), un apport d'appoint fait aussi de cette entrée un appoint : le plan qui pose le composant la remplit en dernier, avec ses propres apports ou ses liens, pour que les machines à l'intérieur tournent d'abord.

## La barre du haut

- **Solved :** tout fonctionne.
- **… missing :** des entrées ne viennent de nulle part. Cliquez pour les voir.
- **… not met · Why? :** un débit ou un nombre de machines que vous avez réglé est impossible. Voir plus bas.
- **Not solved :** le plan n'a pas pu être calculé, ou demandait plus de 5 secondes. Les chiffres affichés sont ceux d'avant votre dernière modification ; survolez le message pour savoir pourquoi.

**Rate** choisit entre secondes, minutes et heures, et **Energy** entre EU, RF et FE.

## Le panneau de résultats

| Onglet | Contenu |
|---|---|
| **Summary** | Entrées, sorties et énergie en un coup d'œil |
| **Missing inputs** | Ce que rien ne fournit, avec **Pick recipe…** et **Add supply** |
| **Outputs** | Objectifs et sous-produits, avec **Make target** et **Trash it** |
| **Expected byproducts** | Les [sorties aléatoires](Machines-et-courant#sorties-aléatoires) inutilisées, en moyenne |
| **Voided** | Ce qui est jeté |
| **Energy** | Le courant par tier, machine par machine, et l'équilibre avec vos générateurs |
| **Requirements** | Bobines, salles blanches, recherches et calcul (CWU/t) à prévoir |
| **Not met** | Seulement quand un réglage est impossible |

Cliquez sur une machine dans **Energy** ou **Requirements** pour la retrouver sur le canevas.

<a name="why"></a>

## « Why? » : quand le plan ne peut pas faire ce que vous demandez

Cliquez sur **Why?** dans la barre du haut. L'application dit ce qui bloque, le montre en rouge sur le canevas et propose des changements. Un seul d'entre eux suffit.

![Pourquoi un objectif n'est pas atteint](images/why.png)

Ici, l'oxygène est freiné parce que l'électrolyseur fait aussi de l'hydrogène, et que l'objectif demande exactement 50 mB/s d'hydrogène. Vous pouvez :

- garder l'hydrogène en trop comme sortie (**Keep it as an output**) ou le jeter (**Trash the surplus**) ;
- régler l'objectif d'hydrogène sur **At least** ;
- augmenter l'objectif d'hydrogène ou baisser celui d'oxygène, avec **Apply**.

## Le surplus, cause la plus fréquente

**Une sortie reliée ne peut pas s'accumuler.** Si une machine produit plus que ce que prennent ses liens, elle ralentit, comme en jeu quand sa sortie est pleine. Une sortie sans lien ne bloque jamais rien.

Deux cases, dans la liste **Ports** d'une sortie reliée, règlent ce problème. Elles ne prennent que ce que les liens laissent :

- **Trash surplus** le jette.
- **Surplus to a target** le garde comme sortie du plan.

Les deux affichent le débit et la part de la sortie qu'elles prennent. Un objectif peut aussi être réglé sur **Only the surplus** (seulement le surplus).

De même, une entrée reliée ne reçoit que ce que ses liens apportent. Si une boucle perd un peu à chaque tour, reliez-lui aussi un apport.
