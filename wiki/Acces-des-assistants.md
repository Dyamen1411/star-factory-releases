*[English version](Assistant-access)*

# Accès des assistants

Avec l'accès des assistants (**Assistant access**), une application d'IA de votre ordinateur, comme **Claude Desktop** ou **Claude Code**, peut se servir de Star Factory pour vous. Demandez-lui comment fabriquer quelque chose dans votre pack, ou de dimensionner une ligne : elle lit les recettes de votre propre pack, essaie sa proposition dans le planificateur et ajoute le plan à votre [bibliothèque](Bibliotheque). Star Factory appelle une telle application d'IA un **assistant** (*Assistant*).

L'accès n'existe que dans l'application de bureau : la [version web](Installer-l-application#version-web) ne l'a pas. Il reste désactivé tant que vous ne l'activez pas.

## Ce qu'un assistant peut faire

Une fois l'accès activé, un assistant peut :

- **lire le modpack ouvert :** ses recettes, avec leur machine, leurs EU/t, leur durée, leurs chances et leur circuit, les objets et les fluides par les noms que vous employez, et les tags comme `#forge:oxygen` ;
- **lire ce que vous avez fait :** tous les plans, composants et templates de la bibliothèque avec leurs résultats, le plan ouvert à l'écran, et vos usines avec leur bilan ;
- **essayer des propositions :** il décrit un plan, et le planificateur le résout comme le ferait l'éditeur. Il obtient les machines, le courant, et ce qui manque ou n'est pas relié. Rien n'est enregistré ;
- **ajouter de nouveaux plans** à votre bibliothèque : plans, composants et templates.

### Ses outils

Votre application d'IA affiche ces noms quand l'assistant s'en sert.

| Outil | Ce qu'il donne à l'assistant |
|---|---|
| `get_modpack` | Le nom du modpack ouvert, ses types de recettes, et le **Max unlocked tier** du plan ouvert à l'écran |
| `find_resources` | Les objets, fluides et tags dont le nom ou l'identifiant contient les mots demandés |
| `search_recipes` | Les recettes qui produisent ou consomment quelque chose, ou d'un type de recette, jusqu'à un tier, une page à la fois |
| `get_recipe` | Une recette en entier : machines, tier, EU/t, durée, entrées et sorties avec leurs chances, circuit, et conditions comme la température des bobines |
| `list_plans` | Tous les éléments de la bibliothèque : leur nom, leur type (plan ou composant, template ou non), leur dossier et leurs labels |
| `list_factories` | Vos usines, et celle que montre l'écran **Factory** |
| `get_factory` | Une usine comme la montre son écran : ses lignes avec leur charge et leur cadence, le bilan de chaque ressource, les entrées partagées, les sorties aléatoires et le courant |
| `get_plan` | Un plan de la bibliothèque, ou le plan ouvert à l'écran, avec ses résultats et ses problèmes |
| `solve_draft` | Les résultats et les problèmes d'un plan qu'il décrit. Rien n'est enregistré |
| `save_plan` | Ajoute à la bibliothèque un plan qu'il décrit, comme nouveau plan |

Les chiffres sont toujours par seconde, en EU/t, en ticks et en mB, quelles que soient les unités choisies dans l'application. L'assistant les convertit pour vous.

### Des propositions avec vos pièces

Une proposition peut poser vos [composants](Composants-et-usine#composants) comme vous le faites dans l'éditeur, qu'ils s'adaptent, en copies entières ou en nombre fixe de copies, et vos [templates](Composants-et-usine#templates) pour les matériaux qu'elle choisit. Elle peut apporter de nouveaux composants, être elle-même un composant ou un template, ou être un plan qui suit un template.

Le planificateur dit à l'assistant ce qui ne va pas dans sa proposition :

- les entrées et les sorties qu'il n'a pas reliées, et les entrées qui manqueraient ;
- les recettes, objets, fluides, machines ou matériaux que votre pack n'a pas, avec ceux qu'il voulait peut-être dire ;
- les réglages avec lesquels les machines ne peuvent pas faire la recette ;
- un composant posé dans lui-même, et les matériaux pour lesquels il manque une étape à un template.

Le planificateur ne relie jamais deux ports de lui-même : un lien deviné cacherait une erreur. L'assistant corrige sa proposition jusqu'à ce qu'elle marche, puis l'enregistre.

## Ce qu'il ne fait jamais

- Il ne modifie, ne remplace et ne supprime jamais un plan, un composant, un template ou une usine que vous avez.
- Il ne change jamais de modpack ouvert, de plan ouvert ni d'écran. Quand il ajoute un plan, vous recevez seulement une notification.
- Il n'ouvre jamais Star Factory ni une fenêtre de lui-même.
- Il ne lit que le modpack ouvert dans l'application.
- Tant que l'accès est désactivé, il ne lit rien du tout.

## Ce qui part vers le service d'IA

L'accès des assistants n'envoie rien sur le réseau : Star Factory ne parle qu'aux applications d'IA de cet ordinateur, par un canal que seul votre compte utilisateur peut ouvrir, sans aucun port réseau. La seule chose que l'application fait en ligne, c'est chercher une [nouvelle version](Installer-l-application#mises-à-jour) au démarrage, et cela n'envoie ni vos plans ni vos recettes.

Mais ce qu'un assistant lit, comme les recettes, les noms des plans et les chiffres, entre dans votre conversation. Votre application d'IA l'envoie à son service d'IA, comme tout ce que vous lui écrivez. Pour Claude Desktop et Claude Code, c'est Anthropic. N'activez l'accès que si cela vous convient.

## L'activer

1. Ouvrez **⚙ → Assistant access…**.
2. Cochez **Let Assistants use Star Factory** (laisser les assistants utiliser Star Factory).

Il reste activé pour tous les modpacks, même après un redémarrage, jusqu'à ce que vous le décochiez.

**Connected now** (connectés en ce moment) liste par leur nom les assistants connectés. Plusieurs peuvent l'être à la fois, comme Claude Desktop et Claude Code. Un assistant y apparaît même quand l'accès est désactivé, mais il ne peut alors rien lire.

## Configurer votre application d'IA

Votre application d'IA lance le programme de Star Factory dans un mode sans fenêtre, qui transmet ses messages à l'application ouverte. Sous **Set up an Assistant** (configurer un assistant), la fenêtre montre, après **Assistants start**, le chemin que lancent les applications d'IA, et copie ce dont chacune a besoin. Cela se fait une fois. Si vous déplacez Star Factory, ou le lancez depuis un autre fichier, copiez à nouveau.

### Claude Desktop

1. Cliquez sur **Copy for Claude Desktop**. Ce que vous copiez ressemble à ceci, avec le chemin de votre Star Factory :

   ```json
   {
     "mcpServers": {
       "star-factory": {
         "command": "C:\\Users\\vous\\AppData\\Local\\Star Factory\\star-factory.exe",
         "args": ["--mcp"]
       }
     }
   }
   ```

2. Dans Claude Desktop, ouvrez **Settings → Developer → Edit Config**. Ce bouton montre le fichier `claude_desktop_config.json` : ouvrez-le dans un éditeur de texte, comme le Bloc-notes sous Windows ou TextEdit sous macOS. Passez par ce bouton plutôt que de chercher le fichier vous-même : son emplacement dépend de la façon dont Claude Desktop a été installé.
3. Ajoutez ce que vous avez copié au fichier. Il contient en général déjà d'autres réglages de Claude Desktop : gardez-les.
   - **D'autres réglages, mais pas de `"mcpServers"` :** collez les lignes qui vont de `"mcpServers"` à la `}` qui le ferme juste après la première `{` du fichier, avec une virgule après elles :

     ```
     {
       "mcpServers": {
         "star-factory": {
           "command": "C:\\Users\\vous\\AppData\\Local\\Star Factory\\star-factory.exe",
           "args": ["--mcp"]
         }
       },
       "preferences": { … }
     }
     ```

   - **Déjà un `"mcpServers"`**, parce qu'un autre outil est configuré : collez seulement l'entrée `"star-factory"` à l'intérieur, avec une virgule après l'entrée qui la précède :

     ```
     {
       "mcpServers": {
         "un-autre-outil": { … },
         "star-factory": {
           "command": "C:\\Users\\vous\\AppData\\Local\\Star Factory\\star-factory.exe",
           "args": ["--mcp"]
         }
       },
       "preferences": { … }
     }
     ```

   - **Un fichier vide :** collez tout.
4. Enregistrez le fichier. Quittez complètement Claude Desktop, puis relancez-le : fermer sa fenêtre ne suffit pas. Sous Windows, faites un clic droit sur son icône près de l'horloge, puis **Quit**. Sous macOS, appuyez sur `⌘Q` dans l'application.

Star Factory marche alors dans les conversations de Claude Desktop et dans son onglet **Code** : l'onglet Code n'a rien à configurer de plus. Si Claude Desktop dit au démarrage qu'il ne peut pas lire ses réglages, une virgule ou une accolade est mal placée : comparez le fichier aux exemples ci-dessus.

### Claude Code

1. Cliquez sur **Copy for Claude Code**. Cela copie une commande comme `claude mcp add --scope user star-factory "--" "C:\…\star-factory.exe" --mcp`.
2. Collez-la dans PowerShell sous Windows, ou dans un terminal sous Linux et macOS, et appuyez sur `Entrée`.

Claude Code trouve alors Star Factory dans tous les dossiers. Tapez `/mcp` dans Claude Code pour voir s'il est connecté. Sous Windows, les guillemets autour de `--` sont voulus : sans eux, PowerShell le garde pour lui.

Pour le configurer à nouveau, par exemple après avoir déplacé Star Factory, supprimez d'abord l'ancienne entrée :

```sh
claude mcp remove --scope user star-factory
```

### Autres applications d'IA

Toute application qui sait lancer un serveur MCP local (du type « stdio ») peut se servir de Star Factory. Donnez-lui :

- la commande : le chemin affiché après **Assistants start** ;
- un seul argument : `--mcp` ;
- un nom, comme `star-factory`.

Beaucoup d'applications acceptent une entrée comme celle de Claude Desktop : **Copy for Claude Desktop** vous en donne une.

Les connecteurs qu'un service d'IA joint par internet ne peuvent pas joindre Star Factory, qui n'écoute pas le réseau.

## L'utiliser

Gardez Star Factory ouvert, avec l'accès activé, pendant que vous parlez à l'assistant. Demandez ensuite avec vos propres mots, par exemple :

- « Comment je fais de l'acier inoxydable dans mon pack, avec ce que je peux construire en HV ? »
- « Regarde le plan que j'ai ouvert : pourquoi il lui manque de l'oxygène ? »
- « Quelle ligne de mon usine ne suit pas ? »
- « Fais une ligne qui produit 2 lingots d'acier par seconde avec mon composant Oxygen, puis enregistre-la. »

Votre application d'IA peut vous demander votre accord avant chaque outil que l'assistant utilise. C'est un réglage de l'application d'IA.

### Quand un assistant ajoute un plan

- Une notification apparaît dans la barre en haut de la fenêtre, à côté du nom du fichier de recettes, par exemple *Claude Code added Steel line* (Claude Code a ajouté Steel line). **Open** ouvre le plan. Tant que vous n'avez pas cliqué, le plan ouvert et votre écran restent tels quels. La notification reste jusqu'à ce que vous ouvriez le plan, que vous la fermiez avec **×**, ou qu'une autre la remplace.
- Le plan porte un label au nom de l'assistant, comme **Claude Desktop** ou **Claude Code**. Cliquez sur ce label dans la bibliothèque pour voir tout ce qu'il a ajouté.
- Les nouveaux composants qu'il apporte arrivent avec le plan, avec le même label, tous ensemble ou pas du tout.
- Ses nœuds sont rangés en colonnes, des apports vers les objectifs, comme le fait **Tidy** (`L`). Un plan qui suit un template est rangé comme son template.
- Si votre bibliothèque a déjà un plan de ce nom, le nouveau reçoit un numéro, comme *Steel line (2)*. Rien n'est remplacé.
- C'est ensuite votre plan : ouvrez-le, modifiez-le, déplacez-le ou supprimez-le comme les autres. L'assistant ne peut pas le modifier.

Une proposition est enregistrée telle qu'elle est écrite, ou pas du tout : celle qui nomme quelque chose que votre pack n'a pas, ou dont un lien ne convient pas, est refusée. Les ports non reliés, les entrées manquantes et les problèmes de configuration des machines ne l'empêchent pas : le plan vous les montre, comme tout plan.

## En cas de problème

### Ce que l'assistant vous dit

L'assistant peut le dire avec ses propres mots, et souvent en anglais.

| L'assistant dit | Que faire |
|---|---|
| Star Factory isn't open (Star Factory n'est pas ouvert) | Lancez l'application de bureau Star Factory, vérifiez que l'accès est activé, puis redemandez. L'assistant ne l'ouvre jamais pour vous |
| Assistant access is off (l'accès est désactivé) | Ouvrez **⚙ → Assistant access…** et cochez **Let Assistants use Star Factory** |
| No modpack is open, ou no modpack recipes are open (aucun modpack, ou aucune recette, n'est ouvert) | Ouvrez un modpack, ou importez ses recettes avec **⚙ → Import recipes…** : voir [Importer les recettes](Importer-les-recettes) |
| No plan is open (aucun plan n'est ouvert) | Ouvrez le plan dont vous parlez, ou donnez son nom à l'assistant |
| The open modpack has no … (le modpack ouvert n'a pas cet objet, ce fluide, ce tag, cette recette ou ce type de recette), ou aucun plan ni aucune usine n'a cet identifiant | En général rien : l'assistant le cherche à nouveau. Si vous êtes sûr que votre pack l'a, votre fichier de recettes est peut-être ancien : relancez `/starfactory dump` |
| Nothing was saved: the planner can't take this draft as it is written (rien n'a été enregistré) | Rien : l'assistant corrige sa proposition et l'enregistre à nouveau. Votre bibliothèque n'a pas changé |
| Nothing was saved: Star Factory's storage is full (le stockage est plein) | Supprimez des plans dont vous n'avez plus besoin dans la [bibliothèque](Bibliotheque), puis redemandez |
| Star Factory stopped this solve before it ended (le calcul a été arrêté) | Demandez-lui de réessayer |
| Star Factory could not do that, ou the planner could not solve this plan | [Signalez le problème](Questions-et-solutions#signaler-un-problème), avec le message |

Les autres messages, sur ce qu'un outil a reçu, s'adressent à l'assistant : il se corrige tout seul.

**L'application d'IA n'affiche pas les outils de Star Factory,** ou dit que Star Factory n'a pas pu démarrer. Vérifiez que le chemin affiché après **Assistants start** existe toujours, ou copiez à nouveau la configuration. Pour Claude Desktop, vérifiez aussi le fichier : une virgule ou une accolade en moins le casse. Quittez ensuite complètement l'application d'IA et relancez-la.

### Ce que la fenêtre vous dit

| La fenêtre dit | Ce que cela veut dire, et que faire |
|---|---|
| Another Star Factory window answers Assistants | Deux fenêtres de Star Factory sont ouvertes, et les assistants passent par l'autre. Celle-ci prend le relais quand l'autre se ferme |
| Assistants can't reach this window | Relancez Star Factory. Sous Linux ou macOS, si le message nomme un dossier de `/tmp` que seul cet utilisateur devrait pouvoir ouvrir, supprimez ce dossier et relancez Star Factory. Si cela continue, [signalez le problème](Questions-et-solutions#signaler-un-problème) |
| Star Factory runs from a folder that changes each time it starts | AppImage sous Linux : lancez Star Factory depuis son fichier AppImage, puis copiez à nouveau |
| Star Factory runs from a temporary place | macOS : déplacez Star Factory dans Applications, ouvrez-le depuis là, puis copiez à nouveau |
| The path of Star Factory has characters that an Assistant's settings can't hold | Déplacez Star Factory dans un dossier au nom plus simple, puis copiez à nouveau |
| Star Factory can't tell where it runs from | Configurez votre application d'IA à la main, comme dans [Autres applications d'IA](#autres-applications-dia), avec le chemin du programme Star Factory |
| The clipboard refused it | Sélectionnez le texte dans la case en dessous et copiez-le avec `Ctrl+C` (`Cmd+C` sous macOS) |

Si une notification dit qu'un plan *isn't in the Library any more* (n'est plus dans la bibliothèque), il a été supprimé avant que vous cliquiez sur **Open**.
