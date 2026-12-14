# The main window

![Main window](https://raw.githubusercontent.com/majorhavoc257/zipcraft-hangar-releases/main/docs/images/screenshot-light.png)

## Toolbar

| Button | What it does |
| --- | --- |
| **Install** | Pick zip, 7z or rar files to [install](Installing-addons) (Ctrl+O) |
| **Import** | Move plain folders that are in Community into the library. Greyed out when there are none. |
| **Profiles** | Save, apply and update [profiles](Profiles-and-Fly) |
| **Updates** | Check your addons for [updates](Addon-updates) |
| **Undo** | Undo the last change (Ctrl+Z) |
| Profile picker and **Fly** | Apply a profile (or keep the current addons) and start the sim. See [Fly](Profiles-and-Fly#the-fly-button). |
| Search | Filter the list by title, folder name or developer (Ctrl+F) |
| Moon / sun | Switch between light and dark |
| Sliders | [Settings](Settings-and-backup) |

## Sidebar

- **Sims**: each MSFS install Hangar found, with its store. A green dot means it's ready, a grey dot means its Community folder couldn't be found, and **running** means the sim is open. Click one to manage that sim's addons; on/off is separate for each sim.
- **Show**: **All addons**, **Turned on**, **Turned off**, **Conflicts** (the count is red for errors, amber for warnings), **Updates**, and **Official and Marketplace** if that's turned on in Settings.
- **Types**: Aircraft, Livery, Scenery, Misc and so on, read from each addon's `manifest.json`.
- **Profiles**: your saved profiles for this sim. Clicking one applies it.

## The addon list

| Column | Meaning |
| --- | --- |
| **On** | The switch. Click it to turn the addon on or off for this sim. A striped switch is waiting for MSFS to close. |
| **Addon** | Title and developer. An arrow on the left opens the liveries and sound packs for that aircraft. |
| **Type**, **Version**, **Size** | From the addon's manifest and its files |
| **Where** | **Library** (managed by Hangar), **PMDG installer** / **Fenix installer** / etc. (installer-managed), **In Community** (a plain folder not moved into the library), **Broken link** (a link whose folder is gone), **Official** |
| Flag | An amber or red triangle means it's part of a conflict; a download arrow means an update is out |

### Liveries and sound packs

Liveries and sound packs that belong to an aircraft are grouped under it and collapsed. The aircraft's row shows how many add-ons it has. Turn grouping off in **Settings > Addons > Group liveries and sound packs under their aircraft**. Searching always shows a flat list.

## Details pane

Select an addon to see its folder name, type (and which aircraft it's for), version, the MSFS version it needs, size and file count, dependencies, who manages it, and where it is on disk. Below that:

- any conflicts it's part of, with their fix buttons;
- for library addons, **Where updates come from** (see [Addon updates](Addon-updates));
- **Open folder**, **Move into library** (for plain Community folders) and **Delete** (library addons only; it goes to the Recycle Bin and is turned off in every sim).

With nothing selected, the pane shows how many addons are in the library and how much space they use.

## Status bar

The current sim, how many addons are on and off, how much is loaded, badges for **MSFS running** and changes **waiting**, and the library path.

## Banner

A line under the toolbar appears when something needs you: no sim found, a Community folder missing, changes queued while MSFS runs (with **Cancel them**), broken links in Community (with **Remove them**), or no library folder yet (with **Set up**).
