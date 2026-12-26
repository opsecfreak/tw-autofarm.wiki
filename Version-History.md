# Version history

The installed script shows its version at the top of the panel (`TW AutoFarm 2.1.5`). Every release is a public
commit: see [all changes](https://github.com/opsecfreak/tw-autofarm/commits/main), or open a commit to see its
exact lines.

## How updates reach you

1. A new version is pushed to the `main` branch of this repository.
2. Tampermonkey checks the script's update link about once a day, sees the higher `@version`, and installs it.
3. Your settings, log and report are kept. New settings arrive with their defaults. Now and then a version
   changes a setting once on purpose (to switch on a new default, for example) and says so in its notes.

To review an update before it runs, switch automatic updates off and update by hand: see
[Staying on a version](Safety-and-Open-Source#staying-on-a-version-and-reviewing-updates).

## 2.5.1: jobs keep going (all three editions)

The normal edition is also the release **[v2.5.1](https://github.com/opsecfreak/tw-autofarm/releases/tag/v2.5.1)**
(one character). The helper and telegram editions are `2.5.1 helper` and `2.5.1 telegram` on their branches.
- **Skill shifts the bot plans never hold up work.** It used to let the queue run empty for the shaman (no new tasks
  for up to 3 hours, its own waiting tasks cleared), even where only you could press the shaman's OK. Now such a
  shift is an idea in the log, and the bot keeps working. One it can do itself goes only when the queue is empty by
  itself. A shift you start yourself still empties the queue first.
- **Jobs that need their own clothes** go in right behind the running task, with their clothes on first. The game
  checks labor points when a job is queued, so they used to be dropped one after another. The 2.5.0 clothes test
  now puts your clothes back and reads the job list again.
- **No quest work:** crafting materials and XP jobs first. Town construction only when no XP job can go, at most 2
  runs queued (`set buildlast off` for the old way).

## 2.5.0: quests that can't move, Health, and the quest log (all three editions)

The normal edition is also the release **[v2.5.0](https://github.com/opsecfreak/tw-autofarm/releases/tag/v2.5.0)**
(one character). The helper and telegram editions are `2.5.0 helper` and `2.5.0 telegram` on their branches.
- **Event items are left to you:** an item the market refuses ("This item can't be sold") is no longer looked for,
  ordered or farmed, and its quest says why.
- **Skill points:** 30 % to Health; a locked quest job counts double and gets half the rest towards it; less riding;
  the shaman never lowers Health.
- **Locked quest jobs** are tried once in your best clothes for them.
- **Arriving somewhere:** the giver of a minimap spot known by its number is found; a full quest log is said plainly.
- **Drop** on the Quests tab (it asks first) frees a quest log slot.

## 2.4.0: purchases, market and upgrades (all three editions)

The normal edition is also the release **[v2.4.0](https://github.com/opsecfreak/tw-autofarm/releases/tag/v2.4.0)**
(one character), with the script and the command card. The helper and telegram editions are `2.4.0 helper` and
`2.4.0 telegram` on their branches.
- **Upgrades by itself, for dollars only.** With 3 copies in the bag, it upgrades the piece itself when all of these
  hold:
  - the estimate is at most $2,000;
  - you carry twice the estimate in cash;
  - the day's limit has room.

  It learns the price from one upgrade you do by hand, and does one upgrade at a time. If nuggets ever go down,
  automatic upgrades stop for good.
- **Upgrade copies from the market:** what the shops don't sell, at up to $1,000 a piece, else a buy order at your
  home market.
- **Selling:** recipes of other professions and copies of recipes you know, and a second copy of a set piece that
  can't be upgraded.
- **Market listings are auctions:** bids start at the shop value + $10, they run 5 days, and they're open to
  everyone. The telegram edition's `sell` command lists the same way.
- **"Slept: 0/1" quest steps:** the next sleep runs to the full wake levels.

See [[Features]] and [[Settings Reference]].

## Add-on: TW Market Helper 2.1.0

A new add-on script in [`addons/`](https://github.com/opsecfreak/tw-autofarm/blob/main/addons/README.md) on `main`, with
its own red **Market** button. See [[Market Helper]].
- **Sell:** sorts your bag the way the Item Manager does: quests, your profession's recipes, best sets, upgrade
  copies, and AutoFarm's keeps. Filters (clothes, weapons, horses, products, recipes, potions/food/boxes, set pieces),
  search and sort. Nothing is ticked until you tick it. Prices from what items went for, else the cheapest buy-now,
  else halfway to the shop price. Everyone or town members, 1 to 7 days, auction from the shop value + $10. It sells
  everything ticked in one go, in your home town, after you say yes.
- **Auctions:** your bids show up by themselves. With a cap, it bids again in the last 10 seconds, reading every second
  then, from your bank account. Practice until you turn on live bidding.
- **Buy-now, Browse, Prices, News:** buys under your limits within a daily cap; the market with shop prices and walking
  time; a price list you can share; the game's outbid telegrams read for you.
- Dollars only. It never uses nuggets, and never picks up from another town.

## 2.3.0: skill points by goals (all three editions)

The normal edition is also the release **[v2.3.0](https://github.com/opsecfreak/tw-autofarm/releases/tag/v2.3.0)** (one character), with the
script and the command card. The repository's documentation is now split into sections under
[`docs/`](https://github.com/opsecfreak/tw-autofarm/blob/main/docs/README.md).


- **Gear counts half:** in the balanced and jobs builds, a skill counts as your own points plus half of what your gear
  adds. Each new point goes to the skill furthest below its share, so a skill your gear lifts high (riding on a good
  horse) stops soaking up points.
- **Each level spreads:** no skill takes more than 60% of a batch. Attribute points go the same way.
- **New on the Skills tab:** "Where new points go" (with and without gear), the `skills` command (also by telegram),
  and a goal line naming what your gear lifts.

## 2.2.0: item upgrades (all three editions)

- **Keeps copies:** spare-gear selling no longer sells the copies an upgrade needs (3 identical items of one level
  make one item a level higher, up to 5).
- **Buys missing copies** at the home-town tailor, gunsmith and general store, within your limits.
- **Says when 3 are ready:** in the log, on the Items tab, and with the `upgrades` command (also by telegram).
- **Never presses the upgrade itself:** the game charges dollars or nuggets depending on the item.
- The editions now share one version number: `2.2.0`, `2.2.0 helper`, `2.2.0 telegram`.

## Telegram edition 2.1.5.2 (the `telegram` branch)

The helper edition plus commands and reports by in-game telegram. See [[Telegram Commands]] first: The West's terms
allow one account per player per world.
- Trades tab → **Telegram commands**: the main sends its helpers commands (subject `AF…`, one per line) and shows
  their answers.
- A helper runs only what the main's player id wrote, and answers in the same telegram. Commands that change things
  only when you allow them.
- New commands: `report`, `work <job> [hours]`, `sell [count] <item> [at <$ each>]`. Optional daily report telegram.

## Helper edition 2.1.5.1 (the `helper` branch)

For a main character plus a helper character in the same town. See [[Main and Helper Characters]] first: The West's
terms allow one account per player per world.
- Trades tab → **Main and helper**: say which character is which.
- The helper fills the main's buy orders at the home market by itself, farms what it ordered, and keeps what its own
  quests need.
- Optional, off by default: the helper sends its bank money above a floor to the main by bank transfer.
- Installs from the helper branch update from it.

## 2.0 to 2.1.5 (current: 2.1.5)

**Quests**
- **Quests that can't be finished wait:** an open step with no way right now (an item no job drops and no shop or
  market sells within your limit, a job without enough labor points, a fort battle, a place nobody knows) makes the
  quest count much less, so the energy goes to quests that can be finished. The Quests tab says why.
- **Same-series quests:** an item no job, recipe or market gives comes from the open quest of the same series, which
  goes first.
- **Repeatable quests off** by default (Settings → Quests); finished ones are still turned in.
- **Places** ("Go to Waupee's Indian village"): learned when the step ticks, or picked once on the Status tab, then
  walked to after the work nearby.
- **Far quests:** long walks followed to the end; a dropped walk goes via the job next to the place; quest fights
  ("Defeat X") from the saloon's duel list.
- **Crafting when quests wait:** materials for recipes that still raise your profession skill, before the XP grind.
- **Job items** keep quests open and are used when the job comes up.

**Duels**
- Duels run as their own session: queue empty, duel set on (checked piece by piece), duels, normal clothes back on.
- Duel-set safety: quest clothes stay on whichever item id the game reports; no fight without a weapon in hand.
- Duels use at most a third of the day's energy (Duels tab).

**Money, skills, settings**
- Quest items no job gives: at most $1,000 each and $2,500 a day by default (changed once by this update); an item
  waiting for pickup in another town isn't bought again.
- "Jobs & quests first" build; a one-time skill redistribution at the shaman (dollars only, a limit you set); the
  shaman never lowers skills your most-worked jobs need.
- **Level profiles:** under 40 and 40+ ([[Installation]], Step 3).
- **Command box** on the Status tab (`help` lists the commands).

**Fixes**
- Jobs the game drops right after queueing aren't counted as runs (quests no longer look "stuck").
- It wakes when the energy fills the queue, not for one job.
- Timed steps like "(1 hour 4 minutes 45 seconds / 3 hours)" add up right.
- The same "No job drops X" lines no longer repeat after every page reload.
- Clothes go on before a job starts (the game reads them at the start).

## 1.9.2 to 1.9.6

- **Advisor tab:** what's worth your energy right now (XP grind, quest work, duels, construction), compared per
  energy point, with what really happened: XP an hour, XP per energy point per job, duel results.
- **Tactical duels:** won cash and bounties count toward a duel's value; a player who beat you is left alone for a
  week; one you beat before counts as easier.
- **Crafting economics:** profit and skill gain per recipe on the Advisor tab; optional **Craft for profit** (off by
  default).
- **Craft quest items:** a quest item one of your recipes makes is crafted and its ingredients farmed, even with
  crafting off.
- **"Resolve: X" quests:** walks to the map location that offers quest X and accepts it there.
- **XP grind when idle:** when every quest is waiting, the XP grind runs instead of idling.
- **Quest items are bought before banking:** in your home town it buys first, then deposits; the cash for an item on
  the shopping list stays out of the bank.
- **Finish the area first:** the quest work around a giver goes first, then farther quests.
- **Pick up map quests:** the minimap's quest givers are asked for new quests every 6 hours.
- **Daily orders (bonds):** up to 3 crafts and 3 NPC duels a day.
- **Opens boxes and chests** (never one that needs a key, a premium one, or one a quest wants).
- **Job items:** "+50 labor points towards …" items are used when they open a job a quest needs.
- **Best clothes per job** on by default.
- **Balanced skill points:** the new default build.
- **Fixed:** NPC duels logged your total XP as the XP gained.

## 1.9.1

The first public release.
