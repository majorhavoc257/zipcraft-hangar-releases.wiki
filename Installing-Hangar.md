# Installing Hangar

## Requirements

- Windows 10 or Windows 11, 64-bit
- Microsoft Flight Simulator 2020 and/or 2024, from Steam or the Microsoft Store (Xbox app). Hangar works with either sim on its own, or both side by side.
- An NTFS drive for your addon library. Hangar uses directory junctions, which need NTFS. Every normal Windows internal drive is NTFS.

## Download and install

1. Go to the [latest release](https://github.com/majorhavoc257/zipcraft-hangar-releases/releases/latest).
2. Under **Assets**, download `ZipCraft-Hangar-Setup-<version>.exe`. You can ignore the `.blockmap` and `latest.yml` files; they are for the auto-updater.
3. Run the installer. It installs for your Windows user only, so it doesn't need administrator rights, and you can change the install folder. It adds Start menu and desktop shortcuts.
4. Hangar starts and opens [first-run setup](First-run-setup).

### "Windows protected your PC"

If Windows SmartScreen shows this screen, the installer is not yet recognised by Microsoft's reputation service. Click **More info** and then **Run anyway**. You only see this once per new version, if at all.

## Updating Hangar

You don't need to download new versions yourself. A few seconds after Hangar starts it checks for a new version. When one is out, a message in the corner says **ZipCraft Hangar x is available** with a **Download** button. Once it has downloaded, **Version x is ready** offers **Restart** to finish. If you don't restart, the update installs the next time you close Hangar.

Turn this off with **Settings > About > Keep ZipCraft Hangar up to date automatically**. You can also check by hand in **Settings > About > Check for updates**.

Versions older than 1.0.2 can't update themselves. If you have one of those, download the latest installer once and run it over the top; your settings and library are kept.

## Uninstalling

Use **Settings > Apps > Installed apps** in Windows (or Control Panel > Programs) and uninstall **ZipCraft Hangar**.

Uninstalling the app leaves your library folder, your addons and the links in Community alone, so your sims keep working exactly as they were. If you want everything back as plain folders in Community, see [How do I stop using Hangar?](FAQ#how-do-i-stop-using-hangar-and-put-everything-back) before you uninstall.

Your settings (profiles, update sources, the undo list) are in `%APPDATA%\ZipCraft Hangar`. Delete that folder too if you want a completely clean slate.
