*[English version](Results-and-modes)*

# Lire le bilan

L'application recalcule le plan après chaque modification.

## Backward ou Forward

Les deux boutons de la barre du haut choisissent la question à laquelle le plan répond.

| | **Backward** | **Forward** |
|---|---|---|
| Question | « J'en veux tant. Que me faut-il ? » | « J'ai tant. Que puis-je produire ? » |
| Vous réglez | Les débits des objectifs | Les débits des apports |
| Un objectif sans débit | Prend ce qui arrive | Reçoit le plus possible |
| Un objectif avec un débit | Reçoit ce débit | Son débit est une proportion : tous les objectifs qui en ont un augmentent ensemble |
| Entrées non reliées | Listées comme manquantes | Ont besoin d'un apport |

En mode **Forward**, donnez un débit à au moins un apport, ou fixez un nombre de machines. Sinon, rien ne limite le plan.

**Pour un plan fait pour produire du courant**, utilisez le mode **Forward** sans objectif : ses générateurs produisent le plus possible. En mode **Backward**, ils couvrent seulement ce que le plan consomme, sauf si vous tapez combien en faire tourner.

Les boucles fonctionnent dans les deux modes, par exemple un solvant qui revient au début de la ligne.

## La barre du haut

- **Solved :** tout fonctionne.
- **… missing :** des entrées ne viennent de nulle part. Cliquez pour les voir.
- **… not met · Why? :** un débit ou un nombre de machines que vous avez réglé est impossible. Voir plus bas.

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

Ici, l'oxygène est freiné parce que l'électrolyseur fait aussi de l'hydrogène, et que trop peu d'hydrogène est demandé. Vous pouvez :

- garder l'hydrogène en trop comme sortie (**Keep it as an output**) ou le jeter (**Trash the surplus**) ;
- augmenter l'objectif d'hydrogène ou baisser celui d'oxygène, avec **Apply**.

## Le surplus, cause la plus fréquente

**Une sortie reliée ne peut pas s'accumuler.** Si une machine produit plus que ce que prennent ses liens, elle ralentit, comme en jeu quand sa sortie est pleine. Une sortie sans lien ne bloque jamais rien.

Deux cases, dans la liste **Ports** d'une sortie reliée, règlent ce problème. Elles ne prennent que ce que les liens laissent :

- **Trash surplus** le jette.
- **Surplus to a target** le garde comme sortie du plan.

Les deux affichent le débit et la part de la sortie qu'elles prennent. Un objectif peut aussi être réglé sur **Only take the surplus** (ne prendre que le surplus).

De même, une entrée reliée ne reçoit que ce que ses liens apportent. Si une boucle perd un peu à chaque tour, reliez-lui aussi un apport.
