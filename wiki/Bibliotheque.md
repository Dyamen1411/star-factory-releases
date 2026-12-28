*[English version](Library)*

# Bibliothèque

L'écran **Library** contient tous les plans (**P**), composants (**C**) et [templates](Composants-et-usine#templates) (**T**) du modpack. Retrouvez-les, rangez-les dans des dossiers, et voyez ce que fait chacun sans l'ouvrir.

![La bibliothèque](images/library.png)

## Trouver un plan

- **Cherchez** par nom, dossier ou label.
- **All** (tout), **Plans**, **Components** (composants) et **Templates** ne gardent qu'un type.
- **Inputs** et **Outputs** gardent ce qui consomme ou produit un objet ou un fluide, avec les mêmes filtres que pour les recettes.
- Un dossier, à gauche, montre les éléments qui s'y trouvent directement, pas ceux de ses sous-dossiers. **Everything** montre tout.
- Un label, sous les dossiers, garde les éléments qui le portent. Cliquez à nouveau dessus pour revenir.

Tout cela se combine. **Clear the search** remet tout à zéro, sauf le dossier.

Le panneau de gauche montre aussi les éléments dans leurs dossiers, quelle que soit la recherche. Cliquez sur l'un d'eux pour voir ses détails, double-cliquez pour l'ouvrir.

Cliquez sur un nom pour ouvrir le plan. Cliquez ailleurs sur la rangée, ou utilisez `↑` `↓`, pour voir ses détails : un petit aperçu, ce qu'il consomme et produit, ses machines, où il est utilisé, son dossier, ses labels et ses notes. Pour un composant, les chiffres sont ceux de son essai.

Depuis le planner, **Plan → Show in Library** montre ici le plan ouvert.

## Dossiers

Cliquez sur **+**, ou appuyez sur `N` ou `Ctrl+N` (seulement `N` dans un navigateur), pour créer un dossier, un plan, un composant ou un template. Un plan peut partir d'un template. Le dossier choisi à gauche est proposé comme emplacement.

- **Déplacer :** faites glisser un élément ou un dossier sur un dossier, depuis la liste ou depuis le panneau de gauche. Restez un instant sur un dossier fermé pour l'ouvrir. `Échap` annule. Le dossier d'un élément se change aussi dans ses détails.
- **Renommer :** double-cliquez sur un dossier, ou appuyez sur `F2`.
- **Supprimer :** appuyez sur `Suppr`. Si le dossier n'est pas vide, l'application demande quoi faire. **Delete only the folder** (supprimer seulement le dossier) remonte ce qu'il contient dans le dossier au-dessus. **Delete it with everything in it** (le supprimer avec tout son contenu) supprime aussi les dossiers, les plans et les composants qui s'y trouvent, après avoir dit ce qui les utilise encore. `Ctrl+Z` ramène tout, jusqu'à ce que vous fermiez l'application ou changiez de modpack.

Un élément est dans un seul dossier, ou aucun. Les dossiers n'existent que dans l'application, pas sur votre disque.

## Labels

Écrivez un label dans les détails d'un élément et appuyez sur `Entrée`. Un élément peut en avoir plusieurs. Cliquez dessus au même endroit pour l'enlever.

## Actions

Le bouton **⋯**, à côté de **Open**, contient les actions de l'élément : **Add to factory…** (ajouter à l'usine) ou **Create a plan with it** (créer un plan avec), **Make a component** (en faire un composant), **Make a template…** (en faire un template), **Rename** (renommer, `F2`), **Duplicate** (dupliquer) et **Delete** (supprimer, `Suppr`). Une copie va dans le même dossier, avec les mêmes labels.

Si un plan est utilisé dans un autre ou dans une usine, l'application dit où avant de le supprimer.

`Ctrl+Z` annule ce que vous avez fait dans la bibliothèque, suppressions comprises, et `Ctrl+Maj+Z` le refait. Cela marche jusqu'à la fermeture de l'application ou l'ouverture d'un autre modpack.
