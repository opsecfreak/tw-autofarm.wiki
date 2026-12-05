# Contributing

Bug reports, ideas, wiki fixes and code are all welcome. This page shows how to add to TW AutoFarm without needing
the game for most of the work.

## Report a bug

Open an [issue](https://github.com/opsecfreak/tw-autofarm/issues/new) with:

1. **What you expected and what happened**, in a sentence or two.
2. **Copy log** (Log tab): the lines around when it happened.
3. **Diagnostics:** press **Diagnostics** on the Status tab, then **Copy diagnostics**. It holds your settings, queue and what the script could read from the game. Read it before
   posting and remove anything you'd rather keep private ([[Privacy and Your Data]]).
4. **The version** (top of the panel, e.g. `TW AutoFarm 1.9.6`) and your browser.

## Suggest a feature

Open an issue that starts with **Idea:** and say what you'd like it to do and why. Real examples from your game
(a quest step it gets stuck on, a log line that confused you) help most.

## Improve the wiki

The wiki is a git repository too:

```
git clone https://github.com/opsecfreak/tw-autofarm.wiki.git
```

Edit the Markdown files and send the change in an issue, or ask for wiki access. Keep it plain and short, and check
every claim against the code.

## Change the code

### What you need

- [Node.js](https://nodejs.org/) 18 or newer. There are no packages to install.
- Any editor.
- For the panel preview: any local web server, for example `python -m http.server`.

### Get it running

```
git clone https://github.com/opsecfreak/tw-autofarm.git
cd tw-autofarm
node test/harness.test.js
```

Every test prints `ok` or `FAIL`, and the last line says how many passed.

### Where things are

Everything is in **`tw-autofarm.user.js`**, split into sections marked with `// ------` comment lines:

| Section | What's there |
|---|---|
| constants & defaults | `DEFAULT_SETTINGS` (every setting, with a comment), item and job tables |
| game access | `G`: the only place that reads the game's objects (`Character`, `TaskQueue`, `Bag`…) |
| persistent state | `load` / `save`, and the one-time setting upgrades between versions |
| caches loaded from the game | jobs, the map, quests, recipes |
| planning helpers | which job drops what, the walk, value per energy point |
| actions | queueing jobs, walks and sleeps, banking, crafting, selling |
| clothes for the job | the item calculator, sets, auto-equip |
| extras | skills, market, items, duels, town, away mode, trips |
| advisor / report | the Advisor and Report tabs |
| main loop | `stepInner`: what happens on every check, in order ([[How It Works]]) |
| UI | the panel and its tabs |

The test file, **`test/harness.test.js`**, builds a fake copy of the game (jobs, map, bag, queue, quests and the
game's requests) and runs the real script against it. Look at an existing test close to what you're changing and copy
its shape.

### Preview the panel without the game

```
python -m http.server
```

Then open `http://localhost:8000/test/ui-preview.html?open=1&tab=status`. Nothing is sent to The West.

| Add to the URL | Does |
|---|---|
| `?open=1` | opens the panel |
| `&start=1` | presses Start |
| `&tab=duels` | shows a tab |
| `&sec=money` | opens a Settings section |

### Try it in the game

1. Install your copy in Tampermonkey (Dashboard → **+** → paste → save), and switch the published one off.
2. Switch on **Dry run** (Settings → Long runs and safety) first. It plans and logs, and queues nothing.
3. Watch the Log. When it looks right, switch Dry run off.

### Rules every change must keep

These are what make the script safe to leave running. A pull request that breaks one won't be merged.

- **Never touch the player's own tasks.** Only add to the end of the queue; never cancel or move what the player
  queued. **Stop** cancels nothing.
- **Never spend premium currency** (nuggets, bonds) or use premium, automation, ticket, reset or character-bonus
  items.
- **No outside network calls.** Talk to the game only through `G` and the `ajax` helper (the game's own `Ajax`). No
  `fetch`, `XMLHttpRequest`, `WebSocket`, trackers or analytics, and no `@grant` permissions.
- **No hidden code.** Plain, readable JavaScript; nothing minified, encoded or downloaded at run time.
- **Respect the limits** the player set (spending, walks, duels a day, HP and cash safety).
- **Say what it does.** Every action writes a plain-language log line, and every "won't do it" says why.
- **A setting for anything new,** with a sensible default and a comment in `DEFAULT_SETTINGS`.
- **A test for the change** in `test/harness.test.js`, and all tests passing.

### Send it

1. Fork the repository and make a branch.
2. Make the change, add or update a test, run `node test/harness.test.js`.
3. Raise the `@version` line and `VERSION` (for example 1.9.6 → 1.9.7).
4. Open a pull request saying what changed, why, and how you tested it (tests, preview, Dry run, live).

## License

TW AutoFarm is released under the [MIT License](https://github.com/opsecfreak/tw-autofarm/blob/main/LICENSE). You may
use, change and share it, including in your own projects, as long as you keep the copyright and license notice. Code
you contribute is released under the same license.
