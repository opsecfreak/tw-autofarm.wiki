# Market Helper

**TW Market Helper is an add-on: a separate script, not an AutoFarm edition.** It has three jobs:
- **Selling:** it sorts your bag into what you still need and what can go, and sells what you tick in one go.
- **Auctions:** it watches the auctions you bid on and bids again in the last seconds, never above your cap.
- **Buying and prices:** it buys under your buy-now limits, and keeps the prices items really sell for.

It runs alone or next to any TW AutoFarm edition.

**[➜ Install TW Market Helper](https://raw.githubusercontent.com/opsecfreak/tw-autofarm/main/addons/tw-market-helper.user.js)** ·
full guide with every screenshot: [MARKET-HELPER.md](https://github.com/opsecfreak/tw-autofarm/blob/main/docs/MARKET-HELPER.md) ·
[[Add-on Scripts]]

![The Sell tab](https://raw.githubusercontent.com/opsecfreak/tw-autofarm/main/docs/img/market/sell.png)

> **Your account, your call.** The West's rules may not allow scripts that act for you (art. 11.1), and this one
> isn't approved by InnoGames. You use it at your own risk. It spends and earns in-game dollars only and never uses
> nuggets. It sells nothing you didn't tick and confirm, and it bids nothing before you turn on live bidding.

## Install

1. Tampermonkey, and on Chrome, Edge or Brave **Allow User Scripts**: steps 1 and 2 of [[Installation]].
2. Open the [install link](https://raw.githubusercontent.com/opsecfreak/tw-autofarm/main/addons/tw-market-helper.user.js) and press **Install**.
3. Reload the game. Click the red **Market** button at the top left.

It updates by itself from the repository's `main` branch.

## Sell what you don't need

1. Open **Sell**. It reads your quest log, your profession's recipes and the game's best-items calculator (your best
   sets for every job, duels, construction and travel). Then it lists what can go, with the reason for each.
2. Press **Check market prices** once for prices from today's market.
3. Pick what goes. **Nothing is ticked until you tick it.**
   - Filters: **Clothes, Weapons, Horses, Products, Recipes, Potions/food/boxes, Set pieces**.
   - The search box takes a name or a reason.
   - **Tick**, **Qty 1** and the other buttons work on the rows the filter shows.
   - **Start with: 1 of each** makes every row start at quantity 1.
4. Set **How to list**: everyone or town members only, 1 to 7 days, and an auction (bids start at the shop value + $10,
   your price as buy-now) or buy-now only.
5. In your **home town**, press **Sell the N ticked now**. It shows the list and the totals and asks first.

![Filters](https://raw.githubusercontent.com/opsecfreak/tw-autofarm/main/docs/img/market/sell-filters.png)

| It offers | It never offers |
|---|---|
| Products no quest or recipe of yours needs (3 of each kept) | Anything a quest asks for |
| Recipes of another profession, recipes you already know | Ingredients of your profession's recipes |
| A second copy of a set piece, extra copies of what you wear | What you wear, pieces of your best sets |
| Clothes you've outgrown | Copies kept to upgrade a piece (AutoFarm's count, or 3) |
| Potions, food, buffs, boxes above 5 of each | Premium items, anything above your level |

**Town members only** needs one listing from you first. The game doesn't publish the number it uses, so the helper
reads it from a listing you make by hand ("Teach it" on the Sell tab).

**Next to AutoFarm**, the Sell tab says when AutoFarm sells by itself too. One button turns that off, so only one
script sells from your bag.

## Auctions: last-second bids up to your cap

![Auctions](https://raw.githubusercontent.com/opsecfreak/tw-autofarm/main/docs/img/market/auctions.png)

1. Your bids show up on the **Auctions** tab by themselves. Add others from **Browse**.
2. Type **your cap** on each one you want defended.
3. **Settings → Turn on live bidding…** It shows your caps and asks. Until then it's practice: the Log only says what
   it would bid.
4. Keep the game open in its own window when they end.

In the last 10 seconds, if someone else leads, it bids the offer + $5 or + 2%, never above your cap, from your bank
account (or cash, if you set that). It reads the auction every second then, and bids again if it's outbid. Won items
wait at the seller's market: walk there to pick them up, because picking up from a distance costs nuggets.

## Browse, Buy-now, Prices, News

| Tab | What it does |
|---|---|
| **Browse** | Search the market. Each offer shows its buy-now price, seller, walking time, shop prices, and what the item went for before. Watch it with a cap, or buy it (it asks). |
| **Buy-now** | "Item name, at most $X each": it buys listings within that limit every 2 minutes, within a daily cap |
| **Prices** | Shop values from the game's item list, plus every market price it saw. Copy the list and paste it into another browser. |
| **News** | The game's "You were outbid" telegrams, read for you: the new offer or the buy-now sale, and what came back to your bank and cash. Wins, losses and sales too. |

## More than one character?

> **The West's terms allow one account per player per world (art. 5.4), and a second account of your own in the same
> world can get both banned.** You use this at your own risk.

If you do play more than one, list them in **Settings → Your characters**, the same list on each. Then:
- they never bid against each other, and never on what one of them sells;
- the first one in the list snipes from 10 seconds, the others from 6.

Put each auction's cap on one character only.

## Questions

| Question | Answer |
|---|---|
| Does it need TW AutoFarm? | No. Next to AutoFarm, it keeps what AutoFarm keeps (kept items, stock list, upgrade copies). |
| Market Helper or Item Manager? | For selling, the Market Helper: you pick what goes. The Item Manager puts on your best gear and lists by itself for your town. See [[Add-on Scripts]]. |
| Can it spend nuggets? | No. The market takes dollars. It never picks up from another town, because that's the step that costs nuggets. |
| Where are my settings? | In your browser, per character and world, like AutoFarm's. |
| Something odd? | The **Log** tab says what it did and why. See the [troubleshooting table](https://github.com/opsecfreak/tw-autofarm/blob/main/docs/MARKET-HELPER.md#troubleshooting). |
