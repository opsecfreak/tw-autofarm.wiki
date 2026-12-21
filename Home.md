# TW AutoFarm wiki

**TW AutoFarm** is a free, open-source [Tampermonkey](https://www.tampermonkey.net/) userscript for the browser game
[The West](https://www.the-west.net/). It adds an **AutoFarm** panel to your game page and plays your character
while you're away: quests, levelling, money, banking, sleep, clothes and duels.

![The AutoFarm button and panel in the game page](https://raw.githubusercontent.com/opsecfreak/tw-autofarm/main/docs/img/overview.png)

## Start here

| Page | What's in it |
|---|---|
| **[[Which Script Do I Need]]** | The three AutoFarm editions (normal, helper, telegram) and the add-on scripts: which to install, how to switch |
| **[[Installation]]** | Four steps with pictures: Tampermonkey, allow user scripts, the script, Start |
| **[[Command Card]]** | Every command for the command box, the `set` names and good combinations (also as a page with copy buttons) |
| **[[Getting Started]]** | Open the panel, press Start, and pick what you want: quests, XP, money or duels |
| **[[Using It in Your Town]]** | What your town needs, what the bot does for it, and a message to share with your town |
| **[[Main and Helper Characters]]** | The helper edition (a branch) for a main plus a helper character, and the game's one-account rule |
| **[[Add-on Scripts]]** | Separate scripts next to AutoFarm: the Market Helper and the Item Manager, and which to use |
| **[[Market Helper]]** | Add-on: sell what you don't need in one go (filters, prices, market or shop), last-second auction bids up to your cap, buy-now, prices |
| **[[Item Manager]]** | Add-on: spare items to your town's market, best gear on. Runs next to any AutoFarm edition |
| **[[Telegram Commands]]** | The telegram edition (a branch): commands and reports between your characters by in-game telegram |
| **[[Features]]** | Everything it does, tab by tab, with screenshots |
| **[[Getting the Most Out of It]]** | Tips for faster levels, more money, finished quests and long unattended runs |
| **[[Best Settings]]** | Ready-made setups: overnight, fastest levelling, money, quests, duels, crafting |
| **[[Tweaking Settings]]** | "It does X, I want Y": which setting to change, and how to check it helped |
| **[[Settings Reference]]** | Every setting, its default and what it does |
| **[[Using the Log and Report]]** | Read the log, understand common lines, and use the report to measure progress |
| **[[HTML Reports]]** | Turn a copied report or log into a page with charts, and save it as HTML |
| **[[How It Works]]** | What happens on every check, how it picks jobs, and the rules it never breaks |
| **[[Safety and Open Source]]** | What the code does and never does, how to check it yourself, and how to control updates |
| **[[Privacy and Your Data]]** | What's stored (only in your browser), what's sent (only to the game), how to delete it |
| **[[Troubleshooting and FAQ]]** | No button, not banking, two tabs, and other questions |
| **[[Contributing]]** | Report bugs, suggest features, improve the wiki or the code |
| **[[Version History]]** | What changed in each version, and how updates reach you |

## Highlights

- **Does your quests.** It reads your quest log, farms the items each quest needs at the best job, buys the ones no
  job gives, turns quests in and accepts the follow-ups.
- **Levels you up.** When no quest needs anything, it grinds the jobs with the most XP per energy point.
- **Looks after itself.** It sleeps in your town's best hotel room when energy or HP runs out, wakes when rested,
  uses energy and health items, and reloads the page if the game hangs.
- **Protects your cash.** It banks in your home town before carrying much around, so a lost duel costs little.
- **Wears the right clothes.** It puts on the best set for each job, the duel set for duels and the fastest horse
  for walks, using the game's own item calculator.
- **Duels when the odds are good.** You pick the risk level; it learns the real win chance from your own results.
- **Shows its work.** It writes a log line for everything it does, keeps a report since you left (levels, XP, money,
  quests, items) and has an Advisor tab that says what your energy is best spent on.
- **Fits your level.** Under level 40 it puts levels first; from 40 on it also crafts when quests wait and duels
  players at *balanced*. It picks the profile by itself, and you can change it in Settings.
- **Knows which quests can be finished.** Quests stuck on an item nobody sells, a fort battle or an unknown place
  wait, and the energy goes to quests that can be finished.
- **Never touches your own tasks.** Anything you queued yourself is left alone, and **Stop** never cancels anything.

## Free, open, readable

- **Open source under the [MIT License](https://github.com/opsecfreak/tw-autofarm/blob/main/LICENSE):** use it,
  change it and share it.
- The whole script is one readable JavaScript file:
  [`tw-autofarm.user.js`](https://github.com/opsecfreak/tw-autofarm/blob/main/tw-autofarm.user.js). There's no
  minified or hidden code.
- It contacts only the game server you're already logged in to, through the game's own request function. There are
  no trackers, no analytics and no outside servers.
- It needs no special Tampermonkey permissions (`@grant none`).
- Every change is in the public [commit history](https://github.com/opsecfreak/tw-autofarm/commits/main).

See **[[Safety and Open Source]]** for the details and how to check them yourself in a few minutes.

> **Your account, your call.** The West's rules may not allow automation. "Safe" on this wiki means the code is open
> and does nothing behind your back. It doesn't mean the game allows it. You use it at your own risk.
