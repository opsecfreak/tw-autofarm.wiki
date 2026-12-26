# Features

Every feature has an on/off switch at the top of the **Settings** tab, with its limits below. Untick anything you'd
rather do yourself.

**Contents:** [Quests](#quests) · [Levelling and money](#levelling-and-money) · [Sleep, health and items](#sleep-health-and-items) ·
[Banking](#banking-and-your-town) · [Clothes](#clothes) · [Duels](#duels) · [Skill points](#skill-points) ·
[Crafting and the market](#crafting-and-the-market) · [Advisor, report and log](#advisor-report-and-log) ·
[Helper character](#optional-a-helper-character)

---

## Quests

![Quests tab](https://raw.githubusercontent.com/opsecfreak/tw-autofarm/main/docs/img/quests.png)

The **Quests** tab lists your open quests, what each still needs, and how the bot plans to get it.

- **Items from jobs:** for each item a quest needs, it picks the job with the best drop chance per energy point, near
  your other work.
- **Job steps:** steps like "do job X (30 minutes)" are queued with the right run length.
- **Turn-ins and follow-ups:** finished quests are turned in, and new saloon quests and follow-ups are accepted.
- **Shopping list:** items no job gives are bought at your home-town shops or market, within your spending limits.
- **Crafted quest items:** an item one of your recipes makes (a Slice of cake, for example) is crafted, and its
  ingredients are farmed.
- **Quest givers on the map:** the minimap's givers are asked for new quests every 6 hours. A quest you must accept
  in person is walked to: near ones first, far ones once the current area is done.
- **Arriving somewhere** (your own walk or the bot's): it turns in and accepts what the givers there offer, including
  minimap spots known only by their number (2.5.0). With a full quest log (30 of 30) the game takes no new quests, and
  the log says so.
- **Quests that can't move say why** (an event item, a place nobody knows, an earlier part given somewhere unknown,
  labor points). Their energy goes to quests that can be finished.
- **Event items (2.5.0):** when the market refuses a buy order with "This item can't be sold" (holiday items), the
  item counts as an event item. It is no longer looked for, ordered or farmed, and its quest waits for you.
- **Drop (2.5.0):** on the Quests tab, next to a quest that can't be finished. It asks first, then cancels the quest
  in the game, so a slot is free.
- **"Resolve: X" steps:** the bot walks to the map location that offers quest X and accepts it there.
- **Finish the area first:** at a quest giver, it does the quest work within 30 minutes of there before moving on.
- **Work on the way:** on a long walk, useful jobs that lie on the route are done first.
- **What's left for you:** steps only you can do (a fort battle, for example) are named in the log as "Do this one
  yourself".

## Levelling and money

![Farm tab](https://raw.githubusercontent.com/opsecfreak/tw-autofarm/main/docs/img/farm.png)

- **Farm modes** (Farm tab):
  - **Quests** (the default): quest work first, the XP grind when every quest is waiting;
  - **XP**: the jobs with the most XP per energy point;
  - **Money**: the jobs with the most dollars per energy point.

  XP and Money can run for a set time (12, 24 or 48 h) and then switch back to quests.
- **Best jobs for you now:** a ranked list with XP and $ per energy point and the walk to each job.
- **Level up mode** (Level up tab): one button for a long, hands-off run. XP jobs only, the best clothes for each
  job, the fastest horse for walks, and an energy item before sleeping. **Stop** puts your own settings back.
- **Town construction:** helps build up your town, as the last thing in the XP grind: only when no XP job can go,
  at most 2 runs queued (2.5.1).

![Level up tab](https://raw.githubusercontent.com/opsecfreak/tw-autofarm/main/docs/img/level.png)

## Sleep, health and items

- **Sleep:** out of energy or badly hurt, it sleeps in your home town's best hotel room and wakes at the energy and HP
  levels you set. With quest work waiting, it wakes as soon as there is enough energy for it.
- **Items first:** an energy item before sleeping (optional), and a health item instead of the bed when one is enough.
- **Bags and chests:** product bags and boxes are opened as they come in. Never one that needs a key, a premium item,
  or one a quest wants.
- **XP and money items:** used at once.
- **Job items:** an item like "+50 labor points towards …" is used when it opens a job a quest needs.
- **Never used:** automation bonuses, premium/VIP items, nuggets, bonds, tickets, reset items and character bonuses,
  whatever their text says.

## Banking and your town

How it works with your town (bank, hotel, treasury share, town building, sharing it with town mates): **[[Using It in Your Town]]**.

![Settings → Money: bank and market](https://raw.githubusercontent.com/opsecfreak/tw-autofarm/main/docs/img/settings-money.png)

Cash you carry can be lost to another player in a duel, so the bot banks it.

| Setting (Settings → Money) | Default | What it does |
|---|---|---|
| At home, deposit when cash is at least | $100 | Deposits whenever you're in your home town with this much. |
| Keep this much cash | $0 | Left in your pocket after a deposit. |
| Walk home to bank at | $5,000 | Walks home after the queued tasks, when home is within 30 min. |
| Walk home from farther at | $10,000 | …from up to 120 min away. |
| Of every deposit, this % to the town treasury | 10 | Helps pay for town buildings. Set it to 0 to keep it all. |
| Bank part of it in other towns when far away | off | Uses a nearby town's bank when its fee is low enough. |

**Duel safety** (Farm tab) walks you home to bank at **$1,000** when home is within 30 minutes. If it isn't
banking, the log says why.

## Clothes

- **Best clothes per job** (on by default): the game's own item calculator picks the set for each job, put on before
  the job starts. The game checks labor points when a job is queued: a job that only opens in its own clothes goes in
  right behind the running task, with its clothes on first (2.5.1).
- **Duel set:** the best duel clothes and weapon for your style (melee or shooter), for duels and while idle or
  asleep.
- **Fastest horse for walks.**
- **Quest clothes:** an item a quest asks you to wear is put on once it's in your bag.

## Item upgrades (2.2.0, by itself since 2.4.0)

Three identical items of the same level combine into one item a level higher, up to level 5. Level 1 takes 3 copies,
level 2 takes 9 and level 3 takes 27. You do it in the game: Inventory → **Upgrade Items**, after taking off the
piece you wear. Items that need a level under 20 can't be upgraded (except the donkey and grey rags). Level 1 adds at
least +1 to each of the item's skills and attributes; each later level adds 10 % of the base.

- **Keeps copies:** spare-gear selling leaves alone the copies an upgrade needs, for the clothes, weapons and horses
  you wear or a set of yours uses (or every upgradeable piece).
- **Buys missing copies:** once an hour in your home town, at the tailor, gunsmith and general store, within your
  limits.
- **Says when 3 are ready:** in the log, on the Items tab, and with the `upgrades` command.
- **Buys missing copies on the market (2.4.0):** what the shops don't sell, at up to $1,000 a piece, cheapest first.
  If none is offered, it puts up a buy order at your home market.
- **Upgrades by itself, for dollars only (2.4.0).** When 3 copies of one level are in the bag, it upgrades the piece
  itself when all of these hold:
  - the estimated price is at most $2,000;
  - you carry at least twice the estimate in cash, so the game takes dollars;
  - the day's upgrade limit has room.

  It learns the price from one upgrade you do by hand: until then it says "ready" and waits. It upgrades one piece at
  a time. A minute after each upgrade it checks your nuggets: if they ever went down, automatic upgrades stop for good,
  and the log says so in red. A worn copy doesn't count: take it off, or it waits for a third copy in the bag.

## Duels

![Duels tab](https://raw.githubusercontent.com/opsecfreak/tw-autofarm/main/docs/img/duels.png)

Pick how much risk you accept:

| Risk | Win chance needed | Walk | Checks | A day (player / NPC) | Pause after a loss |
|---|---|---|---|---|---|
| Off | no duels started | | | | |
| Safe | 80% | 10 min | every 10 min | 3 / 5 | 12 h |
| Balanced | 65% | 10 min | every 10 min | 6 / 10 | 6 h |
| Bold | 50% | 10 min | every 10 min | 10 / 20 | 2 h |
| Hunt | 70% (you set it) | 3 min (you set it) | every 3 min | 30 / 20 | 1 h |

- **The odds learn:** the win chance starts from the duel-level gap and the opponent's class, then follows your own
  results.
- **Tactical picks:** won cash and bounties count toward a duel's value. A player who beat you is left alone for a
  week, and one you beat counts as easier.
- **Duel buffs:** optional, at most one every 3 hours.
- **Always:** cash banked first (player duels only with $100 or less on you), HP 80%+, and never your own town or
  alliance.
- **Check opponents now** lists who is in range, how far away they are, and your chance against each.

## Skill points

![Skills tab](https://raw.githubusercontent.com/opsecfreak/tw-autofarm/main/docs/img/skills.png)

- **Spends new points by itself:** each level gives 1 attribute point and 3 skill points.
- **Builds:**
  - **Balanced** (default): 40% duel skills, 40% the skills of your best XP jobs, 20% health, toughness and reflex;
  - **Jobs & quests first**: job, quest and crafting skills, health, riding; duels after;
  - **duel**, **XP jobs** or **construction**: pick one yourself.
- **Health and quest jobs (2.5.0):** in the balanced and jobs builds, 30 % of every batch goes to Health. A job a
  quest needs that you can't do yet counts double, and gets half of the rest towards it when it's too far to open in
  one go. It's first tried in your best clothes for it. The shaman never lowers Health.
- **Points by goals (2.3.0):** in the balanced and jobs builds, each new point goes to the skill furthest below its
  share of the build.
  - A skill counts as your own points plus half of what clothes, sets and buffs add. A skill your gear already lifts
    far over its share (riding on a good horse) gets nothing until the others catch up.
  - No skill takes more than 60% of a batch.
  - Attribute points go the same way.
- **With and without gear:** Skills tab → **Where new points go** lists each skill with your points, what gear adds,
  its share and how far below it is. The `skills` command says the same in text.
- **Opens jobs:** a few points go first where they open a job a quest needs.
- **Shaman plan:** the tab works out which points sit in skills nothing uses and where they'd help. You move them at
  the in-game shaman yourself, and the bot spends the freed points. A shift the bot plans by itself never holds up
  work (2.5.1).

## Crafting and the market

![Items tab](https://raw.githubusercontent.com/opsecfreak/tw-autofarm/main/docs/img/items.png)

- **Crafting** (off by default; switch it on in the Items tab):
  - crafts recipes that still raise your profession skill;
  - gathers their materials;
  - learns new recipes.

  Quest items your recipes make, and the 3 crafts of the daily order, are crafted even with this off.
- **Keep in stock:** products to keep farming during the XP grind.
- **Sell what nothing needs:** surplus products go to your home-town store or market. It keeps a few of each, and
  never sells quest items, recipe materials or your stock list. It also sells, since 2.4.0:
  - recipes of other professions, and copies of recipes you know;
  - a second copy of a set piece that can't be upgraded.
- **Market:** buys quest items within your daily limit, and lists surplus for more than the store pays. Since 2.4.0
  every listing is an auction: bids start at the shop value + $10, it runs 5 days (Items tab), and it's open to
  everyone, with your price as the buy-now price.
- **To sell a full bag yourself** (filters, prices, town members or everyone), use the [[Market Helper]] add-on.
- **Craft for profit** (off by default): crafts products worth more than their ingredients.

## Advisor, report and log

![Status tab](https://raw.githubusercontent.com/opsecfreak/tw-autofarm/main/docs/img/status.png)

- **Status:** what it's doing now and plans next; level progress, energy, HP, cash and the queue.
  - **Going away?** tells it how long you'll be gone, so it uses the time for far quests and trips.
  - **Preview next** shows the next step without doing it.
- **Commands** (Status tab): type `status`, `quests`, `log 20`, `places` or `set duelrisk safe` and press Run; `help`
  lists them all.

![Status tab → Commands](https://raw.githubusercontent.com/opsecfreak/tw-autofarm/main/docs/img/commands.png)

- **Places your quests ask for** (Status tab): places like "Go to Ghost town" the game doesn't locate. Pick the
  minimap spot once, or walk there once yourself, and it remembers.

![Status tab → Places your quests ask for](https://raw.githubusercontent.com/opsecfreak/tw-autofarm/main/docs/img/places.png)

![Advisor tab](https://raw.githubusercontent.com/opsecfreak/tw-autofarm/main/docs/img/advisor.png)

- **Advisor:** what's worth your energy right now (XP grind, quest work, duels, construction), compared per energy
  point. It also shows what really happened: XP an hour, XP per energy point per job, and duel results.
- **Report:** everything since you left: levels, XP, money earned and banked, quests, jobs, items found, crafted and
  sold, sleep and skill points. **Copy report** puts it on your clipboard.
- **Log:** every action with its time. **Copy log**, and **Copy diagnostics** after pressing **Diagnostics** on the Status tab, are what to send when asking for help.

![Report tab](https://raw.githubusercontent.com/opsecfreak/tw-autofarm/main/docs/img/report.png)

## Long-run safety nets

- **One tab only:** a second game tab waits instead of fighting over your queue.
- **Reloads when stuck:** if nothing happens for a while, or after repeated errors, the page reloads and it carries on.
- **Your own tasks first:** while tasks you queued are in the queue, it adds and cancels nothing.
- **Dry run:** plans and logs everything but queues nothing.

## Optional: a helper character

![Trades tab](https://raw.githubusercontent.com/opsecfreak/tw-autofarm/main/docs/img/trades.png)

If you play a second character in the same town, your main character can post buy orders at your home market for
items it needs. The helper fills them, and the main character picks them up next time it's home. Switch it on in
**Items** → **Items from your helper**. Filling the orders on the helper's side isn't part of this script.
