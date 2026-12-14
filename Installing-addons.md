# Installing addons

Hangar installs addons straight from their download: **zip, 7z or rar** archives. It finds the MSFS package inside (any folder with a `manifest.json`), copies it into your library and turns it on for the sims you choose.

## Three ways to start

- **Drag and drop** one or more archives onto the Hangar window.
- **Install** in the toolbar, or **Ctrl+O**, and pick the archives.
- **Right-click** an archive in Explorer and choose **Install to MSFS with ZipCraft Hangar**. On Windows 11 it's right on the first menu; it's also under **Show more options**. Hangar opens (or comes to the front) with the install dialog ready.

You can select several archives at once in any of these. Each one gets its own install dialog, one after the other.

If you haven't chosen a library folder yet, Hangar asks for one first.

## The install dialog

Hangar unpacks the archive (with a bundled copy of 7-Zip) and lists every package it found. It doesn't matter how the archive is laid out:

- a package at the top level, or nested inside one or more extra folders;
- several packages in one archive (an aircraft plus its liveries, a scenery plus its library, and so on).

For each package you get a choice:

| Package is... | Choices |
| --- | --- |
| New | **Install** or **Skip** |
| Already in your library | **Update existing** (replaces it; the old copy goes to the Recycle Bin), **Keep both** (installs this one next to it under a new folder name), or **Skip** |

Under **Turn on for**, tick the sims it should be turned on in. The sim you're looking at is ticked already. With both sims ticked, the one library copy is linked into both.

Click **Install**. When it's done, a message lists what was installed and, for updates, which version it replaced.

### Addons normally installed by their maker's installer

If a package looks like PMDG, Fenix, Orbx, Contrail, iniBuilds or FSLTL, the dialog says **normally installed by** that installer. You can still install it, but usually you should use the developer's own installer instead, so its updater keeps working. See [installer-managed addons](Turning-addons-on-and-off#installer-managed-addons).

### When MSFS is running

The addon is copied into the library right away, and turned on as soon as MSFS closes. MSFS only reads Community when it starts, so nothing is lost by waiting.

### When the archive has no addon in it

If Hangar finds no `manifest.json` anywhere in the archive, it says so and installs nothing. Some downloads (installers, `.exe` files, ReadMe-only zips, or archives inside archives) need to be opened first; extract them and drop the inner archive or folder instead.

## Adding the right-click entry

The installer adds **Install to MSFS with ZipCraft Hangar** for you. If it's missing, or you removed it, use **Settings > Windows > Add "Install to MSFS" to the right-click menu**. On Windows 11 the first-menu entry can take a few seconds to appear after adding it. **Remove it** takes it away again.
