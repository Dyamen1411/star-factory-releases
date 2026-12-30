*[English version](Components-and-factory)*

# Composants et usine

## Composants

Un composant est une partie d'une ligne de production que vous utilisez dans plusieurs plans. Construisez « Oxygen maker » une fois, puis posez-le comme un seul nœud partout où il vous faut de l'oxygène.

| | Plan (**P**) | Composant (**C**) |
|---|---|---|
| Ce que c'est | Une ligne qui atteint des objectifs | Une partie à réutiliser |
| Ses débits | Ce que vous voulez | Un simple essai, pour le voir tourner |
| Où il va | Dans l'usine | Dans les plans et les autres composants |

![Un composant d'oxygène qui alimente un four](images/component.png)

**Pour en créer un :**

- sélectionnez des machines dans un plan et cliquez sur **Make a component** : elles passent dans un nouveau composant, et un nœud prend leur place. Les apports et les objectifs restent à l'extérieur ; ou
- **Plan → New component** en commence un vide ; ou
- **Plan → Make a component** copie tout le plan dans un composant. Le plan reste.

**Pour en poser un,** choisissez-le dans l'onglet **Components** du panneau de gauche, ou tirez depuis un port : les composants adaptés sont dans l'onglet **Components** de la fenêtre. Un plan ne va pas dans un autre plan : l'onglet propose donc d'en faire un composant. Son template, lui, peut y aller.

**Son fonctionnement :**

- Ses entrées sont ses nœuds **Input** et ce qui manque à ses machines. Ses sorties sont ses nœuds **Output** et ses sous-produits.
- C'est le plan autour qui décide combien il tourne. Ses débits d'essai y sont ignorés, mais les nombres de machines fixés et les débits réglés sur les liens s'appliquent toujours.
- Une modification d'un composant s'applique **partout** où il est utilisé.
- **Unpack here** remplace le nœud par une copie de ses machines, pour ne les modifier qu'à cet endroit.
- Ses [notes](Construire-un-plan#notes) sont les mêmes partout. Un ✎ sur le nœud indique qu'il y en a : passez la souris dessus pour les lire, ou sélectionnez le nœud pour les modifier.
- Un port dessiné en rouge n'existe plus dans le composant. Supprimez son lien.

### Pourquoi il n'a pas les machines que vous avez simulées

Le nœud affiche `27 machines  reference: 9`. La **référence** (*reference*) est ce que le composant demande dans son propre essai. Le premier nombre est ce que demande ce plan, en jaune s'il est différent. La ligne en dessous dit ce qui en décide, par exemple *set by the Steel Ingot target, 1/s* (fixé par l'objectif de lingots d'acier). Passez la souris dessus pour voir toutes les raisons.

Pour voir les détails, sélectionnez le nœud et cliquez sur **Open as it runs here**. Le composant s'ouvre avec les débits et les machines qu'il a dans ce plan, et *trial: 8* à côté de chaque machine dont le nombre change. **Its own trial** montre le composant seul, et **← Back to …** revient au plan. Dans les deux vues, vos modifications changent le composant partout.

![Le composant comme il tourne dans le plan](images/component-as-it-runs.png)

### Combien de copies

Sélectionnez le nœud pour choisir :

| Choix | Effet |
|---|---|
| **Adapts** (s'adapte) | Chaque machine autant de fois que ce plan en a besoin |
| **Whole copies** (copies entières) | Le composant exactement comme simulé, autant de fois qu'il le faut. Par exemple pour un module que vous posez d'un bloc |
| **Fixed number** (nombre fixe) | Ce nombre de copies, jamais plus. S'il est trop bas, le plan ralentit et le nœud dit combien il en faudrait. **Set …** les autorise |

<a name="templates"></a>

## Templates

Un template (**T**) est un composant ou un plan fait pour un matériau, que vous pouvez utiliser pour d'autres. Construisez une fois la ligne du minerai de fer, du minerai broyé à la poudre, puis utilisez-la pour le cuivre, l'or ou l'étain : l'application trouve les recettes de chaque matériau.

Il faut un fichier de recettes qui dit de quoi les objets sont faits. Si l'application affiche **⚠ Old recipe file**, relancez `/starfactory dump`.

**Pour en créer un,** ouvrez une ligne qui marche et choisissez **Make a template…** dans son menu **Component** ou **Plan**. L'application montre ce qu'elle a trouvé : le matériau qui varie, les sous-produits qui le suivent, et ce qui reste identique. S'il y en a plusieurs, choisissez celui qui varie. Une seule recette suffit, comme une centrifugeuse qui décompose une poudre : le matériau de la poudre varie, et ce qui en sort le suit. Un composant ou un plan déjà utilisé reste tel quel, et le template en est une copie. Vous pouvez aussi commencer un template vide avec **+** dans la [bibliothèque](Bibliotheque).

Le matériau avec lequel vous l'avez construit reste l'**exemple** : c'est avec lui que vous modifiez et simulez le template. Le bouton de la barre violette en montre un autre. Ce qui change avec le matériau est écrit en violet.

### Poser un template dans un plan

Choisissez-le sous **Templates**, dans l'onglet **Components** du panneau de gauche. Les templates de composants et de plans y sont tous. L'application demande ses matériaux :

![Choix des matériaux d'un template](images/template-materials.png)

- **Every step exists** (toutes les étapes existent) vient en premier. Les autres matériaux restent utilisables : ce qui manque est en rouge.
- *1 link cut* (1 lien coupé) signifie que le sous-produit de ce matériau ne convient pas à la machine suivante. La machine reste, sans ce lien, et le nœud dit pourquoi.
- **Plusieurs matériaux** peuvent partager les mêmes machines, chacun à son débit. Le nombre de machines vient du temps qu'ils prennent tous ensemble.
- Sans débit, un matériau tourne autant que ses liens le demandent.
- **Share** (part) dit comment plusieurs matériaux sans débit se partagent les machines quand une cible prend *as much as possible* (autant que possible). Avec 1 partout, comme au départ, la même quantité de chacun est traitée ; 2 et 1 traitent deux fois plus du premier. Quand l'un vient à manquer, les autres prennent son temps. Videz les parts pour donner les machines à ce qui remplit le plus les cibles, souvent un seul matériau.
- **Base tier** règle le niveau de tension des machines, ici seulement.

![Le fer et le cuivre sur les mêmes machines](images/template.png)

Le nœud regroupe ses ports par matériau. Cliquez sur le nom d'un matériau pour les replier sur une ligne ; ses liens restent visibles. Sélectionnez le nœud pour changer les débits, ajouter un matériau ou en retirer un : les liens des autres restent.

Une modification du template s'applique partout où il est utilisé. **Detach** (détacher) remplace le nœud par sa propre copie des machines. Un template ne va pas dans un autre template.

### Créer un plan depuis un template de plan

**Create a plan from it…**, dans le menu du template, demande les matériaux et crée un plan qui **suit** le template. Vous pouvez aussi appuyer sur **+** dans la bibliothèque et choisir le template sous **Start from**, ou le choisir dans **Add a line…** pour mettre tout de suite le plan dans l'usine.

Le plan dit quel template il suit, et ses machines se modifient là-bas. **Materials and rates…** change ce qu'il produit, et **Detach** en fait un plan ordinaire. Quand le template change, les lignes construites depuis ses plans affichent **Plan changed**. Un template lui-même ne compte jamais dans l'usine.

<a name="factory"></a>

## Usine

L'écran **Factory** contient ce que vous avez vraiment construit, sous forme de **lignes**. Une ligne est un de vos plans, construit une ou plusieurs fois. L'écran montre comment toutes les lignes tournent ensemble, et vous prévient quand l'une ne suit plus.

![Une usine avec une ligne surchargée et une ligne ralentie](images/factory.png)

### Ajouter une ligne

Cliquez sur **Add a line…** et choisissez un plan : cherchez-le par nom, dossier ou label, ou filtrez par ce qu'il consomme et produit. **Plan → Add to factory…**, au-dessus d'un plan, ajoute celui-là. Choisissez combien il y a d'exemplaires identiques, s'ils sont déjà construits, et comment la ligne tourne :

| Runs | Signification |
|---|---|
| **Fixed rate** (débit fixe) | Toujours aux débits de son plan |
| **Absorbing** (absorbe) | Traite ce que l'usine lui envoie, dans la limite de ses machines. Par exemple pour une ligne de traitement de poudres ou de minerais |
| **On demand** (à la demande) | Produit ce que les autres lignes demandent |

Une ligne à la demande grandit jusqu'à ce que les lignes qu'elle alimente ne manquent plus de rien, ou jusqu'à ce que ses machines soient pleines : elle tourne alors à fond, et la pénurie s'affiche. Elle ne produit que ce que d'autres lignes prennent, pas ce que demandent les objectifs de son propre plan. Si aucune ligne ne prend ce qu'elle produit, elle ne produit rien et le dit : **Makes nothing: no line takes …** (ne produit rien : aucune ligne ne prend …). Ajoutez une ligne qui le prend, ou faites-la tourner à débit fixe.

Cliquez sur le nom d'une ligne pour voir ses détails. **Open plan**, au bout de sa rangée, ouvre dans le planner son plan tel qu'il est maintenant. **← Back to Factory** ramène ensuite au même endroit, avec votre recherche et la ligne toujours sélectionnée. **Sets its pace** marque les entrées que suit une ligne qui absorbe, ou les sorties auxquelles répond une ligne à la demande.

Un même plan peut servir à plusieurs lignes, chacune avec son nom, ses réglages et ses notes.

**Notes of this line**, dans ses détails, sert à ce qui ne concerne que cette ligne : où elle se trouve, ou ce qu'il reste à faire. Le début s'affiche dans la liste. Les notes de son plan apparaissent juste en dessous.

### Prévoir avant de construire

Une nouvelle ligne, ou un exemplaire ajouté avec **+**, est prévu (**Planned**) : il ne change aucun chiffre. Cochez **Count what is planned** pour voir ce que ferait l'usine avec lui, alertes comprises. Une fois qu'il existe dans le jeu, ouvrez la ligne et cliquez sur **I built it**.

**Modifier un plan ne modifie pas l'usine** non plus. La ligne garde le plan tel que vous l'avez construit et affiche **Plan changed**. **See changes** compare les machines, la capacité et le courant que vous avez avec ceux du plan actuel. De là :

- **Try it in the factory** coche **Count what is planned** ;
- **I built the change** fait compter la nouvelle version pour de bon ;
- **Later** laisse tout en l'état.

![Ce qui a changé dans un plan depuis sa construction](images/changes.png)

Dans le planner, **changed since**, au-dessus du plan, ouvre la même comparaison.

### Composants dans l'usine

Seuls les plans vont dans l'usine. Pour construire un composant à part, utilisez **Component → Create a plan with it**, ou cherchez-le dans **Add a line…** : l'application crée un plan qui le contient. Ne le faites que si vous le construisez en plus des lignes qui l'utilisent déjà. Sinon, il compte deux fois.

Si un de vos plans était à la fois dans l'usine et dans d'autres plans, il est devenu un composant, et sa ligne a un nouveau plan autour de lui, par exemple *Steel plan*. Aucun chiffre ne change.

### Charge et alertes

La charge (**Load**) compare ce qui est demandé à une ligne avec ce que ses machines peuvent faire. Sous 100 %, il reste de la marge. Triez par **Most room left** pour voir où envoyer davantage.

Tout ce qu'il faut savoir est en haut, et l'onglet **Factory** affiche le nombre de problèmes :

- **Overloaded** (surchargée) : la ligne reçoit, ou on lui demande, plus que ce qu'elle peut faire. **Make it ×2** prévoit les exemplaires qui manquent.
- **Slowed** (ralentie) : il manque une entrée à la ligne, et le message dit laquelle. Ce qu'elle ne produit plus peut ralentir d'autres lignes.
- **Makes nothing** (ne produit rien) : une ligne à la demande dont aucune autre ligne ne prend les sorties. Sur la carte, sa boîte affiche *No line takes …* (aucune ligne ne prend …).
- **Not enough power** (pas assez de courant) : vos générateurs produisent moins que ce que les lignes consomment. Dans les chiffres, cela ne ralentit pas les lignes.
- **To set up in the game** (à régler en jeu) : plusieurs lignes se partagent une ressource. Réglez la même répartition dans vos tuyaux. Les lignes qui ont besoin d'une quantité précise sont servies d'abord, et celles qui absorbent se partagent le reste.

Sur l'image, *Ore crushing* reçoit 11 items par seconde et peut en traiter 5, et *Steel* tourne à 66,7 % parce qu'il lui manque de l'oxygène. Ce qu'aucune ligne ne prend est considéré comme stocké, et n'arrête rien.

### Carte

**Map**, à côté de la recherche, montre les lignes sous forme de boîtes et ce qui circule entre elles. Les flèches vont de la ligne qui produit à celle qui utilise. Une flèche rouge transporte une ressource qui manque, et une flèche en pointillés relie des lignes qui ne s'envoient rien pour l'instant, par exemple une ligne prévue.

![La carte d'une usine](images/map.png)

Cliquez sur une boîte pour voir ses détails et seulement ses propres flèches. Faites glisser le fond pour vous déplacer, utilisez la molette pour zoomer, et **Fit** pour tout voir. Une recherche estompe les lignes qui ne correspondent pas.

### Dossiers dans l'usine

Le panneau de gauche range les lignes d'une usine dans des dossiers, comme dans la [bibliothèque](Bibliotheque). Chaque usine a les siens. Ils ne font que trier les lignes, et ne changent rien à leur fonctionnement.

![Les ressources d'un dossier de l'usine](images/factory-folders.png)

- **Créez-en un** avec **+** ou `N`, puis faites glisser des lignes dessus, depuis la liste ou la carte. Vous pouvez aussi changer le dossier d'une ligne dans ses détails, ou le choisir dans **Add a line…**.
- **Cliquez sur un dossier** pour ne voir que ses lignes : alertes, liste, carte, ressources, courant et liste de construction. **Whole factory** (toute l'usine) affiche tout à nouveau.
- **Les problèmes** des autres dossiers sont comptés en haut, par exemple *2 elsewhere* (2 ailleurs) : cliquez dessus pour tous les voir. Un **!** rouge marque les dossiers qui en contiennent un. L'onglet **Factory** compte toujours toute l'usine.
- Dans **Resources**, **from elsewhere in the factory** (d'ailleurs dans l'usine) est ce dont le dossier a besoin et que d'autres lignes produisent. Cela ne manque pas.
- **Renommez** un dossier ou la ligne sélectionnée avec `F2`, et supprimez-les avec `Suppr`. Un dossier qui n'est pas vide peut être supprimé seul, et ses lignes remontent dans le dossier au-dessus, ou avec tout son contenu : ses lignes quittent alors l'usine, et leurs plans restent dans la bibliothèque. `Ctrl+Z` annule tout cela, et ramène aussi une ligne retirée.

La flèche en haut du panneau le cache, pour laisser plus de place. **Folders** le ramène.

### Resources

Pour chaque ressource, le tableau montre ce qui est produit (**Made**), utilisé (**Used**) et le bilan (**Balance**) :

- **short :** les lignes n'en font pas assez, affiché en rouge ;
- **from supplies :** elle ne manque jamais ;
- **left over :** produit mais pas utilisé ;
- **Covered :** les lignes en font assez.

Cochez **Never runs out** pour ce que votre base a toujours, comme l'eau. Tout le reste doit venir d'une ligne. Pour une exception limitée à un plan, cliquez sur son apport dans le planner et cochez **Never runs out in the factory**, puis cliquez sur **I built the change** si le plan est déjà une ligne.

Ce qu'un plan prend à son propre apport marqué **Never runs out in the factory** n'est jamais compté, même quand d'autres lignes le produisent. Le bilan l'indique sous la ligne du tableau, par exemple *20 mB/s not counted, endless in plans: Steel (20 mB/s)* (non compté, inépuisable dans des plans), pour que vous sachiez quels plans n'en demandent pas à vos lignes.

Cliquez sur une ressource pour voir toutes les lignes qui la produisent ou l'utilisent. Cherchez un item ou un fluide par son nom ou son id. Pendant une recherche, **Made inside lines** montre aussi ce qu'une ligne fabrique et consomme elle-même, que les totaux ne comptent pas.

### Power

Compare le courant consommé et produit par toutes les lignes, par tier. Les dynamos n'en ont pas : elles ont leur propre ligne dans le tableau.

Dépliez un tier pour voir ce que chaque ligne y consomme ou produit, puis une ligne pour voir ses machines et ses générateurs. Dépliez **Total** pour comparer les lignes entières, de la plus gourmande à la moins gourmande. Cherchez un tier, une ligne, une machine ou un générateur : ce qui est trouvé se déplie tout seul.

![Courant par tier, ligne et machine](images/power.png)

### Build list

Liste les machines que vous avez construites, par type et par tier, et les améliorations (*Augments*) à mettre dans vos dynamos. Ce qui est prévu a ses propres listes : **To build** (à construire), et **To take away** (à retirer) quand un plan modifié n'a plus besoin d'une machine. Dépliez une machine pour voir combien chaque ligne en a. Cherchez par machine et par tier, par exemple `macerator hv`.

**Copy as text** place la liste dans le presse-papiers. Pendant une recherche, seules les machines affichées sont copiées.

![La liste de construction](images/build-list.png)

### Plusieurs usines

Un modpack peut avoir plusieurs usines, par exemple une par base. Elles utilisent toutes les mêmes plans, et chacune a ses lignes, ses totaux et ses ressources qui ne manquent jamais. Rien ne circule d'une usine à l'autre.

Le menu qui porte le nom de l'usine, en haut de la fenêtre, permet de passer de l'une à l'autre. Il sert aussi à en créer, à les renommer et à les supprimer. Supprimer une usine supprime ses lignes, jamais un plan.

![Le menu des usines](images/factories.png)

Pour utiliser une ligne ailleurs, ouvrez ses détails et cliquez sur **To another factory…**. **Copy it** laisse la ligne ici, et la copie est prévue dans l'autre usine. **Move it** y déplace la ligne telle quelle.

### Usines des versions précédentes

Les plans que vous aviez cochés deviennent des lignes, construites une fois chacune, à débit fixe. Ce que leurs apports fournissaient et qu'aucun plan coché ne produisait est marqué **Never runs out**. Décochez-le dans **Resources** pour ce que votre usine doit produire.

### Enregistrer et partager l'usine

Vos usines sont enregistrées avec le reste du modpack, dans [un seul fichier](Enregistrer-et-partager#un-fichier-par-modpack). Pour en donner une à quelqu'un, utilisez **Export…** dans le menu de l'usine : voir [Donner un plan ou une usine à quelqu'un](Enregistrer-et-partager#donner-un-plan-ou-une-usine-à-quelquun).
