# Telegram commands

The **telegram edition** (branch [`telegram`](https://github.com/opsecfreak/tw-autofarm/tree/telegram)) is the
[[Main and Helper Characters|helper edition]] plus commands and reports by **in-game telegram**. Your main character
tells its helpers what to do, and they answer and report back.

> **Read this first.** The West's terms allow one account per player per world (art. 5.4), and multi-accounts can be
> banned immediately. Automation is against the terms too (art. 11.1). Telegrams are stored on InnoGames' servers, so
> every command and answer is a written record there. You use this at your own risk.

**[➜ Install the telegram edition](https://raw.githubusercontent.com/opsecfreak/tw-autofarm/telegram/tw-autofarm.user.js)**
on every character. Not sure it's the one you need? See [[Which Script Do I Need]].

## Set up

1. On each character, Trades tab → **Main and helper**: pick *the main character* or *the helper*. On a helper, type
   the main's name and player id.
2. Trades tab → **Telegram commands**:
   - **On the main:** tick it and type your helpers' names.
   - **On each helper:** tick it. Optional: **Obey commands that change things**, and a **daily report** hour.

![Telegram commands on the main character](https://raw.githubusercontent.com/opsecfreak/tw-autofarm/telegram/docs/img/telegram-main.png)

## Sending commands

Type one command per line in the main's box and press **Send**. You can also write the telegram yourself: put `AF` at
the start of the subject and one command per line in the text. Each helper:
- reads its telegrams every 5 minutes, even while stopped;
- runs only lines the game says the main character wrote;
- answers in the same telegram, and the answer shows up on the main's panel.

| Always (read only) | Only with "Obey commands that change things" |
|---|---|
| `status`, `report`, `quests`, `log 20`, `energy`, `places`, `upgrades`, `skills`, `help` | `start`, `stop`, `work Picking cotton 2h`, `work stop`, `sell 10 Feather at 9`, `set farmmode xp`, `skip <words>`, `place <name> = <spot>`, `reskill` |

Every command of the normal edition is on the [[Command Card]]. The telegram commands, with what each one does, are in
**[TELEGRAM.md](https://github.com/opsecfreak/tw-autofarm/blob/telegram/TELEGRAM.md#commands)**.

## Good to know

- Commands that were already in the inbox when you switched telegrams on are not run.
- Answers are cut at about 2,000 characters.
- `sell` lists for everyone on the home-town market, as an auction from the shop value + $10, with your price as
  the buy-now price, for 5 days (2.4.0). AutoFarm can't list for town members only yet. The [[Market Helper]] add-on can.
- The telegram requests come from the game's own code but haven't been tried live yet. Problems show up in the log as
  `Telegrams: …`.
