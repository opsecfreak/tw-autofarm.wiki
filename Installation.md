# Installation

Three steps, about two minutes. You need a desktop browser and a The West account.

## Userscripts in The West

Players have extended The West with **userscripts** for years. These are small scripts that a browser extension runs
inside the game page. The community group [The-West-Scripts](https://github.com/The-West-Scripts) ("The West
UserScript Developers Community") hosts well-known ones:

| Script | What it does |
|---|---|
| [TW-Calc](https://github.com/The-West-Scripts/TW-Calc-Script) | Calculators, best-clothes finder, crafting and more ([tw-calc.net](https://tw-calc.net/about-script)) |
| [The West Essentials](https://github.com/The-West-Scripts/The-West-Essentials) | A large bundle of interface, market, quest and battle tweaks |
| [Magic Bundle](https://github.com/The-West-Scripts/Magic-Bundle) | Notifications, an XP bar, job-window and market helpers |
| [Equipment Manager](https://github.com/The-West-Scripts/Equipment-Manager), [The West Sweets](https://github.com/The-West-Scripts/The-West-Sweets) and more | See [all their scripts](https://github.com/orgs/The-West-Scripts/repositories) |

TW AutoFarm installs **the same way** (Tampermonkey and one `.user.js` file) and runs next to them in the same game
tab. It has been used alongside The West Essentials, The West Sweets, Magic Bundle and Equipment Manager.

> **One difference to know about.** Those scripts help you play. AutoFarm plays for you. The West's rules may not
> allow automation, and AutoFarm is not approved by InnoGames. You use it at your own risk. See
> [[Safety and Open Source]].

## Step 1: install Tampermonkey

| Browser | Get it from |
|---|---|
| Chrome / Brave / Opera | [Chrome Web Store](https://chromewebstore.google.com/detail/tampermonkey/dhdgffkkebhmkfjojejmpbldmpobfkfo) |
| Firefox | [Firefox Add-ons](https://addons.mozilla.org/firefox/addon/tampermonkey/) |
| Microsoft Edge | [Edge Add-ons](https://microsoftedge.microsoft.com/addons/detail/tampermonkey/iikmkjmpaadaobahmlepeloendndfphd) |
| Safari | [tampermonkey.net](https://www.tampermonkey.net/?browser=safari) |

**Chrome, Edge and Brave only:** right-click the Tampermonkey icon → **Manage extension** → switch on **Allow User
Scripts**. On older versions it's **Developer mode**, at the top right of `chrome://extensions`. Without this the
script installs but never runs.

## Step 2: install the script

**[➜ Install TW AutoFarm](https://raw.githubusercontent.com/opsecfreak/tw-autofarm/main/tw-autofarm.user.js)**

Tampermonkey shows an install page with the name, the version and where it runs (`*.the-west.*/game.php`). Press
**Install**.

<details><summary>The link only shows text?</summary>

1. Select all (Ctrl+A) and copy (Ctrl+C) on that page.
2. Tampermonkey icon → **Create a new script…** → delete everything → paste (Ctrl+V) → save (Ctrl+S).

</details>

## Step 3: start it

1. Open The West and enter your world, in **one tab only** (two tabs would fight over your task queue).
2. Click the brown **AutoFarm** button at the top left of the game, then press **Start**.

That's it. On first start it picks a **profile** by your level: *under level 40* (levels first, NPC duels only) or
*level 40 and up* (crafting when quests wait, player duels at *balanced*). On *auto* it moves to the 40+ profile
once you reach level 40. Change it any time in **Settings → Profile**.

Next: **[[Getting Started]]**.

## Updates

Tampermonkey checks this repository about once a day and installs a new version by itself. Your settings, log and
report are kept.

| To | Do |
|---|---|
| Update now | Tampermonkey icon → **Check for userscript updates** |
| See what changed | [[Version History]], or the [commit history](https://github.com/opsecfreak/tw-autofarm/commits/main) |
| Stay on your version | Tampermonkey Dashboard → TW AutoFarm → **Settings** → untick **Check for updates** |

Updates come only from the `main` branch of this public repository. Each one is a public commit you can read.

## Uninstall

Tampermonkey Dashboard → TW AutoFarm → trash-can icon, then reload the game. Your settings stay in the browser's
storage for the game site. To remove them as well, clear that site's data (browser settings → Privacy → Site data,
`the-west.net`). This also clears the game's own saved preferences.
