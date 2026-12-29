*[English version](Installation)*

# Installer l'application

Téléchargez le fichier de votre système depuis la [dernière version](https://github.com/Dyamen1411/star-factory-releases/releases/latest).

| Système | Fichier | Quoi faire |
|---|---|---|
| Windows | `Star.Factory_…_x64-setup.exe` | Lancer l'installateur |
| Windows, sans installation | `star-factory-…-windows-portable.exe` | Le lancer directement |
| macOS (Intel et Apple Silicon) | `Star.Factory_…_universal.dmg` | L'ouvrir et glisser Star Factory dans Applications |
| Linux | `Star.Factory_…_amd64.AppImage` | Le rendre exécutable (`chmod +x`), puis le lancer |
| Debian, Ubuntu | `Star.Factory_…_amd64.deb` | Installer le paquet. Il a besoin de WebKitGTK 4.1 |

L'AppImage est bien plus lourde que le `.deb`, car elle contient son propre moteur web.

Certaines versions n'ont pas de fichier pour macOS. Leur page donne alors le lien de la dernière version qui en a un.

## Avertissement au premier lancement

Les applications ne sont pas signées. Windows et macOS affichent donc un avertissement la première fois.

- **Windows**, « Windows a protégé votre ordinateur » : cliquez sur **Informations complémentaires**, puis **Exécuter quand même**.
- **macOS**, le développeur ne peut pas être vérifié : clic droit sur l'application, **Ouvrir**, puis encore **Ouvrir**. Vous pouvez aussi l'autoriser dans **Réglages Système → Confidentialité et sécurité**.

## Mises à jour

Au démarrage, l'application cherche une version plus récente et demande votre accord avant de faire quoi que ce soit.

- **Update and restart** la télécharge, l'installe et redémarre l'application. Vos plans et vos recettes sont conservés.
- **Not now** ferme la question jusqu'au prochain démarrage.

La version portable de Windows ne peut pas se remplacer elle-même : elle ouvre la page de téléchargement. La version `.deb` demande votre mot de passe. Les versions antérieures à la 0.1.23 ne vérifient rien : téléchargez une fois une version plus récente à la main.

Cette vérification est le seul moment où l'application utilise le réseau.

## Version web

`star-factory-web-….zip` contient la même application sous forme de site. Décompressez l'archive dans un dossier, puis servez ce dossier, par exemple :

```sh
npx serve mon-dossier
```

Ouvrez ensuite l'adresse affichée. Ouvrir directement `index.html` ne fonctionne pas. Pour y accéder depuis un autre ordinateur, servez le dossier en HTTPS.

Il ne manque à la version web que le lien avec le dossier du modpack, l'enregistrement automatique du modpack dans son fichier, les mises à jour et l'[accès des assistants](Acces-des-assistants).

## Étape suivante

[Importer vos recettes](Importer-les-recettes).
