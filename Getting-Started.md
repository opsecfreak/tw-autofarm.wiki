# Getting started

## Open the panel

1. Log in to The West and enter your world.
2. Keep the game open in **one tab only**. If you open a second tab, the second one waits and says so in the log.
3. Click the brown **AutoFarm** button near the top left of the game, then press **Start**.

![Click the AutoFarm button, then press Start](https://raw.githubusercontent.com/opsecfreak/tw-autofarm/main/docs/img/start.png)

| To do this | Do this |
|---|---|
| Open or close the panel | Click the **AutoFarm** button. **✕** closes it too. The bot keeps running either way. |
| Move the button or panel | Drag the button, or the panel's dark title bar. |
| Start | Press **Start** in the title bar. The button turns green with a dot: `AutoFarm ●`. |
| Stop | Press **Stop**. It never cancels tasks already in your queue. |

Settings are saved in your browser, separately for each character and world.

## Pick what you want

| I want to… | Press |
|---|---|
| **Do my quests** (the default) | **Farm** tab → **Quests**, then **Start** |
| **Level up fast and leave it running** | **Level up** tab → **Level up until I stop** (or 12 h / 24 h / 48 h) |
| **Make money** | **Farm** tab → **Money**, then **Start** |
| **Grind XP but still do quests** | **Farm** tab → **XP** |
| **Go away for a few hours** | **Status** tab → **Going away?** → 1 h / 3 h / 5 h / 12 h |
| **Duel players I can beat** | **Duels** tab → pick a risk level |
| **Just watch first** | **Settings** → **Long runs and safety** → **Dry run**: it plans and logs, but queues nothing |

You can switch at any time. A switch only changes what the bot does next; nothing already queued is cancelled.

## Your home town matters

The bot banks, sleeps and shops in your **home town**, the town you're a member of. It reads it from the game, so
there is nothing to type. You need to:

1. **Join a town.** Ask a founder or councillor for an invite, or found your own.
2. **Have a bank there.** Banks are a town building. If your town has none, it has to be built first.

Without a home town it can't bank or sleep in a hotel. More in **[[Using It in Your Town]]**.

## What it does on its own

Once started, each check (every few seconds) it:

1. turns in finished quests and accepts new ones;
2. banks the cash you carry when you're in town;
3. spends new skill points and opens product bags;
4. plans the next job: an item a quest needs first, otherwise the best XP job;
5. puts on the best clothes for that job, then queues it;
6. goes to sleep when out of energy or hurt, and wakes up when rested.

Everything it does gets a line in the **Log** tab. The **Status** tab shows what it's doing now and plans next.

## When you come back

- **Report** tab: what happened since you left (levels, XP, money, quests, items, duels).
- **Advisor** tab: what your energy is best spent on now.
- **Log** tab: every step, with times.
- **Commands** (Status tab): type `status`, `quests` or `log 10` and press Enter. All of them: **[[Command Card]]**.

Next: **[[Features]]**.
