# Addon updates

Hangar can tell you when your library addons have a new version. Tell it once where each addon comes from, in the details pane under **Where updates come from**:

| Source | What Hangar does |
| --- | --- |
| **Nowhere** (default) | Nothing |
| **GitHub** | Type `owner/repo` or paste the GitHub link. Hangar checks the repo's latest release automatically and can download and install it in one click. |
| **Web page** | Paste the addon's page on flightsim.to, a store, Discord or anywhere else. Hangar can't read those sites, so it keeps the link and lists the addon under **Check these yourself**, with a button to open the page. |

Click **Save** after typing the source.

## Checking

Click **Updates** in the toolbar. Hangar checks every GitHub source and then shows:

- **updates available**, with your version and the new one, an **Install** button and a **Release** button for the release notes;
- **Check these yourself**: addons with a web page source, with the version you have and a button to open the page;
- any GitHub repos it couldn't check, and why (for example GitHub's rate limit, which is 60 checks an hour without signing in).

Addons with an update get a download arrow in the list and show under **Updates** in the sidebar. The details pane says **Version x is out (you have y)** or **Up to date as of** the last check.

## Installing an update

**Install** in the Updates dialog, or **Download and install** in the details pane, downloads the release's zip, 7z or rar (preferring a file with "msfs" or the sim's year in its name) and opens the normal [install](Installing-addons) dialog with **Update existing** already chosen. The old copy goes to the Recycle Bin and the links in Community keep working, because they point at the library folder by name.

For web page sources, download the file yourself and drop it on Hangar. It recognises the addon and offers **Update existing**.

## Installer-managed addons

PMDG, Fenix, Orbx and the other [installer-managed addons](Turning-addons-on-and-off#installer-managed-addons) don't get update sources. Update them with their own installer, with the addon turned on.

## Backing up sources

Update sources are part of the [backup file](Settings-and-backup#backup), so you only enter them once.
