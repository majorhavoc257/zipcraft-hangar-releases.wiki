# First-run setup

The first time Hangar starts it opens **Welcome to ZipCraft Hangar**.

![Welcome dialog](https://raw.githubusercontent.com/majorhavoc257/zipcraft-hangar-releases/main/docs/images/screenshot-dark-welcome.png)

## 1. Check the sims it found

Hangar finds MSFS 2020 and 2024 by reading each install's `UserCfg.opt` file, which says where the sim keeps its packages. It looks in all four places at once:

| Sim | Store | Where `UserCfg.opt` is |
| --- | --- | --- |
| MSFS 2020 | Steam | `%APPDATA%\Microsoft Flight Simulator\UserCfg.opt` |
| MSFS 2020 | Microsoft Store | `%LOCALAPPDATA%\Packages\Microsoft.FlightSimulator_8wekyb3d8bbwe\LocalCache\UserCfg.opt` |
| MSFS 2024 | Steam | `%APPDATA%\Microsoft Flight Simulator 2024\UserCfg.opt` |
| MSFS 2024 | Microsoft Store | `%LOCALAPPDATA%\Packages\Microsoft.Limitless_8wekyb3d8bbwe\LocalCache\UserCfg.opt` |

Every sim it finds is listed under **Sims found** with its Community folder. If a sim is missing, finish setup anyway and add its Community folder by hand in **Settings > Addons > Community folders** (see [Troubleshooting](Troubleshooting#hangar-doesnt-find-my-sim)).

## 2. Choose a library folder

The library is where your addons will really live. Hangar suggests `MSFS Addons` at the root of the drive your sim's packages are on, for example `D:\MSFS Addons`.

- Pick a drive with plenty of room. Addons can be many gigabytes.
- The library must **not** be inside a Community folder.
- It should be on an NTFS drive (any normal internal Windows drive).
- One library serves both sims. You don't need one per sim.

Click **Use this folder**. If you click **Later**, Hangar still lists what is in Community, but you can't install or switch addons until you choose a library (a banner reminds you, with a **Set up** button).

## 3. Move your existing addons in

Next, Hangar shows **Move addons into the library**: every plain folder that is already in each sim's Community folder, all ticked.

- Untick anything you'd rather leave where it is. Unticked folders stay in Community as before and show up as **In Community**.
- Addons installed by their maker's own installer (PMDG, Fenix, Orbx, Contrail, iniBuilds, FSLTL) are never offered here. They stay where their installer put them, and Hangar only switches them on and off. See [installer-managed addons](Turning-addons-on-and-off#installer-managed-addons).
- Moved addons stay turned on, so the sim sees no difference.

Click **Move**. Moving within one drive is instant; moving across drives copies the files first, which can take a while for big addons.

If you have both sims, this step runs once for each sim that has plain folders in Community.

## Running setup again

Setup only closes from its own buttons, so a stray click or Esc can't skip it. If you did skip it, or want to move more addons in later, open **Settings > Addons > Run setup again**.

![Run setup again](https://raw.githubusercontent.com/majorhavoc257/zipcraft-hangar-releases/main/docs/images/run-setup-again.png)

Once your library holds addons its folder is fixed, because moving it would break the links in Community. Setup then shows it read-only and goes straight to moving addons in.

You can also move a single Community addon into the library at any time: select it and click **Move into library** in the details pane, or use **Import** in the toolbar for the full list.
