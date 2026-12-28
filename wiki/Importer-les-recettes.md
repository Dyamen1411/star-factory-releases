*[English version](Importing-recipes)*

# Importer les recettes

L'application a besoin des recettes de votre modpack. Un petit script les exporte depuis le jeu vers un fichier, que l'application lit. C'est à faire une fois, puis à chaque changement du pack.

Vous voulez juste essayer ? Importez [sample-recipes.json](https://github.com/Dyamen1411/star-factory-releases/blob/master/examples/sample-recipes.json) (avec le bouton de téléchargement de cette page). Il contient 6 recettes, assez pour le [premier plan](Premier-plan).

## Avec l'application de bureau (recommandé)

1. Ouvrez le menu **⚙** en haut à droite, choisissez **Import recipes…**, puis cliquez sur **Choose the instance folder…**.
2. Choisissez le dossier de votre modpack, celui qui contient `mods` et `kubejs`. Avec un lanceur comme Prism, le dossier du dessus convient aussi. L'application y installe ses deux scripts.
3. Lancez le jeu (redémarrez-le s'il tournait déjà) et ouvrez un monde.
4. **Revenez à l'écran titre, puis rouvrez le monde.** À la première ouverture d'un monde après le lancement, certains combustibles de chaudière, comme les planches et les bûches, ne sont pas encore prêts. `/reload` n'y change rien.
5. Tapez `/starfactory dump` dans le chat.
6. Revenez dans l'application. Elle importe seule les recettes et les icônes.

Ensuite, l'application importe chaque nouvel export quand vous revenez dans sa fenêtre, et garde les scripts à jour. Quand elle affiche **Dump script updated: run the dump again**, redémarrez le jeu et refaites les étapes 3 à 6.

- **Import from the instance** relit les fichiers.
- **Change…** choisit un autre dossier.
- **Unlink** arrête tout cela. Rien n'est supprimé du modpack.

L'application remplace ses deux scripts quand elle les met à jour : ne les modifiez pas. Elle ne touche à rien d'autre dans le pack.

## À la main (version web, ou si vous préférez)

1. Téléchargez `starfactory_dump.js` depuis la [dernière version](https://github.com/Dyamen1411/star-factory-releases/releases/latest) et placez-le dans `<instance>/kubejs/server_scripts/`.
2. Pour les icônes (facultatif), placez `starfactory_icons.js` dans `<instance>/kubejs/client_scripts/`. Attention, ce n'est pas le même dossier.
3. Suivez les étapes 3 à 5 ci-dessus.
4. Dans l'application, ouvrez **⚙ → Import recipes…** et choisissez les fichiers de `<instance>/kubejs/exported/starfactory/` : `recipes.json`, et `icons.json` si vous voulez les icônes. Vous pouvez aussi les déposer sur la page.

## Plusieurs modpacks

Chaque modpack a ses recettes, ses icônes, ses plans et ses usines. Le premier import en crée un. Son nom s'affiche en haut de la fenêtre, sur tous les écrans.

- **En ajouter un :** ouvrez **⚙ → Import recipes…** et importez les fichiers de l'autre pack. L'application demande où les mettre : **Update** met à jour le modpack ouvert, **New modpack** en crée un nouveau. Dans l'application de bureau, choisissez le dossier de l'autre pack avec **Change…**. Chaque modpack garde son propre dossier.
- **Passer de l'un à l'autre :** cliquez sur le nom en haut et choisissez-en un autre. Votre plan est enregistré, et l'application rouvre le dernier plan ouvert dans ce modpack. Dans la version web, chaque onglet peut avoir un modpack différent.
- **Rename…** (renommer) et **Delete…** (supprimer) sont dans le même menu. Supprimer un modpack supprime aussi ses plans de l'application, définitivement. L'application vous dit d'abord combien. [Son fichier](Enregistrer-et-partager#un-fichier-par-modpack) reste sur votre disque.

Si vous utilisiez déjà l'application avant l'arrivée des modpacks, tout ce que vous aviez se trouve dans un seul modpack. Vous pouvez le renommer.

## Bon à savoir

- **Sur un serveur**, la commande demande les droits d'opérateur. `recipes.json` est écrit sur le serveur, donc votre jeu ne peut pas créer les icônes. Utilisez plutôt un monde solo avec le même pack.
- **Les icônes** des objets, des fluides et des machines sont dessinées par votre propre jeu, avec vos packs de ressources. Une machine montre le bloc de son niveau de tension, et un multibloc son contrôleur. Si les machines n'ont pas d'icône, vos fichiers viennent d'un script plus ancien : relancez `/starfactory dump`.
- Les scripts ne font rien tant que vous ne lancez pas la commande. Vous pouvez les laisser installés.
- **⚠ Old recipe file** en haut de la fenêtre signale un fichier créé par un ancien script. Il fonctionne quand même. Cliquez dessus pour voir ce qui manque et comment le renouveler. Le fichier d'exemple affiche toujours cet avertissement.
- **⚠ Incomplete recipe file** signale un script à jour qui n'a pas pu tout lire dans votre pack, comme les [limites de trappes](Machines-et-courant#limites-de-trappes). L'application fonctionne quand même. Refaire le dump n'y changera rien : [signalez-le](Questions-et-solutions#signaler-un-problème) avec les avertissements `[starfactory]` du journal du jeu.
- Après un import, la page indique le nombre de recettes, d'objets, de fluides, de machines et d'icônes. Si les nouvelles recettes cassent le plan ouvert, elle dit quels nœuds sont touchés.
- **Remove from browser** supprime de l'application les recettes et les icônes du modpack ouvert. Ses plans et ses usines restent, prêts pour le prochain import.

## Étape suivante

[Créer votre premier plan](Premier-plan).
