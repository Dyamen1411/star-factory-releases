*[English version](Saving-and-sharing)*

# Enregistrer et partager

## Les plans gardés dans l'application

L'application garde tous vos plans et les enregistre au fur et à mesure. **Plans**, dans la barre du haut, en donne la liste.

![La liste des plans](images/plans.png)

Vous pouvez y ouvrir, renommer (**Rename**), dupliquer (**Duplicate**) ou supprimer (**Delete**) un plan. La suppression est définitive, même avec `Ctrl+Z`. **File → New plan** en commence un vide.

Ces plans sont dans le stockage interne de l'application. Enregistrez les plus importants dans des fichiers pour en garder une copie.

## Fichiers

| Dans le menu **File** | Effet |
|---|---|
| **Save** (`Ctrl+S`) | Écrit le plan dans un fichier `.sfplan.json`, avec les composants qu'il utilise |
| **Save as…** (`Ctrl+Maj+S`) | L'écrit dans un autre fichier |
| **Open…** (`Ctrl+O`) | Ajoute le plan d'un fichier à vos plans et l'ouvre |

- **Application de bureau :** chaque plan retient son fichier, même après un redémarrage. Enregistrer à nouveau met ce fichier à jour.
- **Version web :** Chrome et Edge peuvent réécrire le même fichier tant que la page reste ouverte. Firefox télécharge une nouvelle copie à chaque fois.

Pour enregistrer toute une usine, voir [Composants et usine](Composants-et-usine#enregistrer-lusine-application-de-bureau).

## Partager en texte

**File → Copy as text** place tout le plan dans le presse-papiers, sous forme d'un texte qui commence par `SFP1:`. Collez-le dans une discussion : l'autre personne l'ouvre avec **File → Paste plan…**.

Il lui faut les recettes du même modpack.

## Quand le modpack change

Un plan retient les recettes avec lesquelles il a été construit. Si vous importez des recettes différentes, un bandeau indique combien de nœuds utilisent des recettes modifiées ou disparues, et ces nœuds sont entourés.

- Corrigez-les avec **Change recipe…** ; ou
- cliquez sur **Accept loaded recipes** pour garder les nouvelles versions.
