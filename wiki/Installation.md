*[Version française](Installer-l-application)*

# Installation

Download the file for your system from the [latest release](https://github.com/Dyamen1411/star-factory-releases/releases/latest).

| System | File | What to do |
|---|---|---|
| Windows | `Star.Factory_…_x64-setup.exe` | Run the installer |
| Windows, without installing | `star-factory-…-windows-portable.exe` | Run it directly |
| macOS (Intel and Apple Silicon) | `Star.Factory_…_universal.dmg` | Open it and drag Star Factory to Applications |
| Linux | `Star.Factory_…_amd64.AppImage` | Make it executable (`chmod +x`), then run it |
| Debian, Ubuntu | `Star.Factory_…_amd64.deb` | Install the package. It needs WebKitGTK 4.1 |

The AppImage is much larger than the `.deb` because it brings its own web engine.

Some versions have no macOS file. Their page then links to the last version that has one.

## Warning at first launch

The apps are not code-signed, so Windows and macOS show a warning the first time.

- **Windows**, "Windows protected your PC": click **More info**, then **Run anyway**.
- **macOS**, "cannot be opened because the developer cannot be verified": right-click the app, choose **Open**, then **Open** again. You can also allow it in **System Settings → Privacy & Security**.

## Updates

When it starts, the app looks for a newer version and asks before doing anything.

- **Update and restart** downloads it, installs it and restarts the app. Your plans and recipes are kept.
- **Not now** closes the question until the next start.

The portable Windows version can't replace itself: it opens the download page instead. The `.deb` version asks for your password. Versions before 0.1.23 never check: download a newer one by hand once.

This check is the only time the app uses the network.

## Web version

`star-factory-web-….zip` holds the same app as a website. Unzip it into a folder and serve that folder, for example:

```sh
npx serve my-folder
```

Then open the address it prints. Opening `index.html` directly does not work. To reach it from another computer, serve it over HTTPS.

The web version has everything except these: linking the modpack folder, saving every change to the modpack's file by itself, updates and [Assistant access](Assistant-access).

## Next step

[Import your recipes](Importing-recipes).
