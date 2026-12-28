*[English version](Saving-and-sharing)*

# Enregistrer et partager

## Les plans gardés dans l'application

L'application garde tous vos plans et composants, et les enregistre au fur et à mesure. L'écran [**Library**](Bibliotheque) les montre tous : cherchez-les, rangez-les dans des dossiers, renommez-les, dupliquez-les ou supprimez-les. Pour en ouvrir un rapidement, faites `Ctrl+P` : voir [Passer d'un plan à l'autre](Construire-un-plan#passer-dun-plan-à-lautre). **Plan → New plan** et **New component** en commencent un vide.

## Un fichier par modpack

Un fichier `.sfmodpack` contient tout ce que vous avez fait dans un modpack : plans, composants, dossiers, étiquettes, et les usines avec leurs lignes. Il n'a besoin d'aucun autre fichier : vous pouvez le déplacer, en faire une copie ou l'ouvrir sur un autre ordinateur.

![Le menu des modpacks](images/modpack-menu.png)

Dans le menu qui porte le nom du modpack, en haut de la fenêtre :

| Commande | Effet |
|---|---|
| **Save to a file…** (`Ctrl+S`) | Écrit tout le modpack dans un fichier |
| **Save to another file…** (`Ctrl+Maj+S`) | L'écrit ailleurs, et continue avec ce fichier |
| **Export as JSON…** | Écrit une copie en texte lisible, bien plus lourde, pour d'autres outils |
| **Open a file…** (`Ctrl+O`) | Ouvre un fichier de modpack. Sert aussi à importer un plan ou une usine |

- **Application de bureau :** vous ne choisissez le fichier qu'une fois. **Ensuite, chaque changement y est enregistré tout seul**, même après un redémarrage.
- **Version web :** chaque enregistrement écrit une copie. Enregistrez à nouveau quand vous en voulez une plus récente.

Le fichier ne contient ni les recettes, ni les icônes, ni vos recettes favorites. Sur un autre ordinateur, importez aussi les recettes du même modpack.

### En cas de problème avec le fichier

Le haut de la fenêtre l'indique en rouge. Cliquez dessus pour choisir quoi faire. Votre travail reste toujours aussi dans l'application.

- **Le fichier a été modifié en dehors de l'application**, par exemple sur un autre ordinateur qui le partage. L'application demande quelle version garder et montre les différences. Elle n'écrit rien avant votre réponse.
- **Le fichier a disparu.** Si vous l'avez déplacé, ouvrez-le là où il est. Sinon, écrivez-le à nouveau.
- **Il ne peut pas être écrit**, par exemple parce que le disque est plein. Le fichier reste tel qu'il était, et l'application réessaie au changement suivant.

Si vous ouvrez un fichier de modpack dont l'application a une autre version, vous choisissez : utiliser le fichier, ou l'ajouter comme un autre modpack.

### Si votre fichier se termine par `.sfmodpack.json`

Il vient d'une version précédente de l'application. L'application de bureau continue dans un nouveau fichier `.sfmodpack`, bien plus léger, juste à côté. L'ancien fichier reste tel quel et sert de sauvegarde ; vous pouvez le supprimer quand vous voulez. Si vous partagez ce fichier entre plusieurs ordinateurs, mettez l'application à jour sur chacun : les versions précédentes ne lisent pas les nouveaux fichiers.

### Si vos plans avaient leurs propres fichiers

Avant, chaque plan et chaque usine avait son fichier. L'application garde sa propre version de tout, et vous dit une fois quels fichiers contiennent autre chose. Elle ne modifie et ne supprime jamais ces fichiers.

## Donner un plan ou une usine à quelqu'un

| Commande | Fichier |
|---|---|
| **Export…** dans le menu **Plan** ou **Component**, ou dans le menu **⋯** de la [bibliothèque](Bibliotheque) | `.sfplan` : le plan, le composant ou le template, avec les composants et les templates qu'il utilise |
| **Export…** dans le menu de l'usine | `.sffactory` : les lignes, avec tous les plans qu'elles utilisent |

**Export as JSON…**, juste en dessous, écrit la même chose en texte lisible. Choisissez-le pour d'autres outils, ou pour quelqu'un dont l'application n'est pas à jour.

Pour en importer un, utilisez **Import…** dans la bibliothèque ou dans le menu du plan ou de l'usine, **Import from a file…** dans l'onglet **Components**, ou `Ctrl+O` n'importe où. Une usine arrive toujours comme une usine de plus dans le modpack.

Ce que vous importez est copié dans votre modpack. Vous pouvez ensuite déplacer ou supprimer le fichier.

Si vous avez déjà certains de ces plans dans une autre version, l'application pose une seule question pour tous :

![La question quand un plan est déjà là](images/import-question.png)

- **Replace** met la nouvelle version partout où le plan est utilisé. Les lignes construites gardent ce qui se trouve dans votre base, et affichent **Plan changed**.
- **Keep both** laisse les vôtres tels quels et ajoute la nouvelle version sous un autre nom.

Les fichiers des versions précédentes de l'application peuvent toujours être importés.

## Partager en texte

**Plan → Copy as text** place tout le plan dans le presse-papiers, sous forme d'un texte qui commence par `SFP1:`. Collez-le dans une discussion : l'autre personne l'ouvre avec **Plan → Paste plan…**. Si elle a déjà ce plan, elle a la même question que pour un fichier. Pour ne partager que quelques machines, [copiez-les](Construire-un-plan#copier-couper-et-coller).

Il lui faut les recettes du même modpack.

## Quand le modpack change

Un plan retient les recettes avec lesquelles il a été construit. Si vous importez des recettes différentes, un bandeau indique combien de nœuds utilisent des recettes modifiées ou disparues, et ces nœuds sont entourés.

- Corrigez-les avec **Change recipe…** ; ou
- cliquez sur **Accept loaded recipes** pour garder les nouvelles versions.
