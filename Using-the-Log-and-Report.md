# Using the log and report

The bot writes down everything it does and why. The **Log** tab is the step-by-step record; the **Report** tab is the
summary. Both answer most questions without any guessing.

## The Log tab

![Log tab](https://raw.githubusercontent.com/opsecfreak/tw-autofarm/main/docs/img/log.png)

- Every line has a date and time, newest at the bottom. The last 400 lines are kept across reloads and updates; the
  tab shows the newest 250, and **Copy log** copies all of them.
- Green-ish lines are good news (a quest turned in, a deposit), amber ones are worth a look (something it can't do),
  red ones are errors.
- **Copy log** puts it on your clipboard; **Clear** empties it.
- A version line (`──── Now running TW AutoFarm …`) marks where an update started.

### Reading a line

Most lines say **what** it did and **why**:

```
Queued quests need Wood 0/4 → Felling trees 10m (~0.52 per run) · finishes a quest (~8 runs, ~40 energy)
```

Your quests need 4 Wood and you have none; Felling trees for 10 minutes gives about half a Wood per run; about 8 runs
(40 energy) will finish the quest.

```
Going to sleep (luxurious_apartment): out of energy (0, next job needs 1). Wake at energy ≥ 95% and HP ≥ 90%.
```

Out of energy, so it sleeps in the best room of your hotel, and says when it will wake.

### Common lines and what to do

| Line starts with | Means | Do |
|---|---|---|
| `Queued …` | A task went into your queue, with the reason | Nothing. |
| `Turned in quest` / `Accepted new quest` | Quest progress | Nothing. |
| `Deposited $…` / `Paid $… into the … treasury` | Cash banked, and your town's share | Nothing. |
| `In … with $… but not depositing: …` | Banking skipped, with the reason (your limits) | Change the named setting if you disagree. |
| `Going to sleep` / `Waking up early for …` | Sleep and wake | Nothing; see [[Tweaking Settings]] to sleep less. |
| `Skipping … for now: danger …% while HP is low` | A risky job is avoided while hurt | Nothing; it comes back in 20 minutes. |
| `Do this one yourself: …` | A quest step only you can do | Do it when you're back. |
| `Idle: …` | Nothing worth doing right now, and why | Usually waiting for queued work; check the reason. |
| `Waiting for your own … tasks` | Your tasks are in the queue | Nothing; it carries on after them. |
| `Another game tab is running AutoFarm` | Two game tabs are open | Close one. |
| `Reloading the page: …` | It reloads to refresh or recover | Nothing. |
| `Could not …: <reason>` | The game refused something; its reason follows | Read the reason; often a limit or a missing building. |
| `Error: … invalid session` | You were logged out | Log in again in that tab. |

### Finding things

- Ctrl+F in the panel works on the visible lines.
- For long logs, paste **Copy log** into the [[HTML Reports]] viewer: it has a search box and filters (problems,
  quests, money, duels, sleep…), and shows how busy each hour was.

## The Report tab

![Report tab](https://raw.githubusercontent.com/opsecfreak/tw-autofarm/main/docs/img/report.png)

The report counts everything since you pressed **Start a new report** (or since you installed the script):

| Section | What's in it |
|---|---|
| Summary | Time covered and time running, levels and XP, next levels with the XP rate, profession skill, cash, money earned, banked, fees and your town's share |
| Quests turned in / New quests | Each one with its time and who gave it |
| Jobs done | Runs per job and length, total runs and energy |
| Items found / Crafted / Sold | What came in, what it made, what it sold |
| NPC duels / Player duels | Wins, losses, XP, and each player duel with its odds |
| Town construction | Runs per building |
| Sleep | How often and how long |
| Skill points | Where each level's points went |
| Market and shops / Items used | Purchases, listings, pick-ups, boxes opened |
| Needs you | Steps only you can do |

**Copy report** puts it on your clipboard as text, and **Start a new report** resets the counts (the log is kept).

### Using the report well

- **Start a new report before a long run** (overnight, a weekend). The report then shows exactly that run.
- **Compare per hour, not totals.** Runs of different lengths only compare fairly per hour; the
  [[HTML Reports]] viewer works out XP and money per hour for you.
- **Read "Needs you" first** when you come back.
- **Keep a history:** save each report as HTML ([[HTML Reports]]) to see your progress over days and weeks.

## The Advisor tab

Next to Status. It compares the options for your energy right now (XP grind, quest work, duels, construction) per
energy point, from what really happened, and names the best. Check it after a few hours of running, and again after
you change a setting.

## Asking for help

Send **Copy log** and diagnostics (Status tab → **Diagnostics**, then **Copy diagnostics**) with a short description.
Read them first: see [[Privacy and Your Data]] for what they contain.
