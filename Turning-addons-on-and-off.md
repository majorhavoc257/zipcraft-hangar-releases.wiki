# Turning addons on and off

Click an addon's switch, or select it and press **Space**. The change is for the sim selected in the sidebar only. To turn an addon on in both sims, switch it in each, or tick both sims when you install it.

What happens depends on where the addon lives:

| Where | On | Off |
| --- | --- | --- |
| **Library** | A link is made in the sim's Community folder | The link is removed; the addon stays in the library |
| **Installer-managed** (PMDG, Fenix, ...) | The folder is renamed back into Community | The folder is renamed into `Community (off)` |
| **In Community** (plain folder) | Always on | Hangar offers to move it into the library first, then it can be switched |

## Installer-managed addons

These developers' addons are installed and updated by their own tools, which expect the files in a fixed place:

| Developer | Installer | Recognised by |
| --- | --- | --- |
| PMDG | PMDG Operations Center | `pmdg-` folders or PMDG as creator |
| Fenix | Fenix installer | `fnx-` folders or Fenix as creator |
| Orbx | Orbx Central | `orbx-` |
| Contrail | Contrail | `contrail-` |
| iniBuilds | iniManager | `inibuilds-` |
| FSLTL | FSLTL injector | `fsltl-` |

Hangar never moves these into the library, never updates them and never deletes them. It only switches them on and off by renaming their folder between `Community` and `Community (off)`, which sits next to Community on the same drive. The details pane says **Managed by ... Hangar only switches it on and off.**

Before you run one of these installers to update an addon, turn the addon **on** in Hangar, so the installer finds it where it expects.

## While MSFS is running

MSFS reads the Community folder only when it starts, and it locks files while it runs. So while the sim is open, Hangar saves your changes instead of making them:

- the switch shows as waiting, and the banner says how many changes will be made when MSFS closes;
- when MSFS closes, Hangar makes them and tells you;
- **Cancel them** in the banner drops all waiting changes.

Hangar notices the sim by its process, so this works however you started it.

## Undo

Every on/off change, profile switch and conflict fix is recorded. **Undo** in the toolbar (or **Ctrl+Z**) reverses the most recent one, and you can keep pressing it to go further back. Most messages about a change also have an **Undo** button. Undo needs MSFS to be closed.

Undo doesn't remove an installed addon or move an imported one back to Community. To get rid of an install, **Delete** it (it goes to the Recycle Bin).

## Broken links

If you delete or move a library folder outside Hangar, the link in Community is left pointing at nothing. Hangar lists these as **Broken link** and the banner offers **Remove them**. **Fix all safe ones** in Conflicts removes them too.

## Deleting an addon

Select a library addon and click **Delete**. It's turned off in every sim and its folder goes to the Windows Recycle Bin, so you can restore it from there. Installer-managed addons can't be deleted from Hangar; uninstall them with their own installer.
