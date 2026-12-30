*[English version](Assistant-access)*

# Accès des assistants

Avec l'accès des assistants (**Assistant access**), une application d'IA de votre ordinateur, comme **Claude Desktop** ou **Claude Code**, peut se servir de Star Factory pour vous. Demandez-lui comment fabriquer quelque chose dans votre pack, ou de dimensionner une ligne : elle lit les recettes de votre propre pack, essaie sa proposition dans le planificateur et ajoute le plan à votre [bibliothèque](Bibliotheque). Avec votre accord, elle peut aussi corriger ce que vous avez : modifier, ranger ou supprimer des plans, et modifier vos usines. Star Factory appelle une telle application d'IA un **assistant** (*Assistant*).

L'accès n'existe que dans l'application de bureau : la [version web](Installer-l-application#version-web) ne l'a pas. Il reste désactivé tant que vous ne l'activez pas.

## Ce qu'un assistant peut faire

Une fois l'accès activé, un assistant peut :

- **lire le modpack ouvert :** ses recettes, avec leur machine, leurs EU/t, leur durée, leurs chances et leur circuit, les objets et les fluides par les noms que vous employez, et les tags comme `#forge:oxygen` ;
- **lire ce que vous avez fait :** tous les plans, composants et templates de la bibliothèque avec leurs résultats, le plan ouvert à l'écran, et vos usines avec leur bilan ;
- **essayer des propositions :** il décrit un plan, et le planificateur le résout comme le ferait l'éditeur. Il obtient les machines, le courant, et ce qui manque ou n'est pas relié. Rien n'est enregistré ;
- **ajouter de nouveaux plans** à votre bibliothèque : plans, composants et templates, dans le dossier qu'il choisit ;
- **créer des usines,** vides ou copiées d'une des vôtres ;
- **essayer des changements dans une usine :** ajouter ou retirer des lignes, changer leurs exemplaires ou leur façon de tourner, et voir comment l'usine tournerait alors. Rien n'est enregistré ;
- **modifier, déplacer ou supprimer** les plans, composants et templates que vous avez, et **modifier une usine**, mais seulement une fois que vous avez accepté, dans Star Factory. Voir [Quand un assistant demande à modifier quelque chose](#quand-un-assistant-demande-à-modifier-quelque-chose).

### Ses outils

Votre application d'IA affiche ces noms quand l'assistant s'en sert.

| Outil | Ce qu'il donne à l'assistant |
|---|---|
| `get_modpack` | Le nom du modpack ouvert, ses types de recettes, et le **Max unlocked tier** du plan ouvert à l'écran |
| `find_resources` | Les objets, fluides et tags dont le nom ou l'identifiant contient les mots demandés |
| `search_recipes` | Les recettes qui produisent ou consomment quelque chose, d'un type de recette, ou qu'une machine peut faire, jusqu'à un tier, une page à la fois. Pour une machine, il trouve aussi les recettes des autres types de recettes qu'elle accepte, comme pour un multibloc qui fait plusieurs sortes de recettes |
| `get_recipe` | Une recette en entier : machines, tier, EU/t, durée, entrées et sorties avec leurs chances, circuit, et conditions comme la température des bobines |
| `list_plans` | Tous les éléments de la bibliothèque : leur nom, leur type (plan ou composant, template ou non), leur dossier, leurs labels et leur version |
| `list_factories` | Vos usines, et celle que montre l'écran **Factory** |
| `get_factory` | Une usine comme la montre son écran : ses lignes avec leur charge et leur cadence, le bilan de chaque ressource, les entrées partagées, les sorties aléatoires et le courant. Court par défaut : il laisse de côté ce qui vaut zéro, et peut ne donner que certaines lignes, ou que les problèmes. Pour une ligne ralentie, il donne la chaîne des causes : ce qui lui manque, quelle ligne le produit, et ce qui manque à cette ligne à son tour. Il peut aussi donner l'usine telle qu'elle tournerait avec une liste de changements, sans les enregistrer |
| `get_plan` | Un plan de la bibliothèque, ou le plan ouvert à l'écran, avec ses résultats et ses problèmes |
| `solve_draft` | Les résultats et les problèmes d'un plan qu'il décrit. Rien n'est enregistré |
| `save_plan` | Ajoute à la bibliothèque un plan qu'il décrit, ou qu'il a essayé, par sa clé, comme nouveau plan, dans un dossier s'il en choisit un |
| `create_factory` | Crée une usine, vide ou copiée d'une des vôtres |
| `update_plan` | Modifie des plans, composants ou templates de la bibliothèque, une fois que vous avez accepté |
| `move_plans` | Déplace des plans, composants ou templates dans un dossier, une fois que vous avez accepté |
| `delete_plans` | Supprime des plans, composants ou templates, une fois que vous avez accepté |
| `propose_factory_changes` | Modifie une usine avec une liste de changements, une fois que vous avez accepté |
| `get_change` | Si vous avez accepté un changement, quand vous avez mis plus de temps à répondre que l'appel n'attend |

Les chiffres sont toujours par seconde, en EU/t, en ticks et en mB, quelles que soient les unités choisies dans l'application. L'assistant les convertit pour vous.

Les outils qui modifient quelque chose sont signalés comme tels à votre application d'IA : elle peut donc vous demander votre accord avant de s'en servir, elle aussi.

### Des propositions avec vos pièces

Une proposition peut poser vos [composants](Composants-et-usine#composants) comme vous le faites dans l'éditeur, qu'ils s'adaptent, en copies entières ou en nombre fixe de copies, et vos [templates](Composants-et-usine#templates) pour les matériaux qu'elle choisit. Elle peut apporter de nouveaux composants, être elle-même un composant ou un template, ou être un plan qui suit un template.

Le planificateur dit à l'assistant ce qui ne va pas dans sa proposition :

- les entrées et les sorties qu'il n'a pas reliées, et les entrées qui manqueraient ;
- les recettes, objets, fluides, machines ou matériaux que votre pack n'a pas, avec ceux qu'il voulait peut-être dire ;
- les réglages avec lesquels les machines ne peuvent pas faire la recette ;
- un composant posé dans lui-même, et les matériaux pour lesquels il manque une étape à un template.

Le planificateur ne relie jamais deux ports de lui-même : un lien deviné cacherait une erreur. L'assistant corrige sa proposition jusqu'à ce qu'elle marche, puis l'enregistre.

Une proposition peut utiliser ce qu'a l'éditeur, comme une [machine qui s'alimente elle-même](Construire-un-plan#relier-les-machines) ou un [apport d'appoint](Lire-le-bilan#apports-dappoint).

### Ce que le bilan lui dit

En plus de ce que vous voyez dans le panneau de résultats, l'assistant obtient pour chaque machine :

- **ce dont elle a besoin sans jamais le consommer,** comme un catalyseur, un moule ou une lentille. Cela ne prend ni lien ni apport : vous le mettez une fois dans la machine. Un lien vers lui est refusé, avec cette raison ;
- **sa marge :** le débit des objectifs du plan auquel ces machines seraient pleines. Demander ce débit les remplit à 100 %.

### Ses raccourcis

Un assistant a quelques raccourcis que vous n'avez pas dans l'éditeur. Vous ne les voyez jamais : le plan qu'il enregistre les a écrits en entier, comme s'il avait réglé chaque nœud lui-même.

- **Des valeurs par défaut :** un tier, une energy hatch, une bobine et un overclock pour toutes les machines d'une proposition, au lieu de chacune. Chaque machine ne prend que ce qui la concerne : une hatch seulement sur un multibloc, une bobine seulement là où elle compte pour la recette.
- **Un objectif pour chaque sortie non reliée :** une machine qui a beaucoup de sorties, comme une tour de distillation, peut envoyer chaque sortie que rien d'autre ne prend vers son propre objectif de surplus, au nom de la ressource.
- **Des propositions par clé :** chaque proposition qu'il essaie reçoit une clé, comme `draft:3`. Une proposition suivante peut la poser comme composant par cette clé, sans la réécrire. Les clés durent jusqu'à la fermeture de Star Factory : c'est en l'enregistrant qu'on garde une proposition, et il peut enregistrer une proposition essayée par sa clé, sans la réécrire.

## Ce qu'il ne fait jamais

- Il ne modifie, ne déplace et ne supprime jamais un plan, un composant, un template ou une usine que vous avez sans que vous l'acceptiez dans Star Factory. Ajouter ne demande rien, puisque cela ne remplace jamais rien : un nouveau plan ou une nouvelle usine dont vous avez déjà le nom reçoit un numéro.
- Il ne change jamais de modpack ouvert, de plan ouvert ni d'écran. Quand il ajoute un plan ou une usine, vous recevez seulement une notification.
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

### Après une mise à jour

Une application d'IA lit les outils de Star Factory quand elle s'y connecte. Après une mise à jour de Star Factory, ses nouveaux outils n'apparaissent qu'une fois l'application reconnectée :

- **Claude Code :** tapez `/mcp` et reconnectez `star-factory`, ou ouvrez une nouvelle session.
- **Claude Desktop :** quittez-le complètement, puis relancez-le.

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
- « Range mes plans de pétrole dans un dossier Raffinerie, et corrige les notes du plan de craquage. »
- « Essaie deux exemplaires de plus de la ligne d'oxygène dans mon usine, et propose-le si la pénurie disparaît. »

Votre application d'IA peut vous demander votre accord avant chaque outil que l'assistant utilise. C'est un réglage de l'application d'IA.

### Quand un assistant ajoute un plan

- Une notification apparaît dans la barre en haut de la fenêtre, à côté du nom du fichier de recettes, par exemple *Claude Code added Steel line* (Claude Code a ajouté Steel line). **Open** ouvre le plan. Tant que vous n'avez pas cliqué, le plan ouvert et votre écran restent tels quels. La notification reste jusqu'à ce que vous ouvriez le plan, que vous la fermiez avec **×**, ou qu'une autre la remplace.
- Le plan porte un label au nom de l'assistant, comme **Claude Desktop** ou **Claude Code**. Cliquez sur ce label dans la bibliothèque pour voir tout ce qu'il a ajouté.
- Les nouveaux composants qu'il apporte arrivent avec le plan, avec le même label, tous ensemble ou pas du tout.
- Ses nœuds sont rangés en colonnes, des apports vers les objectifs, comme le fait **Tidy** (`L`). Un plan qui suit un template est rangé comme son template.
- Si votre bibliothèque a déjà un plan de ce nom, le nouveau reçoit un numéro, comme *Steel line (2)*. Rien n'est remplacé.
- S'il a choisi un dossier, le plan et ses nouveaux composants y sont rangés. Les dossiers que vous n'avez pas encore sont créés.
- C'est ensuite votre plan : ouvrez-le, modifiez-le, déplacez-le ou supprimez-le comme les autres. L'assistant ne peut le modifier que comme n'importe lequel des vôtres : en vous le demandant d'abord.

Une proposition est enregistrée telle qu'elle est écrite, ou pas du tout : celle qui nomme quelque chose que votre pack n'a pas, ou dont un lien ne convient pas, est refusée. Les ports non reliés, les entrées manquantes et les problèmes de configuration des machines ne l'empêchent pas : le plan vous les montre, comme tout plan.

### Quand un assistant crée une usine

- La même notification apparaît, par exemple *Claude Code added the Factory North base* (Claude Code a ajouté l'usine North base). **Open** l'ouvre sur l'écran **Factory**. D'ici là, l'usine que vous avez ouverte reste ouverte.
- L'usine est vide, ou copiée d'une des vôtres : ses lignes avec leurs exemplaires et leur façon de tourner, ce qui ne manque jamais, **Count what is planned** et ses dossiers. La copie évolue ensuite de son côté.
- Si vous avez déjà une usine de ce nom, la nouvelle reçoit un numéro.
- Pour y ajouter des lignes, l'assistant vous le demande, comme pour toute modification d'une usine.

### Quand un assistant demande à modifier quelque chose

Chaque fois qu'un assistant veut modifier, déplacer ou supprimer quelque chose que vous avez, Star Factory vous le demande, une seule fois pour tous les éléments de cette demande. Une fenêtre s'affiche par-dessus tous les écrans, par exemple *Claude Code asks to change your Library* (Claude Code demande à modifier votre bibliothèque), ou *… asks to change a Factory* (… demande à modifier une usine). Pour chaque élément, elle dit :

- ce qui change, en mots : *Renamed to Hydrogen line* (renommé), *Node hydrogen changed* (nœud modifié), *Moved from Refinery to Gas* (déplacé), *Deleted* (supprimé), *Oxygen: 2 copies instead of 1* (2 exemplaires au lieu de 1)… ;
- pour un plan supprimé, les lignes d'usine qui le construisent et les plans qui l'utilisent ;
- pour un plan, ses résultats avant et après : machines, énergie et entrées manquantes ;
- pour une usine, son bilan avant et après : énergie, lignes à qui il manque quelque chose, et pénuries.

Cliquez sur **Accept** pour faire tous les changements d'un coup, ou sur **Decline** pour n'en faire aucun. `Échap` ne ferme pas la fenêtre : elle attend votre réponse. Quand plusieurs questions arrivent, elle dit combien suivent et les montre une par une.

**Si Star Factory n'est pas au premier plan,** son icône dans la barre des tâches attire votre attention, pour que vous voyiez la question pendant que vous êtes dans votre application d'IA.

**Prenez votre temps.** L'assistant attend votre réponse environ 45 secondes, parce que les applications d'IA abandonnent un appel qui dure plus longtemps. Ensuite, on lui dit que vous n'avez pas encore répondu. La question reste à l'écran, et l'assistant peut demander plus tard à Star Factory ce que vous avez choisi. Si Star Factory se ferme avant, la question disparaît, et rien ne change.

**Si vous l'avez modifié entre-temps.** L'assistant donne la version de chaque élément qu'il a lue. Si vous avez modifié le plan ou l'usine depuis, Star Factory refuse le changement sans vous le demander, et l'assistant le relit. Si vous le modifiez, ou déplacez un plan dans un autre dossier, pendant que la question est ouverte, accepter ne change rien, et l'assistant apprend pourquoi. C'est tout ou rien : si un des plans d'une suppression ne peut pas être supprimé, aucun ne l'est.

**Annuler.** Un changement accepté est une étape de l'historique d'annulation, au nom de l'assistant, par exemple *Changed Steel line for Claude Code* : dans la [bibliothèque](Bibliotheque) pour les plans, sur l'écran **Factory** pour une usine. S'il a modifié le plan ouvert dans le planificateur, celui-ci montre aussitôt la nouvelle version, et `Ctrl+Z` y revient aussi en arrière.

Ce que fait chaque sorte de changement :

- **Un plan modifié** reste le même élément : les lignes d'usine qui le construisent et les plans qui le posent le suivent. Une ligne affiche **Plan changed** jusqu'à ce que vous cliquiez sur **I built the change**, comme après votre propre modification. Les nœuds qui restent gardent leur place sur le canevas, et les nouveaux vont sous les autres.
- **Un plan déplacé** change seulement de dossier. Les dossiers que vous n'avez pas encore sont créés.
- **Un plan supprimé** part comme quand vous le supprimez vous-même : les lignes qui le construisaient affichent **Plan deleted**, et **Undo** le ramène avec son dossier et ses labels.
- **Une usine** peut recevoir ces changements : ajouter une ligne (un plan, ses exemplaires construits et prévus, sa façon de tourner), changer les exemplaires d'une ligne ou sa façon de tourner, retirer une ligne, cocher ou décocher **Never runs out** pour une ressource, et cocher ou décocher **Count what is planned**. Si l'écran **Factory** montre une autre usine, la fenêtre le dit : *Accepting opens North base on the Factory screen, where it is one step you can undo* (accepter ouvre North base sur l'écran Factory, où c'est une étape que vous pouvez annuler). Quand vous acceptez, l'écran **Factory** montre cette usine. L'écran où vous êtes ne change pas.

Avant de proposer des changements à une usine, l'assistant peut les essayer de son côté et voir comment l'usine tournerait, sans rien enregistrer.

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
| Waiting for the player (il attend votre réponse) | Une question vous attend dans Star Factory : répondez-y, puis dites-le à l'assistant. Il demande à Star Factory ce que vous avez choisi |
| Nothing was asked (rien n'a été demandé) : un élément a changé depuis sa lecture | Rien : vous l'avez modifié depuis, donc l'assistant le relit avant de vous demander |
| The player accepted, but nothing changed (vous avez accepté, mais rien n'a changé) : il a changé pendant la question | Vous avez modifié l'élément pendant que la question était ouverte. Demandez à l'assistant de le relire et de reproposer le changement |
| Star Factory knows no change "…" (Star Factory ne connaît pas ce changement) | Star Factory a été fermé depuis sa question, et la question est partie avec. Demandez-lui de vérifier les éléments et de redemander |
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

Si une notification dit qu'un plan *isn't in the Library any more* (n'est plus dans la bibliothèque), ou qu'une usine *isn't there any more* (n'existe plus), c'est qu'on l'a supprimé avant que vous cliquiez sur **Open**.
