# HTML reports

The **report viewer** turns the text you get from **Copy report** or **Copy log** into a readable page: headline
numbers, charts of your jobs and items, quest tables and a searchable log. You can save the result as an HTML file to
keep, compare or share.

![The report viewer showing a report](https://raw.githubusercontent.com/opsecfreak/tw-autofarm/main/docs/img/report-viewer.png)

It's one file, [`docs/report.html`](https://github.com/opsecfreak/tw-autofarm/blob/main/docs/report.html), in this
repository. It runs entirely in your browser: **it works offline and sends nothing anywhere** (see
[Is it safe?](#is-it-safe)).

## Get the viewer

1. Open [`docs/report.html`](https://github.com/opsecfreak/tw-autofarm/blob/main/docs/report.html) on GitHub.
2. Press the **Download raw file** button (the arrow pointing down, top right of the file).
3. Open the downloaded `report.html` in your browser (double-click it). Keep it anywhere you like; it never needs
   updating to work.

## Make a report page

1. In the game: AutoFarm panel → **Report** tab → **Copy report**.
2. In the viewer: paste into the box (Ctrl+V) and press **Show**.

You get:

| Part | Shows |
|---|---|
| Headline tiles | Levels gained, XP gained and **XP per hour running**, money earned and **per hour**, banked (fees, town share), quests turned in, job runs and energy, profession skill |
| Needs you | Steps only you can do, highlighted |
| Jobs done | A bar chart of runs per job (top 15); **Show as a table** lists them all |
| Items found | A bar chart of what came in (top 15), with the full table |
| Quests | Quests turned in and new quests, with times |
| Everything else | Crafted, sold, duels, construction, sleep, skill points, market: as the bot wrote them |

Hover over a bar to see its exact share of the total.

No game handy? Press **Try an example** to see a made-up report.

## Save it as HTML

Press **Save as HTML**. You get a file like `tw-autofarm-report-2026-12-05.html`:

- a plain page with the same layout, charts and tables, and **no script at all**;
- it opens in any browser, on any device, without the viewer;
- send it to a friend or your town, or keep one per day as a history.

**Print or save as PDF** prints the page (choose "Save as PDF" in the print dialog for a PDF).

## Read a log

1. In the game: AutoFarm panel → **Log** tab → **Copy log**.
2. In the viewer: press **Log**, paste, press **Show**. (It also notices a pasted log by itself.)

![The report viewer showing a log](https://raw.githubusercontent.com/opsecfreak/tw-autofarm/main/docs/img/log-viewer.png)

| Part | Does |
|---|---|
| Tiles | How many lines, from when to when, and how many of each kind |
| Search box | Shows only the lines with your word (a quest name, "deposit", "duel"…) |
| Filters | **Problems** (errors, refusals, "do this one yourself", skips), **Quests**, **Jobs**, **Money**, **Duels**, **Sleep**, **Clothes**, **Page** |
| Problem lines | Highlighted, so they stand out while scrolling |
| Lines per hour | How busy each hour was: a quiet hour is usually sleep or a long walk |

Logs can be saved as HTML too.

## Ideas

- **Daily history:** each morning, **Copy report** → viewer → **Save as HTML**, then **Start a new report**. A folder of
  daily pages shows your progress over weeks.
- **Compare two setups:** start a new report, run one setup for a day, save; change one setting, run another day,
  save. Compare **XP per hour** and **money per hour**. See [[Tweaking Settings]].
- **Share with your town:** a saved page shows your levels, quests and money without giving anyone access to your
  game.
- **Find what went wrong overnight:** paste the log, press **Problems**.

## Is it safe?

- **It can't use the network.** The page declares a content security policy (`default-src 'none'`), so the browser
  blocks every request it might make: no loading, no sending, no tracking. You can see it in the first lines of the
  file.
- **Your text stays on the page.** Nothing is uploaded or stored; closing the tab forgets it.
- **Saved pages contain no script,** only the text and charts you see.
- **Readable code:** the whole viewer is one HTML file with plain JavaScript you can read before you use it.

A saved report holds what the report says (levels, quests, money, player names from duels). Read it before you share
it, as you would the report text.

## For developers

Open `docs/report.html#example` or `docs/report.html#example-log` to start with an example shown (handy for
screenshots). The parser expects the format of **Copy report**: section titles at the left, their lines indented by
two spaces. Unknown sections are shown as they are, so new report sections appear without changes to the viewer.
