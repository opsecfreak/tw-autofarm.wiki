# Installation

This takes about 2 minutes. You need a desktop browser (Chrome, Edge, Brave, Opera, Firefox or Safari) and a The
West account.

## Step 1: install Tampermonkey

Tampermonkey is a free browser extension that runs userscripts. Install it from your browser's own store:

| Browser | Where |
|---|---|
| Chrome / Brave / Opera | [Chrome Web Store: Tampermonkey](https://chromewebstore.google.com/detail/tampermonkey/dhdgffkkebhmkfjojejmpbldmpobfkfo) |
| Firefox | [Firefox Add-ons: Tampermonkey](https://addons.mozilla.org/firefox/addon/tampermonkey/) |
| Microsoft Edge | [Edge Add-ons: Tampermonkey](https://microsoftedge.microsoft.com/addons/detail/tampermonkey/iikmkjmpaadaobahmlepeloendndfphd) |
| Safari | [Tampermonkey for Safari](https://www.tampermonkey.net/?browser=safari) |

### Chrome, Edge and Brave: allow user scripts

Newer versions of these browsers block userscripts until you allow them. Without this step, the script installs but
never runs.

1. Right-click the Tampermonkey icon and pick **Manage extension**, or open `chrome://extensions`.
2. Switch on **Allow User Scripts**.

   On older versions the switch is **Developer mode**, at the top right of the extensions page.

## Step 2: install the script

### One click (easiest)

1. Open **[Install TW AutoFarm](https://raw.githubusercontent.com/opsecfreak/tw-autofarm/main/tw-autofarm.user.js)**.
2. Tampermonkey opens an install page. It shows the script's name, version and where it runs
   (`*.the-west.*/game.php`). Press **Install**.

### By hand (if the link only shows text)

1. Open [`tw-autofarm.user.js`](https://github.com/opsecfreak/tw-autofarm/blob/main/tw-autofarm.user.js), press
   **Raw**, then select all (Ctrl+A) and copy (Ctrl+C).
2. Click the Tampermonkey icon and pick **Create a new script…**.
3. Delete everything in the editor, paste (Ctrl+V) and save (Ctrl+S).

> **Tip:** before you press Install, you can read the code on the install page, or on GitHub. See
> [[Safety and Open Source]] for what to look for.

## Step 3: check it's on

1. Log in to The West and enter your world.
2. Click the Tampermonkey icon. **TW AutoFarm** should be listed with its switch on.
3. A small brown **AutoFarm** button appears near the top left of the game. Click it to open the panel.

Next: **[[Getting Started]]**.

## Updates

Tampermonkey checks this repository for a new version about once a day and installs it. Your settings, log and
report are kept.

| To | Do |
|---|---|
| Check for an update now | Tampermonkey icon → **Check for userscript updates** |
| See what changed | The [commit history](https://github.com/opsecfreak/tw-autofarm/commits/main) on GitHub |
| Stay on your current version | Tampermonkey Dashboard → TW AutoFarm → **Settings** tab → untick **Check for updates** |

Updates come from one place only: the `main` branch of this public repository. Every update is a public commit you
can read before or after it reaches you.

## Uninstall

Tampermonkey Dashboard → TW AutoFarm → the trash-can icon. Reload the game page and the panel is gone.

Your settings stay in the browser's storage for the game site. To remove them too, clear that site's data in your
browser (Settings → Privacy → Site data, for `the-west.net`). Doing this also clears the game's own saved
preferences.
