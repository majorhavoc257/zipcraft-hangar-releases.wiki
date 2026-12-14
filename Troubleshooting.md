# Troubleshooting

## Hangar doesn't find my sim

Hangar reads `UserCfg.opt` from the places listed in [First-run setup](First-run-setup#1-check-the-sims-it-found). If your sim isn't listed:

1. Start MSFS once and get to the main menu, so it writes `UserCfg.opt`, then close it and press **F5** in Hangar.
2. If it still isn't found, open **Settings > Addons > Add a Community folder by hand** and pick the sim's `Community` folder. In MSFS, the packages path is shown under **Options > General > Data** (2020) or in **Settings > General Options > Data** (2024).

If the banner says a sim's Community folder is missing, the path in `UserCfg.opt` no longer exists (for example after moving the packages folder). Use **Choose folder** in the banner.

## An addon I turned on doesn't show in MSFS

- Was MSFS running? Changes wait until it closes, then apply. Restart the sim afterwards.
- Check **Conflicts** for that addon: a package one folder too deep or with no `manifest.json` won't load. Use **Move it up one folder**.
- For MSFS 2020, a missing `layout.json` means the sim can't see the files: **Rebuild layout.json**.
- Check you turned it on for the right sim. On/off is separate for 2020 and 2024.
- Some MSFS 2020 addons don't work in 2024 and the other way round. Check the addon's page.

## "The library cannot be inside a Community folder"

MSFS would load everything in it twice. Pick a folder outside every Community folder, for example `D:\MSFS Addons`.

## Turning addons on fails with the library on an external drive

Directory junctions need an NTFS drive. exFAT and FAT32 (common on USB sticks and some external drives) can't hold them. Put the library on an NTFS drive.

## A PMDG / Fenix / Orbx addon's installer can't find it

The addon is probably turned off, so it's in `Community (off)`. Turn it on in Hangar, run the installer, and turn it off again if you like.

## The right-click entry is missing

**Settings > Windows > Add "Install to MSFS" to the right-click menu**. On Windows 11 give it a few seconds; if it still isn't on the first menu, it's always under **Show more options**. Restarting Explorer (or signing out and in) also helps.

## Changes are stuck "waiting"

Hangar waits for the sim's process (`FlightSimulator.exe` or `FlightSimulator2024.exe`) to end. If MSFS crashed and left the process behind, end it in Task Manager. You can also click **Cancel them** in the banner.

## Install says the archive has no addon

There's no `manifest.json` anywhere inside. The download is probably an installer (`.exe`), a ReadMe, or an archive inside an archive. Open it and install the inner archive, or run the developer's installer.

## "GitHub answered 403" when checking updates

GitHub allows 60 checks an hour without signing in. Wait an hour and try again.

## Hangar's own update fails

Check **Settings > About > Check for updates** for the message. If it keeps failing, download the latest installer from [Releases](https://github.com/majorhavoc257/zipcraft-hangar-releases/releases/latest) and run it over the top. Your settings and library are kept.

## Starting over

To redo setup, use **Settings > Addons > Run setup again**. To reset Hangar completely, close it and delete `%APPDATA%\ZipCraft Hangar`. Your library folder and the links in Community are not touched by this.

## Reporting a bug

[Open an issue](https://github.com/majorhavoc257/zipcraft-hangar-releases/issues) with your Hangar version (Settings > About), Windows version, which sim and store, and what you did. A screenshot helps.
