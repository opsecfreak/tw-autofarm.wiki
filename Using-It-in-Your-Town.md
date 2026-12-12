# Using it in your town

AutoFarm works from your **home town**, the town you're a member of. It banks there, sleeps in its hotel, shops at
its store and market, and helps build it. There's nothing to type: it reads your town from the game every time the
page loads, and follows you if you move to another town.

## What your town needs

| Building | What the bot uses it for |
|---|---|
| **Bank** | Deposits, so a lost duel costs you little. The deposit fee is set by the town. |
| **Hotel** | Sleeping when energy or HP runs low, in the best room the hotel has. |
| **General store** | Selling spare products and buying quest items. |
| **Market** | Quest items no job gives, and orders between your own characters. |

**No town yet?** Ask a founder or councillor for an invite, or found your own. Without a home town the bot can't bank
or sleep in a hotel. Your character profile in the game shows your town.

## What it does for your town

![Items tab → Town](https://raw.githubusercontent.com/opsecfreak/tw-autofarm/main/docs/img/town.png)

| What | Default | Where to change it |
|---|---|---|
| **Treasury share:** part of every deposit goes into the town treasury, which pays for town buildings | 10 % | Items tab → **Town** (0 = keep it all) |
| **Town building:** during the XP grind it works on the town's buildings when that gives at least 60 % of the best job's XP | on, paid by the treasury | Items tab → **Town** |
| **Never duels your town:** player duels and bounty hunting skip your town and your alliance | always | |
| **Town invites:** invites players without a town nearby, 2 a day. Only founders and councillors may invite | off | Settings → **Town invites**, and Settings → **Skill points and town** |

![Settings → Skill points and town](https://raw.githubusercontent.com/opsecfreak/tw-autofarm/main/docs/img/settings-town.png)

## Share it with your town

Paste this into your town forum or chat:

```text
TW AutoFarm: a free, open-source script that plays your character while you're away
(quests, levels, banking, sleep). Install, about 2 minutes:
1. Add Tampermonkey to your browser (Chrome, Firefox or Edge add-on store).
   Chrome/Edge/Brave: right-click its icon > Manage extension > switch on "Allow User Scripts".
2. Open https://raw.githubusercontent.com/opsecfreak/tw-autofarm/main/tw-autofarm.user.js and press Install.
3. Open the game in ONE tab, click AutoFarm at the top left, press Start.
Guide with pictures: https://github.com/opsecfreak/tw-autofarm/wiki/Installation
It banks in our town, sleeps in our hotel, puts 10% of each deposit into the town treasury
and never duels our town or alliance. Not approved by InnoGames: use it at your own risk.
```

## When several town members use it

- **Each copy plays only its own character.** They don't talk to each other or get in each other's way.
- **Market deals** (on by default) buys offers at your home market that are priced under what the general store pays,
  and sells them at the store. If your town passes items to each other cheaply on the market, switch **Market deals**
  off (Settings → main switches) so the bot doesn't take them.
- **The town grows faster.** Everyone's treasury share and town building add up. A member who'd rather keep all their
  cash sets the share to 0.
- **Founders and councillors** can switch on **Town invites** to bring in players without a town nearby, a few a day.

## Banking in town

![Settings → Money: bank and market](https://raw.githubusercontent.com/opsecfreak/tw-autofarm/main/docs/img/settings-money.png)

| Setting | Default | What it means |
|---|---|---|
| At home, deposit when cash is at least | $100 | Standing in your home town with this much or more, it deposits. |
| Keep this much cash | $0 | Left in your pocket after a deposit. |
| Walk home to bank at | $5,000 | It walks home to bank after the queued tasks, if home is within 30 min. |
| Walk home from farther at | $10,000 | …from up to 120 min away. |
| Of every deposit, this % to the town treasury | 10 | The treasury share above. |

**Duel safety** (Farm tab, default $1,000): while home is within 30 minutes, it walks home to bank at that amount, so
you never carry much where duellers can take it.

If it isn't banking, the **Log** tab says why. See [[Troubleshooting and FAQ]].

## Sleeping in town

It sleeps in your home town's hotel, in the best room it has, when energy or HP runs low, and wakes when rested. To
sleep in another town, set **Settings → Sleep and health → Town id to sleep in** (0 = home town).

## Two characters in the same town

If you play a second character in the same town, the main character can post buy orders at your home market for the
second one to fill. See [Optional: a helper character](https://github.com/opsecfreak/tw-autofarm#8-optional-a-helper-character)
in the README.
