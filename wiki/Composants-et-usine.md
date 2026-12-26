*[English version](Components-and-factory)*

# Composants et usine

## Composants

Un composant est un de vos plans, posé dans un autre comme un seul nœud. Construisez « Oxygen maker » une fois, puis utilisez-le partout.

![Un composant d'oxygène qui alimente un four](images/component.png)

**Pour en ajouter un :**

- choisissez-le dans l'onglet **Plans** du panneau de gauche ; ou
- tirez depuis un port : les composants adaptés apparaissent dans l'onglet **Plans** de la fenêtre ; ou
- sélectionnez des machines dans un plan et cliquez sur **Make a component**. Elles passent dans un nouveau plan, et un nœud prend leur place. Les apports et les objectifs restent à l'extérieur.

**Son fonctionnement :**

- Ses entrées sont les apports et les entrées manquantes du plan intérieur. Ses sorties sont les objectifs et les sous-produits de ce plan.
- Ses machines sont comptées pour chaque endroit où il sert. Les débits des apports et des objectifs du plan intérieur sont ignorés, mais les nombres de machines fixés et les débits réglés sur les liens s'appliquent toujours.
- **Open to edit** ouvre le plan intérieur, et **← Back to …** revient. Une modification s'applique **partout** où le composant est utilisé.
- **Unpack here** remplace le nœud par une copie de ses machines, pour ne les modifier qu'à cet endroit.
- Un port dessiné en rouge n'existe plus dans le composant. Supprimez son lien.

<a name="factory"></a>

## Usine

L'écran **Factory** contient ce que vous avez vraiment construit, sous forme de **lignes**. Une ligne est un de vos plans, construit une ou plusieurs fois. L'écran montre comment toutes les lignes tournent ensemble, et vous prévient quand l'une ne suit plus.

![Une usine avec une ligne surchargée et une ligne ralentie](images/factory.png)

### Ajouter une ligne

Cliquez sur **Add a line…**, ou sur **Add to factory…** au-dessus d'un plan. Choisissez combien d'exemplaires identiques vous avez construits, et comment la ligne tourne :

| Runs | Signification |
|---|---|
| **Fixed rate** (débit fixe) | Toujours aux débits de son plan |
| **Absorbing** (absorbe) | Traite ce que l'usine lui envoie, dans la limite de ses machines. Par exemple pour une ligne de traitement de poudres ou de minerais |
| **On demand** (à la demande) | Produit ce que les autres lignes demandent |

Cliquez sur le nom d'une ligne pour voir ses détails. **Sets its pace** marque les entrées que suit une ligne qui absorbe, ou les sorties auxquelles répond une ligne à la demande.

Un même plan peut servir à plusieurs lignes, chacune avec son nom et ses réglages.

**Modifier un plan ne modifie pas l'usine.** La ligne garde le plan tel que vous l'avez construit et affiche **Plan changed**. Une fois les machines changées dans le jeu, cliquez sur **I built the change**.

Si un plan est déjà un composant du plan d'une autre ligne, ne l'ajoutez que si vous le construisez aussi à part. Sinon, il compte deux fois.

### Charge et alertes

La charge (**Load**) compare ce qui est demandé à une ligne avec ce que ses machines peuvent faire. Sous 100 %, il reste de la marge. Triez par **Most room left** pour voir où envoyer davantage.

Tout ce qu'il faut savoir est en haut, et l'onglet **Factory** affiche le nombre de problèmes :

- **Overloaded** (surchargée) : la ligne reçoit, ou on lui demande, plus que ce qu'elle peut faire. **Make it ×2** règle le nombre d'exemplaires qui suffirait. Cliquez dessus une fois qu'ils sont construits.
- **Slowed** (ralentie) : il manque une entrée à la ligne, et le message dit laquelle. Ce qu'elle ne produit plus peut ralentir d'autres lignes.
- **Not enough power** (pas assez de courant) : vos générateurs produisent moins que ce que les lignes consomment. Dans les chiffres, cela ne ralentit pas les lignes.
- **To set up in the game** (à régler en jeu) : plusieurs lignes se partagent une ressource. Réglez la même répartition dans vos tuyaux. Les lignes qui ont besoin d'une quantité précise sont servies d'abord, et celles qui absorbent se partagent le reste.

Sur l'image, *Ore crushing* reçoit 11 items par seconde et peut en traiter 5, et *Steel* tourne à 66,7 % parce qu'il lui manque de l'oxygène. Ce qu'aucune ligne ne prend est considéré comme stocké, et n'arrête rien.

### Resources

Pour chaque ressource, le tableau montre ce qui est produit (**Made**), utilisé (**Used**) et le bilan (**Balance**) :

- **short :** les lignes n'en font pas assez, affiché en rouge ;
- **from supplies :** elle ne manque jamais ;
- **left over :** produit mais pas utilisé ;
- **Covered :** les lignes en font assez.

Cochez **Never runs out** pour ce que votre base a toujours, comme l'eau. Tout le reste doit venir d'une ligne. Pour une exception limitée à un plan, cliquez sur son apport dans le planner et cochez **Never runs out in the factory**, puis cliquez sur **I built the change** si le plan est déjà une ligne.

Cliquez sur une ressource pour voir toutes les lignes qui la produisent ou l'utilisent. Cherchez un item ou un fluide par son nom ou son id. Pendant une recherche, **Made inside lines** montre aussi ce qu'une ligne fabrique et consomme elle-même, que les totaux ne comptent pas.

### Power

Compare le courant consommé et produit par toutes les lignes, par tier. Les dynamos n'en ont pas : elles ont leur propre ligne dans le tableau.

Dépliez un tier pour voir ce que chaque ligne y consomme ou produit, puis une ligne pour voir ses machines et ses générateurs. Dépliez **Total** pour comparer les lignes entières, de la plus gourmande à la moins gourmande. Cherchez un tier, une ligne, une machine ou un générateur : ce qui est trouvé se déplie tout seul.

![Courant par tier, ligne et machine](images/power.png)

### Build list

Liste toutes les machines de vos lignes, par type et par tier, et les améliorations (*Augments*) à mettre dans vos dynamos. Dépliez une machine pour voir combien chaque ligne en a. Cherchez par machine et par tier, par exemple `macerator hv`.

**Copy as text** place la liste dans le presse-papiers. Pendant une recherche, seules les machines affichées sont copiées.

![La liste de construction](images/build-list.png)

### Usines des versions précédentes

Les plans que vous aviez cochés deviennent des lignes, construites une fois chacune, à débit fixe. Ce que leurs apports fournissaient et qu'aucun plan coché ne produisait est marqué **Never runs out**. Décochez-le dans **Resources** pour ce que votre usine doit produire.

### Enregistrer l'usine (application de bureau)

**Save** (`Ctrl+S` sur cet écran) écrit les lignes, leurs réglages et les plans tels que vous les avez construits dans un fichier `.sffactory.json`, et enregistre aussi les plans. Chacun va dans son propre fichier, ou à côté de l'usine s'il n'en a pas encore. **Open…** les rouvre tous. Pour déplacer ou partager l'usine, gardez ses plans dans le même dossier et copiez le dossier entier. Les fichiers des versions précédentes s'ouvrent toujours.
