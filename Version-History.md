# Version history

The installed script shows its version at the top of the panel (`TW AutoFarm 1.9.6`). Every release is a public
commit: see [all changes](https://github.com/opsecfreak/tw-autofarm/commits/main), or open a commit to see its
exact lines.

## How updates reach you

1. A new version is pushed to the `main` branch of this repository.
2. Tampermonkey checks the script's update link about once a day, sees the higher `@version`, and installs it.
3. Your settings, log and report are kept. New settings arrive with their defaults. Now and then a version
   changes a setting once on purpose (to switch on a new default, for example) and says so in its notes.

To review an update before it runs, switch automatic updates off and update by hand: see
[Staying on a version](Safety-and-Open-Source#staying-on-a-version-and-reviewing-updates).

## 1.9.2 to 1.9.6 (current: 1.9.6)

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
