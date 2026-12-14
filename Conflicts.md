# Conflicts and how to fix them

Hangar checks everything that is turned on for the selected sim, including installer-managed addons, plain Community folders and (if listed) Official and Marketplace packages. Problems show up under **Conflicts** in the sidebar, with a triangle on each addon involved. The count is **red** when there are errors and **amber** for warnings.

![Conflicts with fix buttons](https://raw.githubusercontent.com/majorhavoc257/zipcraft-hangar-releases/main/docs/images/screenshot-conflict-fixes.png)

Each conflict names the addons involved and **who made each one**, so you can tell at a glance whose files clash. Click an addon's name to jump to it.

## What Hangar looks for

| Conflict | Level | What it means |
| --- | --- | --- |
| **Same package twice** | Error | One package name is in two places (for example the library and a plain Community folder, or Community and an extra folder). MSFS loads only one, and which one isn't predictable. |
| **Two addons ship the same files** | Warning | Both include some of the same files, so only one version of each is used. Often harmless, sometimes the cause of odd textures, missing gauges or wrong sounds. |
| **Two sceneries for one airport** | Warning | Two sceneries with the same ICAO code in their package names (for example two EHAA sceneries). Only one should be on. |
| **Missing dependency** | Warning | An addon's manifest lists a package that isn't installed, or is installed but turned off. Packages MSFS 2024 streams are not reported. |
| **Folder MSFS can't load** | Error | No `manifest.json`, or the package is one folder too deep (a common result of extracting a zip into its own folder). |
| **No layout.json** | Warning | MSFS 2020 needs `layout.json` to see a package's files. |
| **Broken link** | Error | A link in Community points to a folder that's gone. |
| Replaces an official package | Info | A Community package has the same name as an official one and replaces it. Usually intended (a fix or update). |

### What is *not* a conflict

- **Liveries and sound packs that patch their own aircraft.** These are meant to replace some of the aircraft's files. They show as info: "... replaces N files of ..., as intended."
- **Packages from the same developer sharing files.** PMDG's 737 and 777, for example, share files on purpose. Hangar treats packages as the same developer when they share a vendor prefix in the folder name (`pmdg-`, `fnx-`, ...) or the same creator in their manifest.

## Fixing conflicts

Every conflict has fix buttons. The recommended one is filled in. All fixes can be [undone](Turning-addons-on-and-off#undo).

| Conflict | Fixes |
| --- | --- |
| Same package twice | **Keep the one in ...** (the newest is recommended). The other copy moves to `Community (off)`, or, if it's just a link, the link is removed. |
| Two addons ship the same files / two sceneries for one airport | **Keep "A" on** or **Keep "B" on** turns the other off. **Keep both** (see below). |
| Dependency installed but off | **Turn ... on** |
| Dependency not installed | **Search for it** opens a search on flightsim.to |
| Package one folder too deep | **Move it up one folder** |
| No layout.json | **Rebuild layout.json**, the same way MSFSLayoutGenerator does. The old file, if any, is kept as `layout.json.bak`. |
| Broken links | **Remove them** in the banner |

### Fix all safe ones

When some fixes need no decision from you (turning on an installed dependency, moving a package up a folder, rebuilding `layout.json`, removing broken links), a bar at the top says how many, with **Fix all safe ones**. It runs them all and tells you what it did.

### Keep both

Sometimes two addons overlap and you know that's fine: a freeware and a payware scenery that cover different parts of an airport, or a mod that is meant to override another addon. Click **Keep both** on the conflict. It moves to a **Kept both** list at the bottom of Conflicts, stops counting as a warning, and stops putting a triangle on those addons.

![Kept both](https://raw.githubusercontent.com/majorhavoc257/zipcraft-hangar-releases/main/docs/images/conflicts-kept-both.png)

Changed your mind? Click **Flag it again** on the kept conflict. Keep both is available for "same files" and "same airport" conflicts. It's remembered per pair of addons, so if a third addon joins the clash you'll be asked again.

## Tips

- Turn off what you don't need with [profiles](Profiles-and-Fly). Most conflicts disappear when only one region's sceneries are on.
- When two sceneries cover one airport, keep the more detailed one, usually payware.
- After fixing, the conflict list refreshes by itself. Press **F5** to re-scan by hand.
