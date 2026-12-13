# Installation

Four steps, about two minutes. You need a desktop browser and a The West account.

> **One character?** This page installs the normal edition, which is all you need. Playing a main character with
> helpers? See [[Which Script Do I Need]] first: the helper and telegram editions have their own install links.

| Step | What you do |
|---|---|
| **1** | Add **Tampermonkey** to your browser |
| **2** | Chrome, Edge, Brave only: switch on **Allow User Scripts** |
| **3** | Open the install link and press **Install** |
| **4** | Open the game, click **AutoFarm**, press **Start** |

## Step 1: add Tampermonkey

| Browser | Get it from |
|---|---|
| Chrome / Brave / Opera | [Chrome Web Store](https://chromewebstore.google.com/detail/tampermonkey/dhdgffkkebhmkfjojejmpbldmpobfkfo) |
| Firefox | [Firefox Add-ons](https://addons.mozilla.org/firefox/addon/tampermonkey/) |
| Microsoft Edge | [Edge Add-ons](https://microsoftedge.microsoft.com/addons/detail/tampermonkey/iikmkjmpaadaobahmlepeloendndfphd) |
| Safari | [tampermonkey.net](https://www.tampermonkey.net/?browser=safari) |

![Step 1: press Add on Tampermonkey's store page](https://raw.githubusercontent.com/opsecfreak/tw-autofarm/main/docs/img/install-1-tampermonkey.png)

## Step 2: allow user scripts (Chrome, Edge, Brave)

Right-click the Tampermonkey icon → **Manage extension** → switch on **Allow User Scripts**. Without it the script
installs but never runs. On older browsers it's **Developer mode**, at the top right of `chrome://extensions`.

Tampermonkey's own FAQ shows this with real screenshots:
[Q209: Permission to execute userscripts](https://www.tampermonkey.net/faq.php?q=Q209#Q209).

Firefox and Safari skip this step.

![Step 2: right-click the Tampermonkey icon, Manage extension, switch on Allow User Scripts](https://raw.githubusercontent.com/opsecfreak/tw-autofarm/main/docs/img/install-2-allow.png)

## Step 3: install the script

**[➜ Install TW AutoFarm](https://raw.githubusercontent.com/opsecfreak/tw-autofarm/main/tw-autofarm.user.js)**

Tampermonkey shows an install page with the name, the version and where it runs (`*.the-west.*/game.php`). Press
**Install**.

![Step 3: press Install on Tampermonkey's install page](https://raw.githubusercontent.com/opsecfreak/tw-autofarm/main/docs/img/install-3-install.png)

<details><summary>The link still only shows text?</summary>

1. Select all (Ctrl+A) and copy (Ctrl+C) on that page.
2. Tampermonkey icon → **Create a new script…** → delete everything → paste (Ctrl+V) → save (Ctrl+S).

</details>

## Step 4: start it

1. Open The West and enter your world, in **one tab only** (two tabs would fight over your task queue).
2. Click the brown **AutoFarm** button at the top left of the game.
3. Press **Start**. The button turns green with a dot: `AutoFarm ●`.

![Step 4: click the AutoFarm button, then press Start](https://raw.githubusercontent.com/opsecfreak/tw-autofarm/main/docs/img/start.png)

That's it. On first start it picks a **profile** by your level: *under level 40* (levels first, NPC duels only) or
*level 40 and up* (crafting when quests wait, player duels at *balanced*). On *auto* it moves to the 40+ profile once
you reach level 40. Change it any time in **Settings → Profile**.

![Settings → Profile](https://raw.githubusercontent.com/opsecfreak/tw-autofarm/main/docs/img/profile.png)

It works from your home town: it banks, sleeps and shops there. See **[[Using It in Your Town]]**.

## Didn't work?

| What you see | Fix |
|---|---|
| The install link only shows text | Tampermonkey isn't on yet: do step 1 (and step 2 on Chrome, Edge, Brave), then open the link again. |
| No **AutoFarm** button in the game | Step 2 is missing, or the game was open during the install: reload the game page. Tampermonkey icon: is **TW AutoFarm** listed and switched on? |
| "Another game tab is running AutoFarm: this tab waits" | Close the other game tab. This one takes over within a minute. |
| The panel is off the screen | Zoom the browser out (Ctrl and −), drag the panel's title bar back, zoom in again (Ctrl and 0). |

More in **[[Troubleshooting and FAQ]]**.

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

## Download a release

Each version of the normal edition (one character) is also a
[release](https://github.com/opsecfreak/tw-autofarm/releases/latest). It has two files:
- `tw-autofarm.user.js`: the script.
- `command-card.html`: every command on one page, with copy buttons.

The install link above is still the easier way: it keeps the script updated.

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
