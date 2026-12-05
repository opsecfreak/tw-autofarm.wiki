# Privacy and your data

Short version: **everything stays in your own browser.** The script has no server, no account, no analytics and no
tracking.

## What it stores

| What | Where | Why |
|---|---|---|
| Your settings | Your browser's local storage for the game site | So they survive reloads and updates. |
| The log (last 400 lines) | Same | So you can read what it did while you were away. |
| The report | Same | The summary since you left. |
| What it learned (places, quest locations, duel results, prices) | Same | So it doesn't have to ask the game again. |
| A "this tab is running" marker | Same | So only one game tab runs it at a time. |

It's saved under a key made of the game world and your player id, so each character on each world has its own
settings. Nothing is saved anywhere else.

## What it sends, and to whom

- **To the game server you're logged in to:** the same requests the game's own buttons send (queue a job, turn in a
  quest, deposit, buy, sell…), through the game's own request function.
- **To anyone else:** nothing. The script contains no `fetch`, `XMLHttpRequest`, `WebSocket` or `sendBeacon`, and no
  outside addresses besides this repository's update link. Check it yourself: [[Safety and Open Source]].

Tampermonkey itself checks this repository for updates (about once a day). That's a plain download of the script
file from GitHub, which sends nothing of yours.

## What it never reads

- your password or login details;
- your cookies;
- other browser tabs or other websites (it runs only on The West's game pages).

## Copy buttons

**Copy log**, **Copy report** and **Copy diagnostics** put text on your clipboard only when you press them. Nothing is
sent: you decide where to paste it.

Diagnostics contain your game world, town, map position, settings, queue and quest list, which is what's needed to fix
a bug. They never contain your password. Read them before posting, and remove anything you'd rather keep private.

## Deleting your data

| To remove | Do |
|---|---|
| The log | Log tab → **Clear**. |
| The report | Report tab → **Start a new report**. |
| Your settings | Settings tab → **Reset settings**. |
| Everything | Uninstall the script, then clear the site data for `the-west.net` in your browser's privacy settings. This also clears the game's own saved preferences. |
