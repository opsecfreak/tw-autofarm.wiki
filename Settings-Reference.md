# Settings reference

Every setting in the **Settings** tab, what it does and its default. Settings are saved in your browser, per
character and world, and are kept when the script updates. **Reset settings** at the bottom of the tab puts all of
them back to these defaults.

**Contents:** [Profile](#profile-new-in-215) · [New in 2.0 to 2.1.5](#new-in-20-to-215) · [Main switches](#main-switches) · [Quests](#quests) · [Queue, travel and XP backup](#queue-travel-and-xp-backup) ·
[Sleep and health](#sleep-and-health) · [Money: bank and market](#money-bank-and-market) ·
[Skill points and town](#skill-points-and-town) · [Duels](#duels) · [Long runs and safety](#long-runs-and-safety) ·
[Settings on other tabs](#settings-on-other-tabs)

---

## Profile (new in 2.1.5)

| Setting | Default | What it does |
|---|---|---|
| Profile | auto | **auto**: a new install picks by your level and moves to *level 40 and up* at level 40. **Under level 40**: XP grind when quests wait, saloon NPC duels only (*safe*, at most 25 % of the day's energy), quest items no job gives up to $300 each / $1,000 a day. **Level 40 and up**: crafting materials when quests wait, NPC and player duels and bounties at *balanced* (at most 33 % of the energy), up to $1,000 each / $2,500 a day. Picking one sets only these settings. |

## New in 2.0 to 2.5.1

| Setting | Where | Default | What it does |
|---|---|---|---|
| Keep the copies of my gear that an upgrade needs | Items tab → Upgrades | on | Spare-gear selling leaves those copies alone, and the log says when 3 are ready. |
| Up to level | Items tab → Upgrades | 1 | How far it collects: 1 = 3 copies, 2 = 9, 3 = 27. |
| For | Items tab → Upgrades | gear I wear or a set of mine uses | Or every upgradeable piece you own. |
| Buy the missing copies at the home-town shops | Items tab → Upgrades | on | Tailor, gunsmith and general store, hourly, in your home town. |
| …at most this much per piece / a day | Items tab → Upgrades | $500 / $1,500 | Also counted toward the market's daily limit. |
| Upgrade by myself, for dollars only (2.4.0) | Items tab → Upgrades | on | With 3 copies in the bag, the estimate within the limit below and twice the estimate in cash. Stops for good if nuggets ever go down. |
| …at most this much per upgrade (2.4.0) | Items tab → Upgrades | $2,000 | The estimate comes from one upgrade you did by hand. |
| Copies from the market: at most this much a piece (2.4.0) | Items tab → Upgrades | $1,000 | For copies the shops don't sell. With no offer, a buy order at your home market. |
| Sell recipes of other professions and ones I already know (2.4.0) | Items tab → Sell what nothing needs | on | |
| Market listings: days (2.4.0) | Items tab → Sell what nothing needs | 5 | Every listing is an auction from the shop value + $10, for everyone. |
| Health share of new skill points (2.5.0) | not in the panel yet | 30 % | Of every batch of new skill points in the balanced and jobs builds, this share goes to Health. |
| Try locked quest jobs in my best clothes (2.5.0) | not in the panel yet | on | A job a quest needs that looks locked is tried once in your best clothes for it, again after 12 hours. Your clothes go back on afterwards (2.5.1). |
| Town construction only when no XP job can go (2.5.1) | Items tab → Town | on | Quest work, crafting materials and XP jobs first; at most 2 construction runs queued. Command: `set buildlast on` / `off`. |
| Work on the repeatable quests I have | Settings → Quests | off | Off: repeatable quests wait (finished ones are still turned in). |
| Also pick up repeatable quests | Settings → Quests | off | Takes repeatable quests from the saloon and the map. |
| Quests all waiting: crafting materials first | Items tab | on | When no quest can move: materials for the recipes that still raise your profession skill, then the XP grind. |
| Duels use at most this % of the day's energy | Duels tab | 33 | Player, bounty and saloon NPC duels share of the day's energy (quest fights and the 3 daily-order duels don't count). 0 = no limit. |
| Never lower a skill the jobs I work most use | Skills tab | on | The shaman (daily shifts and the one-time redistribution) keeps the skills of your 5 most-worked jobs. |
| One-time reskill (shaman) | Skills tab | limit $0 | Moves your skill points to a build in one go. Shows every point and the price; starts only with a dollar limit you set and a confirm box. Dollars only. |
| Places your quests ask for | Status tab | — | Pick the minimap spot of a place a quest sends you to ("Go to Ghost town"); Map shows it, Forget undoes it. |
| Commands | Status tab | — | A command box: `help`, `status`, `quests`, `log 20`, `places`, `place <name> = <spot>`, `skip <words>`, `set <name> <value>`, `reskill [<dollars> / stop]`, `start` / `stop`. Money limits only go down from the box. |

## Main switches

The tick boxes at the top of the Settings tab. Each one switches a whole feature on or off.

| Switch | Default | What it does |
|---|---|---|
| Quests first | on | Farms quest items before anything else. |
| Turn in quests | on | Turns in finished quests (walks to the giver, or to a town for saloon quests). |
| Accept follow-ups | on | After a turn-in, accepts the next quests that giver offers. |
| New saloon quests | on | In a town, picks up new saloon quests (at most hourly, while the quest log has room). |
| Pick up map quests | on | Asks the minimap's quest givers for new quests every 6 hours; walks to the ones you must accept in person. |
| Finish the area first | on | At a quest giver, does the quest work around there before moving on. |
| Daily orders (bonds) | on | Up to 3 crafts and 3 NPC duels a day for the daily orders, even with crafting or NPC duels off. |
| Craft quest items | on | Crafts a quest item one of your recipes makes, and farms its ingredients. |
| XP grind when idle | on | When every quest is waiting, grinds XP instead of idling. |
| Pick first reward | on | Quests with a reward choice take the first option instead of waiting for you. |
| Jobs on the way | on | On a long walk, does useful jobs on the route first. |
| Sleep when tired | on | Sleeps at home when energy runs out or HP is low. |
| Wake early for quests | on | With quest work waiting, wakes as soon as there is enough energy for it. |
| Bank at home | on | Deposits cash at your home-town bank while you're in town. |
| Craft | off | Crafts recipes that still raise your profession skill. |
| Gather materials | off | Farms crafting materials and your stock list during the XP grind. |
| Build up the town | on | Works on town construction when it gives about as much XP per energy as the best job. |
| Spend skill points | on | Spends new skill and attribute points by your build (Skills tab). |
| Buy quest items | on | Buys quest items no job gives, at home-town shops and the market. |
| Sell junk | on | Sells products nothing needs at your home-town store. |
| …on the market | on | Sells them on the market instead when that pays more. |
| Market deals | on | Buys market offers priced under what the store pays, and sells them to the store. |
| Use helpful items | on | XP and money items at once, energy items when out of energy, health items when hurt. |
| Open product bags | on | Opens "Bag with a … product" as they come in. |
| Open boxes and chests | on | Opens boxes, chests and parcels (never one that needs a key). |
| Learn recipes | off | Learns profession recipes you find, once your skill is high enough. |
| Login bonus | on | Collects the daily login bonus. |
| Best clothes per job | on | Puts on the best set you own for each job, the duel set for duels. |
| Job items (labor points) | on | Uses "+50 labor points towards …" items when they open a job a quest needs. |
| Fast horse for walks | on | Your fastest horse for walks. |
| Wear quest clothes | on | Puts on clothes a quest asks for, once they're in your bag. |
| NPC duels | off | Fights saloon NPCs for XP while in a town. |
| Player duels | off | Duels players nearby when the odds are good (risk level on the Duels tab). |
| Town invites | off | Invites players without a town to yours (needs the right to invite). |
| Wait for my tasks | on | While tasks you queued are in the queue, adds nothing to the queue and cancels nothing. Turn-ins, selling and banking where you stand still happen. |

## Quests

| Setting | Default | What it does |
|---|---|---|
| Run length for quest items | auto | Which job length to farm quest items with. **auto** picks per energy. |
| Auto: fastest run length, if it costs at most this × the energy of the cheapest | 2 | How much extra energy a faster run may cost. |
| Order | Priority | **Priority**: closest to done, least effort first. **My order**: the order on the Quests tab. |
| Walks longer than this count double (min) | 5 | Near quest stops go before far ones. Away mode lifts this. |
| Finish the area first: the area is this walk around the quest giver (min) | 30 | How far "the area" reaches. |
| Re-read the quest log every (min) | 3 | |
| Also pick up repeatable quests | on | |
| Wake me from a sleep I queued myself (at the wake levels) | on | Ends your own sleep only once energy and HP reach the wake levels. |
| Jobs on the way: up to this many minutes per trip | 30 | |
| Far trips also at night | on | The sword master and the Master Field Cook trips may run at night too, not only in away mode. |
| …from / …to (hour) | 23 / 7 | The night window, in your computer's time. |

## Queue, travel and XP backup

| Setting | Default | What it does |
|---|---|---|
| Tasks to keep queued | 0 | 0 = as many as the game allows (4, or 9 with the automation bonus). |
| XP grind: longest walk to a job (min) | 20 | Jobs farther than this from where the queue ends are ignored. |
| XP grind: switch job only if better by (%) | 15 | Stops it hopping between jobs that are about as good. |
| Re-read job values every (min) | 10 | |
| Backup plan (chain of objectives) | | What to do when no quest needs anything: XP / money grind, a specific job, farm an item, sleep or wait. |

## Sleep and health

| Setting | Default | What it does |
|---|---|---|
| Town id to sleep in | 0 | 0 = your home town. |
| Wake early for quest work at energy (points) | 20 | With quest work waiting. |
| …and HP (%) | 20 | |
| Otherwise wake at energy (%) | 95 | |
| Wake at HP (%) | 90 | |
| Sleep when HP is under (%) | 10 | |
| Low HP: under this HP (%) check each job's danger | 30 | |
| …and skip jobs more dangerous than (%) | 15 | Skipped for 20 minutes; safer jobs go first. |

## Money: bank and market

| Setting | Default | What it does |
|---|---|---|
| At home, deposit when cash is at least ($) | 100 | |
| Keep this much cash ($) | 0 | Left in your pocket after a deposit. |
| Walk home to bank at ($, home within 30 min) | 5,000 | The walk goes after the queued tasks. |
| Walk home from farther at ($) | 10,000 | |
| …up to this walk (min) | 120 | |
| Of every deposit, this % to the town treasury | 10 | Set 0 to keep it all. |
| Bank part of it in other towns when far away | off | Uses a nearby bank with a low fee. |
| Market and shops: at most this per item ($) | 300 | |
| …and this much a day in all ($) | 1,000 | All market and shop spending together. |
| Sell on the market only for at least this much more than the store ($) | 10 | |
| Selling: keep this many of each product | 3 | |

Purchases are made in your home town only (offers in towns within 30 min of home are bought and walked to).

## Skill points and town

| Setting | Default | What it does |
|---|---|---|
| Free skill points go to | Construction | Used by the **construction** build. The other builds are on the Skills tab. |
| Free attribute points go to | Strength | Used by the **construction** build. |
| Up to this many points to open a job a quest or crafting is stuck on | 10 | |
| Construction in the XP grind when it gives at least this % of the best job's XP | 60 | |
| Construction paid by | the town treasury | Or **me**. |
| Town invites a day | 2 | |

## Duels

| Setting | Default | What it does |
|---|---|---|
| Player duels a day | 3 | Picking a risk level on the Duels tab sets this for you. |
| …only opponents with a duel level at least this much under mine | 3 | 0 = the win chance alone decides. |
| …within this walk (min) | 10 | |
| …while I carry at most this much cash ($) | 100 | A lost duel takes cash, so it banks first. |
| NPC duels a day | 5 | |
| NPCs at most this many levels above me | 0 | |
| Duels only with HP at least (%) | 80 | |

## Long runs and safety

| Setting | Default | What it does |
|---|---|---|
| Reload the page if nothing happens for (min) | 20 | 0 = off. |
| Reload after this many errors in a row | 8 | |
| Also reload every (hours) | 0 | 0 = off. |
| Check every (seconds) | 6 | How often it looks at the game. |
| Dry run | off | Plans and logs, queues nothing. |
| Reset settings | | All settings back to the defaults on this page. |
| Clear job blacklist | | Jobs skipped after errors or danger are allowed again. |

## Settings on other tabs

| Tab | Settings there |
|---|---|
| **Farm** | What to farm (Quests / XP / Money, with a time limit), run length, longest walk to a job, turn-ins while farming, duel-safety banking ($1,000), build up the town, use items, sleep. |
| **Level up** | Level up mode, food, drinks and buffs, and energy items before sleeping. |
| **Duels** | Risk level, Hunt win chance and walk, player duels a day, duel buffs. |
| **Skills** | Your build (balanced, duel, XP jobs, construction), duel style (melee / shooter) and the shaman plan. |
| **Items** | Crafting, keep in stock, selling, clothes, and items from a helper character. |
| **Advisor** | Craft for profit. |
| **Status** | Going away (1–12 h), far-trip spots, the shopping list. |
