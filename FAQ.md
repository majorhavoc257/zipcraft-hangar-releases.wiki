# FAQ

## Is it safe? Can Hangar lose my addons?

Turning an addon off only removes a link or renames a folder; it never deletes addon files. **Delete** and **Update existing** send the old folder to the Recycle Bin. Every on/off change, profile switch and conflict fix can be undone. See [The library and links](How-the-library-works#safety).

## Do I need both MSFS 2020 and 2024?

No. Hangar works with either one, or both. With both, one library copy of an addon can be on in each sim separately.

## Does it work with the Microsoft Store / Xbox app version?

Yes, for both 2020 and 2024, as well as Steam. If you have the same sim from both stores, each shows separately in the sidebar.

## Will my addons load slower because of the links?

No. MSFS reads through a junction exactly as it reads a normal folder.

## Can the library be on a different drive from MSFS?

Yes. Junctions work across drives, as long as the library drive is NTFS. Installer-managed addons stay on their own drive, since they're only renamed.

## Why won't Hangar move my PMDG / Fenix / Orbx addons into the library?

Their installers and updaters expect the files where they put them. Hangar leaves them there and only switches them on and off. See [installer-managed addons](Turning-addons-on-and-off#installer-managed-addons).

## Can I use it alongside MSFS Addons Linker or another manager?

It's best to pick one. Hangar only manages links into its own library and leaves links made by other tools alone, but those addons are still loaded by MSFS and still checked for conflicts. If you switch from another linker, turn everything off there, move the addon folders into Community (or straight into your new library folder), then run Hangar's setup.

## Does it change anything in MSFS itself?

No. It doesn't touch `UserCfg.opt`, the Official folders or the sim's install. It only works in Community, `Community (off)` and your library.

## How do I stop using Hangar and put everything back?

1. Turn on every addon you want to keep (for example, select **Turned off** and switch them on).
2. Close Hangar.
3. For each sim, open the Community folder in Explorer. Each linked addon has a small arrow on its icon. Delete the link (this deletes only the link) and move the real folder from your library into Community. Move anything in `Community (off)` back into Community.
4. Uninstall Hangar.

## Where are my settings?

`%APPDATA%\ZipCraft Hangar\settings.json`. Use [Backup](Settings-and-backup#backup) to move them to another PC.

## Is it free?

Yes.

## Does it work on Mac or Linux?

No. MSFS is Windows-only, and Hangar is too.
