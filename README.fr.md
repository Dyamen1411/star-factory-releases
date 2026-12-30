*[English version](README.md)*

# Star Factory planner

**Planifiez vos lignes GregTech avant de les construire.** Star Factory est une application pour les modpacks basés sur GregTech CEu Modern (Minecraft 1.20.1). Reliez des recettes, dites combien vous voulez produire, et elle vous indique combien de machines construire, à quel tier, combien de courant elles consomment et ce qu'il manque encore.

**[⬇ Télécharger](https://github.com/Dyamen1411/star-factory-releases/releases/latest)** · **[📖 Wiki : mode d'emploi](https://github.com/Dyamen1411/star-factory-releases/wiki/Accueil)** · **[Signaler un problème](https://github.com/Dyamen1411/star-factory-releases/issues)**

![Une ligne d'acier dans le planificateur](wiki/images/planner.png)

L'interface de l'application est en anglais. Le wiki est en français et en anglais.

## Ce qu'elle fait

- **Les recettes de votre pack.** Elles sont exportées depuis votre propre jeu, avec les modifications et les icônes de votre pack.
- **Par les deux bouts.** Fixez ce que vous voulez, ce que vous avez, ou les deux à la fois. Les boucles fonctionnent aussi.
- **Des machines bien dimensionnées.** Tiers, overclocks, bobines, trappes d'énergie et parallèles, avec un tableau pour comparer les tiers.
- **Le courant.** EU/t et ampères par tier, générateurs, dynamos lapidaires de Thermal et chaudières, en EU, RF ou FE.
- **Des réponses quand ça bloque.** **Why?** dit ce qui bloque le plan et propose des solutions.
- **Les grands projets.** Réutilisez un plan dans d'autres, voyez quelle ligne de l'usine ne suit plus et copiez la liste des machines à construire.
- **Votre IA, sur votre pack.** Dans l'application de bureau, Claude Desktop, Claude Code et d'autres applications MCP peuvent lire vos recettes, vos plans et vos usines, essayer des propositions dans le planificateur, ajouter de nouveaux plans et de nouvelles usines et, une fois que vous avez accepté dans l'application, corriger ce que vous avez. Désactivé tant que vous ne l'activez pas. Voir [Accès des assistants](https://github.com/Dyamen1411/star-factory-releases/wiki/Acces-des-assistants).
- **Privée.** Les plans sont des fichiers sur votre ordinateur. Aucun compte. L'application ne va en ligne que pour chercher des mises à jour.

## Installer

| Système | Fichier dans la [dernière version](https://github.com/Dyamen1411/star-factory-releases/releases/latest) | Quoi faire |
|---|---|---|
| Windows | `Star.Factory_…_x64-setup.exe` | Le lancer. `…-windows-portable.exe` marche sans installation |
| macOS | `Star.Factory_…_universal.dmg` | Glisser l'application dans Applications. Si le fichier n'y est pas, la page donne le lien de la dernière version qui l'a |
| Linux | `Star.Factory_…_amd64.AppImage` | Le rendre exécutable, puis le lancer. Ou installer le `.deb` |

Les applications ne sont pas signées. Un avertissement s'affiche donc au premier lancement :

- **Windows :** cliquez sur **Informations complémentaires → Exécuter quand même**.
- **macOS :** clic droit sur l'application, puis **Ouvrir**.

Plus de détails, dont la version web, dans [Installer l'application](https://github.com/Dyamen1411/star-factory-releases/wiki/Installer-l-application).

## Bien démarrer

1. Dans l'application, ouvrez **⚙ → Import recipes** et choisissez le dossier de votre modpack. Le pack doit contenir le mod KubeJS.
2. Lancez le jeu et ouvrez un monde. Revenez à l'écran titre, rouvrez le monde, puis tapez `/starfactory dump` dans le chat.
3. Revenez dans l'application : vos recettes sont là.
4. Suivez [Votre premier plan](https://github.com/Dyamen1411/star-factory-releases/wiki/Premier-plan).

Pas de jeu sous la main ? Importez [sample-recipes.json](examples/sample-recipes.json) pour essayer l'application.

## Modpacks compatibles

Les packs pour Minecraft 1.20.1 avec **GregTech CEu Modern** et **KubeJS**. L'application est développée et testée avec **Star Technology**. Les autres devraient fonctionner, mais n'ont pas encore été testés.

## Dans ce dépôt

- **[Releases](https://github.com/Dyamen1411/star-factory-releases/releases) :** les applications, la version web et les deux scripts pour le jeu. Les applications installées y cherchent leurs mises à jour.
- **`wiki/` :** la source du [wiki](https://github.com/Dyamen1411/star-factory-releases/wiki/Accueil). Modifiez les pages ici, pas sur le wiki : chaque changement sur `master` remplace tout le wiki.
- **`examples/` :** les recettes d'exemple.

Le code source de l'application n'est pas public.

*Star Factory est un projet de fan, sans lien avec Mojang, GregTech CEu ou Star Technology.*
