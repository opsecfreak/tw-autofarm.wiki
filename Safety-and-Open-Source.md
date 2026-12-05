# Safety and open source

A userscript runs inside your game page, so you should know exactly what it does. This page lists what TW AutoFarm
can and can't touch, and shows how to check every point yourself, in a few minutes, without trusting anyone.

## Two kinds of "safe"

| Kind | What you can rely on |
|---|---|
| **Your computer and your data** | Covered on this page. The code is public and readable, talks only to the game server you're logged in to, and doesn't read your password or cookies. You can check all of this yourself. |
| **Your game account** | Not something any script can promise. The West's rules may not allow automation, and InnoGames decides what happens to accounts. You use it at your own risk. |

## What the script is

- **Open source:** released under the [MIT License](https://github.com/opsecfreak/tw-autofarm/blob/main/LICENSE).
  Anyone may read, change and share it.
- **One readable file:** [`tw-autofarm.user.js`](https://github.com/opsecfreak/tw-autofarm/blob/main/tw-autofarm.user.js),
  plain JavaScript with comments. Nothing is minified, packed or downloaded later.
- **Public history:** every version is a public [commit](https://github.com/opsecfreak/tw-autofarm/commits/main), so
  you can see exactly what changed in each update.
- **Tests in the open:** [`test/harness.test.js`](https://github.com/opsecfreak/tw-autofarm/blob/main/test/harness.test.js)
  runs the bot against a fake copy of the game (Node 18+, nothing to install).

## What it can and can't do

| Question | Answer | Where to check |
|---|---|---|
| Which pages does it run on? | Only The West game pages (`*.the-west.*/game.php`). It does nothing on any other site. | The `@include` / `@match` lines at the top of the file |
| Which Tampermonkey permissions? | None: `@grant none`. No cross-site requests, no access to other tabs, no downloads. | The `@grant` line |
| Who does it talk to? | Only the game server you're already logged in to, through the game's own `Ajax` request function, the same one the game's buttons use. | `function ajax` in the file |
| Any outside servers, trackers or analytics? | No. There is no `fetch`, `XMLHttpRequest`, `WebSocket` or `sendBeacon` in the file. | Search the file (see below) |
| Does it read my password or cookies? | No. Neither `password` nor `document.cookie` appears in the file. | Search the file |
| Where are my settings kept? | In your own browser's local storage for the game site (`localStorage`), per character and world. Nothing leaves your computer. | `function save` / `function load` |
| Does it use my clipboard? | Only when you press a **Copy** button (report, log, diagnostics). | `navigator.clipboard` |
| Where do updates come from? | Only the `main` branch of this public repository (`@updateURL`). You can switch updates off in Tampermonkey. | The `@updateURL` / `@downloadURL` lines |
| Does it load code from elsewhere? | No. It adds its own code to the game page once, so it can use the game's objects, and loads nothing else. | The first 15 lines after the header |

The only `eval` in the file is in **Copy diagnostics**. It checks whether a fixed list of game objects (`Character`,
`TaskQueue`, `Bag`…) exists, and runs nothing from outside.

## Check it yourself in 2 minutes

**In the browser:** open the [raw file](https://raw.githubusercontent.com/opsecfreak/tw-autofarm/main/tw-autofarm.user.js),
press Ctrl+F and search for each of these. Every search should find nothing:

```
fetch(
XMLHttpRequest
WebSocket
sendBeacon
document.cookie
password
```

Then search for `http`. The only addresses are this repository's own links (homepage and updates) and one
`classic.the-west.net` line that keeps the script *off* the classic game.

**With git**, if you prefer a terminal:

```
git clone https://github.com/opsecfreak/tw-autofarm.git
cd tw-autofarm
grep -nE "fetch\(|XMLHttpRequest|WebSocket|sendBeacon|document\.cookie|password" tw-autofarm.user.js
grep -noE "https?://[^'\" )]+" tw-autofarm.user.js | sort -u
node test/harness.test.js
```

**What Tampermonkey shows you:** on the install page, and in the Dashboard under the script's **Settings** tab, you
see the pages it runs on and its permissions (none).

## Updates: the one thing you trust

Automatic updates are convenient, but they mean a future version runs without you reading it first. That is true of
every userscript and browser extension. Here's how to stay in control:

- **Every update is public before it reaches you.** Tampermonkey only installs what is on the `main` branch of this
  repository, and every change there is a [commit](https://github.com/opsecfreak/tw-autofarm/commits/main) anyone
  can read.
- **Get told about changes:** press **Watch** on the [repository](https://github.com/opsecfreak/tw-autofarm) (top
  right) to get a GitHub notification for each new version.
- **Re-run the 2-minute check** above on any new version.

### Staying on a version and reviewing updates

1. Tampermonkey Dashboard → **TW AutoFarm** → **Settings** tab.
2. Untick **Check for updates**. Your installed version now stays as it is.
3. When you want a newer one: read its commits on GitHub, run the check above, then reinstall from the
   [install link](https://raw.githubusercontent.com/opsecfreak/tw-autofarm/main/tw-autofarm.user.js). Your settings
   are kept.

To pin an exact older version, open it from the commit history (**Browse files** on a commit → `tw-autofarm.user.js`
→ **Raw**) and install that file, with updates switched off.

## Why it runs inside the game page

Tampermonkey normally keeps userscripts in a separate space from the page. TW AutoFarm instead adds its code to the
game page once, at load (the first lines of the file). It does this so it can use the game's own objects
(`Character`, `TaskQueue`, `Ajax`…) exactly the way the game's buttons do. Many well-known The West userscripts work
the same way.

What this means for you:
- It has the same reach as the game page itself: the game's data and requests, on the game site only.
- It has **no** Tampermonkey extras (`@grant none`): no requests to other sites, no access to other tabs, no
  downloads, no clipboard reading.

## What it never does in the game

- **Your own tasks:** while you have tasks of your own in the queue, it adds nothing to the queue and cancels
  nothing until they're done.
- **Only one tab:** a second game tab waits instead of running a second copy.
- **Tested:** every release runs the full test suite against a fake copy of the game before it's published.
- **Stop:** pressing Stop never cancels anything already queued.
- **Paid items:** it never uses or spends nuggets, bonds, premium/VIP items, automation bonuses, tickets, reset
  items or character bonuses.
- **Spending:** shop and market purchases stay within the daily limits you set (Settings → Money).
- **Your own people:** it never duels your own town or alliance.
- **Your own sleep:** a sleep you queued yourself is only ended at the wake levels you set, and you can turn that off.

## More

- [[Privacy and Your Data]]: what's stored, where, and how to delete it.
- [[How It Works]]: what happens on every check, and the rules it never breaks.
- [[Contributing]]: the rules every code change must keep.

## Reporting a problem or a security concern

Open an [issue](https://github.com/opsecfreak/tw-autofarm/issues) on GitHub. For bugs, attach **Copy log** and **Copy
diagnostics** (Log tab). Diagnostics contain your game world, town, map position, settings, queue and quest
list. They never contain your password. Read them before you post, and remove anything you'd rather not share.
