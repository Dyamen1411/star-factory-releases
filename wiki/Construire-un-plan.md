*[English version](Building-a-plan)*

# Construire un plan

## L'écran

- **À gauche :** le panneau des recettes, pour chercher et ajouter. `R` l'affiche ou le masque.
- **Au milieu :** le canevas, avec vos nœuds et vos liens.
- **À droite :** les détails de la sélection, ou les réglages du plan si rien n'est sélectionné. `I` l'affiche ou le masque.
- **En bas :** les résultats. Cliquez à nouveau sur l'onglet ouvert pour replier le panneau.

Tirez les bordures entre les panneaux pour changer leur taille.

**Help**, dans le menu **⚙** en haut à droite, ouvre ce wiki dans votre navigateur. Les petits **?** ronds ouvrent la page qui explique ce qui se trouve à côté. Si votre système est en français, ce sont les pages françaises qui s'ouvrent.

## Les nœuds

| Nœud | Ce que c'est |
|---|---|
| **Recipe** (recette) | Un groupe de machines qui font une recette |
| **Supply** (apport) | Une ressource que vous avez déjà. Laissez-la sans limite, ou réglez combien le plan [peut ou doit en prendre](Lire-le-bilan#limits) |
| **Target** (objectif) | Ce que vous voulez obtenir. Donnez un débit, ou demandez [le plus possible ou seulement le surplus](Lire-le-bilan#limits) |
| **Trash** (poubelle) | Jette ce qui y est relié. **Add trash node** est dans le panneau des recettes |
| **Component** (composant) | Une partie que vous réutilisez dans plusieurs plans, posée comme un seul nœud (voir [Composants](Composants-et-usine#composants)) |

Sur un nœud de recette, les entrées sont à gauche et les sorties à droite. `13 × MV · 96.15 %` se lit : 13 machines en MV, occupées à 96 %. `1 OC` signifie un overclock, et `C2` un circuit programmé réglé sur 2. Une ligne comme *needs … (per machine)* indique ce que la machine garde, par exemple un moule. Le nombre de machines est toujours arrondi au-dessus.

En dézoomant, les nœuds n'affichent plus que leur produit, le nombre de machines et le tier.

## Trouver une recette

Le panneau de gauche a quatre onglets, chacun avec sa recherche et ses filtres **Inputs** et **Outputs** : **Recipes** pour tout, **Power** pour les [générateurs](Machines-et-courant#générateurs), **Steam** pour les chaudières et **Components** pour vos composants et vos [templates](Composants-et-usine#templates). Dans **Recipes** :

- **Cherchez** par nom ou par identifiant (`N` place le curseur dans le champ), puis cliquez sur un objet, un fluide ou une machine. Pour un objet ou un fluide, **Made by** montre les recettes qui le produisent et **Used in** celles qui l'utilisent.
- **Inputs** (entrées) et **Outputs** (sorties) gardent les recettes qui utilisent ou produisent ce que vous choisissez, plusieurs éléments à la fois. Ils marchent comme dans [la fenêtre des recettes](#la-fenêtre-des-recettes), et aussi sans recherche.
- Quand plusieurs machines apparaissent, une liste permet de n'en garder qu'une. Le nombre est celui des recettes que les filtres lui laissent.
- **+ Supply** et **+ Target** ajoutent la ressource cherchée au plan. Un objectif se relie seul aux machines qui la produisent, ou à la prochaine que vous ajoutez.

L'écran **Recipes** a les mêmes filtres, choix de la machine compris, et sert à explorer : cliquez sur un ingrédient pour voir ses recettes, et sur **←** pour revenir.

![L'écran Recipes](images/recipes.png)

## Relier les machines

- **Tirez d'un port à un autre** pour les relier.
- **Tirez d'une entrée vers le vide** pour choisir une recette qui la produit, dans la [fenêtre des recettes](#la-fenêtre-des-recettes). Si quelque chose dans le plan la produit déjà, la fenêtre propose d'abord de le relier.
- **Tirez d'une sortie vers le vide** pour choisir une recette qui l'utilise, en faire un objectif ou la jeter.
- **Déposez une sortie sur une machine** (sur le nœud, pas sur un port) pour l'y relier. Au besoin, une recette adaptée de cette machine est ajoutée au nœud.
- **Une machine peut s'alimenter elle-même,** comme le jeu le permet : tirez d'une de ses sorties vers une de ses propres entrées. Le lien fait une boucle sous la carte. Servez-vous-en quand les mêmes machines fabriquent quelque chose puis le traitent, par exemple un Large Chemical Reactor dont le produit revient dans sa propre entrée.

La liste **Ports** du panneau de détails fait la même chose avec des boutons. La machine reste sélectionnée quand vous lui ajoutez un apport ou un objectif : vous pouvez continuer avec ses autres ports.

Certaines entrées acceptent plusieurs objets, par exemple n'importe quelle poudre de fer. C'est le lien qui décide lequel est utilisé.

### La fenêtre des recettes

Elle s'ouvre là où vous lâchez le lien, et aussi depuis les boutons des panneaux.

- **Les quatre onglets** sont ceux du panneau de gauche, pour cet objet ou ce fluide seulement : toutes les recettes, les générateurs, les chaudières, et vos composants qui le produisent ou l'utilisent. Le nombre indique combien correspondent à vos filtres. Dans **Power** et **Steam**, les boutons de machines choisissent celle qui est posée.
- **Inputs** (entrées) et **Outputs** (sorties) gardent les recettes qui utilisent ou produisent ce que vous choisissez. Cliquez sur une suggestion, ou tapez quelques lettres puis `Entrée`. Vous pouvez en choisir plusieurs de chaque côté : une recette doit les avoir toutes. Le nombre est celui des recettes restantes. Cliquez sur un filtre choisi pour l'enlever.
- **Les boutons de machines** n'en gardent qu'une. Le nombre est celui des recettes que vos filtres lui laissent ; une machine qui n'en a plus est grisée.
- **Up to** (jusqu'à) replie en fin de liste les recettes au-dessus d'un tier. C'est le **Max unlocked tier** du plan. Si toutes les recettes trouvées sont au-dessus, la fenêtre le dit : cliquez sur la ligne repliée pour les voir.
- **Place at** (poser en) est le tier des machines que vous ajoutez, voir [Choisir un tier](Machines-et-courant#choisir-un-tier).
- **L'étoile** marque votre recette préférée pour cet objet ou ce fluide, dans tous les plans du modpack. Elle passe en premier, puis viennent les recettes que vos plans utilisent déjà.
- **Au clavier :** `↑` et `↓` choisissent une recette, `Entrée` l'ajoute, `Tab` passe des entrées aux sorties, `Retour arrière` enlève le dernier filtre, `←` et `→` changent de machine quand rien n'est tapé, `Échap` ferme.

**Gardez `Ctrl` enfoncé en lâchant un lien** pour ajouter votre recette préférée sans ouvrir la fenêtre, ou la seule recette possible. S'il y a un choix à faire, la fenêtre s'ouvre.

### Partager une sortie entre plusieurs liens

Une sortie peut alimenter plusieurs liens. Cliquez sur un lien et choisissez son **Stream** :

- **Automatic :** l'application décide.
- **Set rate :** exactement ce débit.
- **Remainder :** ce que les autres laissent. Un seul par sortie.

## Modifier une machine

- **Change recipe…** remplace la recette et garde les liens encore valables.
- **Add recipe to this machine…** fait tourner plusieurs recettes sur les mêmes machines, par exemple un groupe de fours pour cinq minerais. Leurs temps de travail s'additionnent en un seul nombre de machines. Les recettes qui utilisent un sous-produit du plan viennent en premier.
- **Fixed machine count** limite le nombre de machines.

Pour les tiers, les bobines et le reste, voir [Machines et courant](Machines-et-courant).

## Organiser le canevas

- **Maj + clic** ajoute un nœud à la sélection, et **Maj + glisser** sélectionne un rectangle. Vous pouvez ensuite les déplacer, les dupliquer (`Ctrl+D`), les [copier](#copier-couper-et-coller) ou les supprimer ensemble.
- `L` range le plan de gauche à droite. `F` le cadre dans la vue.
- `Ctrl+Z` annule et `Ctrl+Maj+Z` rétablit toute modification du plan ouvert. Chaque onglet garde son historique jusqu'à sa fermeture.

### Copier, couper et coller

`Ctrl+C`, `Ctrl+X` et `Ctrl+V`, ou les icônes au-dessus du canevas, emportent les nœuds sélectionnés à un autre endroit, dans un autre plan ou dans un composant.

- Les réglages des machines et les liens entre les nœuds copiés suivent. Une région suit aussi si vous la sélectionnez, ou si vous sélectionnez tout ce qu'elle contient.
- Les nœuds arrivent à la souris. Si elle n'est pas sur le canevas, ils arrivent sous le reste du plan.
- Un composant reste le même composant : une modification s'applique toujours partout. Il ne peut pas être collé dans lui-même.
- La copie est du simple texte. Vous pouvez la coller dans une autre fenêtre, ou l'envoyer à quelqu'un, qui fait `Ctrl+V` dans un plan. Les composants qui lui manquent viennent avec.

## Passer d'un plan à l'autre

Les plans s'ouvrent dans des onglets, au-dessus du canevas. Chaque onglet garde son zoom, sa position et sa sélection, et vous retrouvez vos onglets au prochain démarrage.

- `Ctrl+P`, ou **+** après les onglets, cherche dans vos plans (**P**) et vos composants (**C**) par nom ou par ce qu'ils produisent. Les derniers modifiés viennent en premier. Tapez un nom qui n'existe pas encore pour commencer un nouveau plan ou un nouveau composant. La recherche s'ouvre aussi depuis les autres écrans, avec la loupe en haut.
- Choisissez avec les flèches et `Entrée`, ou cliquez.
- Un composant ouvert depuis un plan a son propre onglet, qui indique d'où il vient. Il montre d'abord [comment il tourne dans ce plan](Composants-et-usine#pourquoi-il-na-pas-les-machines-que-vous-avez-simulées).
- **×** ou un clic du milieu ferme un onglet. Le plan reste dans l'application, avec toutes vos modifications.

### Régions

Une région est un cadre nommé et coloré, pour distinguer les parties d'une ligne. Elle ne change rien aux résultats.

![Une région autour de deux machines](images/region-and-energy.png)

Sélectionnez des nœuds et appuyez sur `G` pour les encadrer, ou appuyez sur `G` seul et dessinez-la. Tirez son titre ou sa bordure pour la déplacer **avec son contenu**. Double-cliquez sur le titre pour la renommer. Le panneau de détails contient sa couleur, **Fit to nodes** (ajuster aux nœuds) et **Select nodes** (sélectionner les nœuds). Supprimer une région conserve ses nœuds.

### Notes

Notez à quoi sert un plan, ou comment le construire : cliquez sur une partie vide du canevas, puis écrivez dans **Notes**, dans le panneau de détails. Elles s'affichent aussi dans ses détails, dans la [bibliothèque](Bibliotheque).

Les notes sont du texte simple. Elles sont enregistrées avec le plan, dans son fichier et dans son texte de partage, et ne changent rien aux résultats.
