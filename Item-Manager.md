# Item Manager

**TW Item Manager is a separate script, not an AutoFarm edition.** It sorts your bag into what you still need and what
can go, lists the spare items at your home-town market **for town members only**, and puts on the best gear you own.
It runs alone or next to any TW AutoFarm edition.

**[➜ Install TW Item Manager](https://raw.githubusercontent.com/opsecfreak/tw-autofarm/item-manager/tw-item-manager.user.js)** ·
full guide: [ITEM-MANAGER.md](https://github.com/opsecfreak/tw-autofarm/blob/item-manager/ITEM-MANAGER.md) on the
[`item-manager` branch](https://github.com/opsecfreak/tw-autofarm/tree/item-manager)

## How it differs from TW AutoFarm

| | TW AutoFarm (normal, helper or telegram edition) | TW Item Manager |
|---|---|---|
| What it does | Plays your character: quests, jobs, sleep, bank, duels | Sorts your bag, sells spare items to your town, best gear |
| Button in the game | brown **AutoFarm** | green **Items** |
| In Tampermonkey | "TW AutoFarm": the editions replace each other | "TW Item Manager": a second script next to it |
| Updates from | `main`, `helper` or `telegram` | `item-manager` |
| Needs the other? | No | No |

Install one AutoFarm edition, and the Item Manager if you want it. Installing the Item Manager never replaces AutoFarm.

> **Selling a full bag yourself?** The newer [[Market Helper]] add-on sorts the bag the same way. You pick what goes,
> with filters, and it sells everything in one go, for everyone or town members. It also handles auctions and buying.
> The Item Manager still puts on your best gear. If you run both, the Market Helper's Sell tab can turn the Item
> Manager's automatic listing off. See [[Add-on Scripts]].

> **Your account, your call.** The West's rules may not allow scripts that act for you, and this one isn't approved by
> InnoGames. You use it at your own risk.

## Install

1. Tampermonkey, the same as for AutoFarm: [[Installation]], steps 1 and 2.
2. Open the install link above and press **Install**.
3. Reload the game, in one tab. A green **Items** button appears at the top left.

## First steps

1. **Teach it "town members only", once per character.** The game doesn't publish the number its market sends for
   "town members", so **nothing is listed until the script knows it**.
   - Items → Offload → **Teach it**.
   - In the game's market, sell any one cheap item and set who may buy it to **town members**.
   - The panel asks whether that listing was town members only. Press **Yes**.
   - Check in the market that its first listing really says town members.
2. **AutoFarm sells too?** The Offload tab says so: see [Next to TW AutoFarm](#next-to-tw-autofarm).
3. **Look over "Can go" within a day.** Each line says why the item can go. Press **Keep** on anything you want to hold
   on to.

![The Offload tab](https://raw.githubusercontent.com/opsecfreak/tw-autofarm/item-manager/docs/img/item-manager-offload-town.png)

## What it keeps and what it sells

| Never offered | Can go |
|---|---|
| Anything an open quest asks for (to hand in or to wear) | Products nothing needs, above the 3 it keeps of each |
| Ingredients of every recipe of your profession, learned or not | Products above what your quests need |
| What you wear, and AutoFarm's normal clothes and presets | Extra copies of clothes you wear |
| Your best set for every job, both duel styles, construction, adventure and travel (the game's own best-items calculator) | Extra copies of a piece one of those sets uses (one is kept) |
| Set pieces, for the set bonus (an option can change this) | Pieces you levelled out of: no set of yours uses them, and what you wear in that slot is the same level or higher |
| Food, buffs, boxes, premium items, nuggets, bonds, tickets | Recipes for another profession |
| Anything above your level, and anything that can't be sold | |
| **Everything, while the quest log or recipes couldn't be read** | |

**Why it's careful.** It follows rules built from what the game tells it. It can't know about quests you haven't opened
yet, items you collect for their own sake, or what town members would pay. So:
- every item waits **24 hours** on the list before it goes up;
- **Keep** takes anything off for good;
- set pieces, and unused clothes as new as what you wear, stay unless you tick those options.

## Selling to your town

| | |
|---|---|
| Who may buy | **Town members only** (the value you taught it) |
| Where | Your home-town market, only while you're in town |
| How fast | One item per check, 8 listings a day at most |
| Price | Halfway between what the store pays you and what it charges: town members pay less than at the store, you get more than the store gives |
| Listing length | 3 days; money and unsold items are picked up when you're in town |
| Not sold | Listed once more, then sold to the store (Settings: "Not sold after this many listings", 0 = keep listing) |

All of these are in the panel's Settings tab.

## Gear

![The Gear tab](https://raw.githubusercontent.com/opsecfreak/tw-autofarm/item-manager/docs/img/item-manager-gear.png)

- The Gear tab shows the best gear you own for a duel, construction, travel or any job, next to what you wear.
- **Wear it** puts the changes on. Clothes a quest wants worn stay on.
- **While nothing is queued** (optional): a set goes on whenever your queue is empty, for example the duel set to
  defend you while you're idle.

## Next to TW AutoFarm

The two never get in each other's way:

- **Separate:** each has its own button, panel, settings and storage. The Item Manager changes AutoFarm's settings only
  when you press its one hand-over button (below).
- **It respects AutoFarm's choices:** it reads AutoFarm's kept items, stock list, remembered quest items, normal
  clothes and presets, and never offers them.
- **Selling:** AutoFarm also sells spare gear and products, and it lists for everyone. When it does, the Offload tab
  says so and offers **Let the Item Manager do the selling**. That button switches off AutoFarm's spare-gear selling,
  products on the market and products to the store. You can switch them back on AutoFarm's Items tab.
- **Clothes:** the "while nothing is queued" set never goes on while AutoFarm runs, because AutoFarm dresses for every
  job and duel itself.
- **Market deals:** AutoFarm's Market deals only buy offers priced under what the store pays. The Item Manager's prices
  are above that, so no AutoFarm in your town buys your listings to resell them.

## Not checked in the real game yet

- the "town members only" number (it's taught from your own listing, so check the first automatic one);
- telling sold from unsold (by whether the items came back after the listing ran out);
- selling clothes and weapons to the tailor and gunsmith;
- how long the best-set check over every job takes, once an hour.

Problems: open an [issue](https://github.com/opsecfreak/tw-autofarm/issues) with the Item Manager's **Log** tab and a
screenshot of the Offload tab.
