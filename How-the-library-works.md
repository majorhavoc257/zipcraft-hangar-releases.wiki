# The library and links

This page explains what Hangar actually does to your folders. You don't need to know it to use Hangar, but it helps if you ever look in Community and wonder what you're seeing.

## One copy, linked into each sim

MSFS loads whatever is in its Community folder when it starts. Hangar keeps each addon as a real folder in your **library**, and when you turn the addon on for a sim, Hangar puts a **directory junction** in that sim's Community folder pointing at the library copy.

```
D:\MSFS Addons\                       <- your library (real files)
  flytampa-ehaa-schiphol\
  chaseplane\

...\Microsoft Flight Simulator 2024\Packages\Community\
  flytampa-ehaa-schiphol   -> D:\MSFS Addons\flytampa-ehaa-schiphol   (junction)
  chaseplane               -> D:\MSFS Addons\chaseplane               (junction)
```

A junction looks like a normal folder to MSFS and to Explorer (with a small arrow on its icon). It takes no space.

- **Turning an addon on** for a sim makes the junction.
- **Turning it off** removes only the junction. The addon stays in the library, untouched.
- **One copy, both sims.** The same library folder can be linked into the 2020 and the 2024 Community folder, on or off for each sim separately.
- Junctions work across drives, so the library can be on a different drive from the sim.

## Installer-managed addons

Some developers ship their own installer or launcher that expects its files at a fixed path: PMDG Operations Center, the Fenix installer, Orbx Central, Contrail, the iniBuilds iniManager and the FSLTL injector. Moving those files would break their updates, so Hangar never moves, updates or deletes them.

To turn one of these off, Hangar renames its folder into **`Community (off)`**, a folder next to Community on the same drive. To turn it on, it renames it back. A rename on one drive is instant and the installer can still find its files once it's back.

Hangar recognises these addons by their folder name prefix (`pmdg-`, `fnx-`, `orbx-`, `contrail-`, `inibuilds-`, `fsltl-`) or by the creator in their `manifest.json`.

## Plain folders left in Community

Folders you chose not to move into the library stay as they are and show **In Community** in the list. Hangar reads them, checks them for conflicts and shows them, but can't switch them off without moving them (clicking their switch offers to move them into the library).

## Official and Marketplace packages

If **Settings > List Official and Marketplace packages** is on, Hangar lists what is in `Official` (and, for MSFS 2024, `Official2020` and `Official2024`) under **Official and Marketplace**. These are view only. They are there so Hangar can spot conflicts between your addons and Microsoft's packages.

MSFS 2024 also streams many packages instead of installing them. Hangar knows this and doesn't report a streamed package as a missing dependency.

## Where Hangar keeps its own data

`%APPDATA%\ZipCraft Hangar\settings.json` holds your settings, profiles, update sources, the undo list and any changes waiting for MSFS to close. Nothing is written into your addons.

## Safety

- Turning off only ever removes a junction or renames a folder. It never deletes addon files.
- **Delete** sends the library folder to the Recycle Bin, so you can get it back.
- Every on/off change, profile switch and conflict fix can be [undone](Turning-addons-on-and-off#undo).
- Hangar refuses a library inside a Community folder, because that would make MSFS load everything twice.
