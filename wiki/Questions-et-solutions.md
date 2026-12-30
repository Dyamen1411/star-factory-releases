*[English version](Troubleshooting)*

# Questions et solutions

## Obtenir les recettes

**La commande `/starfactory` est inconnue.** Vérifiez que `starfactory_dump.js` est dans `kubejs/server_scripts/`, puis redémarrez le jeu. Sur un serveur, il faut les droits d'opérateur.

**Il manque les planches, les bûches ou d'autres combustibles.** L'export vient du premier monde ouvert après le lancement. Revenez à l'écran titre, rouvrez le monde et refaites `/starfactory dump`.

**Il n'y a pas d'icônes.** Vérifiez que `starfactory_icons.js` est dans `kubejs/client_scripts/`, et non dans `server_scripts/`. Redémarrez le jeu et refaites l'export dans un monde solo.

**« No modpack found in this folder ».** Choisissez le dossier qui contient `mods` et `kubejs`. Si l'application dit que le pack n'a pas KubeJS, ajoutez ce mod : le script en a besoin.

**La commande échoue.** Créez le fichier `kubejs/exported/starfactory/dump.flag` contenant `{}`, puis lancez `/reload`. L'export se fait alors sans la commande, mais seulement avec les recettes des machines GregTech, sans la cuisson au four ni les dynamos lapidaires. Supprimez ensuite ce fichier.

**« This recipe file is too old » ou « too new ».** Trop ancien : mettez le script à jour et refaites l'export. Trop récent : mettez l'application à jour.

## Planifier

**Un objectif ne reçoit rien, ou moins que demandé.** Cliquez sur **Why?** dans la barre du haut. Le plus souvent, une machine est freinée par un sous-produit qui n'a nulle part où aller : voir [Le surplus](Lire-le-bilan#le-surplus-cause-la-plus-fréquente).

**Une machine affiche « idle » (à l'arrêt).** Rien ne demande ce qu'elle produit. Reliez-la à un objectif qui a un débit, ou donnez un débit à un apport et réglez-le sur **Exactly**.

**Le nombre de machines diffère du jeu.** Vérifiez le tier, les trappes d'énergie, la bobine et le mode d'overclock, et cherchez un **⚠** sur le nœud. Lisez aussi la liste plus bas.

**Une recette que j'utilise n'apparaît pas.** L'application lit les recettes des machines GregTech et la cuisson au four. Elle n'a ni les recettes d'établi, ni celles des machines d'autres mods.

## L'application

**« The recipe storage could not be opened ».** Les données ont en général été écrites par une version dotée d'un moteur web plus récent.

1. Enregistrez chaque modpack dans un fichier (`Ctrl+S`).
2. Fermez l'application et déplacez son dossier de données :
   - Windows : `%LOCALAPPDATA%\io.github.dyamen1411.starfactory`
   - macOS : `~/Library/WebKit/io.github.dyamen1411.starfactory`
   - Linux : `~/.local/share/io.github.dyamen1411.starfactory`
3. Relancez l'application, réimportez vos recettes et ouvrez les fichiers (`Ctrl+O`).

**Une mise à jour échoue.** Cliquez sur **Open the download page** et installez la nouvelle version à la main. Vos plans sont conservés.

**Une application d'IA dit que Star Factory n'est pas ouvert, ou que l'accès des assistants est désactivé.** Voir [Accès des assistants](Acces-des-assistants#en-cas-de-problème).

## Ce que l'application ne compte pas

- **Câbles, tuyaux et convoyeurs :** ni pertes, ni limites. L'application calcule des quantités, pas l'agencement de votre base.
- **Démarrage et usure :** chaudières qui chauffent, turbines qui prennent de la vitesse, durabilité des rotors, cendres laissées par les chaudières.
- **Les autres dynamos et machines de Thermal**, et les gemmes qu'une dynamo lapidaire brûle encore quand son courant ne sert pas.
- **La pollution** qui ralentit les machines, et les EU que certaines utilisent pour lancer une recette.
- **Certaines machines spéciales de Star Technology :** trappes de parallélisme absolu, *throughput boosting*, *bulking*, *threading*, parallèles de chaleur de la Hellforge et overclocks supplémentaires des réflecteurs de fusion.
- **Les parallèles des multiblocs à vapeur,** et les chaudières solaires.
- **Au-delà des [limites de trappes](Machines-et-courant#limites-de-trappes) :** les parallèles limités par la place dans les bus, les mB que contient une trappe, les objets qui s'empilent par moins de 64, les bus et trappes de sortie, et les ampérages de trappes d'énergie qu'un multibloc accepte.

## Signaler un problème

[Ouvrez une issue](https://github.com/Dyamen1411/star-factory-releases/issues/new) avec :

- ce que vous avez fait et ce que vous attendiez ;
- le plan, avec **Plan → Copy as text** ;
- votre modpack, sa version et celle de l'application.

Les issues sont publiques.
