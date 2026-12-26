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

L'écran **Factory** additionne plusieurs plans, comme s'ils partageaient un même stockage. Cochez les plans que vous faites tourner.

![Deux plans additionnés dans l'usine](images/factory.png)

**Resources**, **Power** et **Build list** ont chacun leur recherche, qui ne fait que masquer des lignes : les totaux comptent toujours toute l'usine. Cliquez sur la flèche d'une ligne pour voir les plans concernés, et sur le nom d'un plan pour l'ouvrir.

### Resources

Pour chaque ressource, le tableau montre ce qui est produit (**Made**), utilisé (**Used**) et le bilan (**Balance**) :

- **short :** rien ne le couvre, affiché en rouge ;
- **from supplies :** un apport d'un plan le fournit ;
- **left over :** produit mais pas utilisé ;
- **Covered :** les autres plans en font assez.

Ici, *Oxygen maker* donne 150 mB/s et *Steel ingots* en demande 200 : il en manque 50. Cliquez sur une ressource pour voir toutes les lignes qui la produisent ou l'utilisent, et dans quel plan. **Open**, à côté d'un plan, l'ouvre, et les totaux suivent vos modifications.

Si un plan sert déjà de composant à un autre plan coché, ne le cochez que si vous le construisez aussi à part. Sinon, il compte deux fois. **All** les laisse de côté.

Cherchez un item ou un fluide par son nom ou son id. Pendant une recherche, **Made inside plans** montre aussi ce qu'un plan fabrique et consomme lui-même, que les totaux ne comptent pas.

### Power

Compare le courant consommé et produit par tous les plans cochés, par tier. Les dynamos n'en ont pas : elles ont leur propre ligne.

Dépliez un tier pour voir ce que chaque plan y consomme ou produit, puis un plan pour voir ses machines et ses générateurs. Dépliez **Total** pour comparer les plans entiers, du plus gourmand au moins gourmand. Cherchez un tier, un plan, une machine ou un générateur : ce qui est trouvé se déplie tout seul.

![Courant par tier, plan et machine](images/power.png)

### Build list

Liste toutes les machines à construire, par type et par tier, et les améliorations (*Augments*) à mettre dans vos dynamos. Dépliez une machine pour voir combien chaque plan en demande. Cherchez par machine et par tier, par exemple `macerator hv`.

**Copy as text** place la liste dans le presse-papiers. Pendant une recherche, seules les machines affichées sont copiées.

![La liste de construction](images/build-list.png)

### Enregistrer l'usine (application de bureau)

**Save** (`Ctrl+S` sur cet écran) écrit l'usine dans un fichier `.sffactory.json` et enregistre aussi les plans cochés. Chacun va dans son propre fichier, ou à côté de l'usine s'il n'en a pas encore. **Open…** les rouvre tous. Pour déplacer ou partager l'usine, gardez ses plans dans le même dossier et copiez le dossier entier.
