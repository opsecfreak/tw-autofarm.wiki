# Add-on scripts

Separate Tampermonkey scripts for TW AutoFarm players. Each one:
- has its own button in the game and its own entry in Tampermonkey;
- runs next to any AutoFarm edition, or on its own;
- never replaces AutoFarm, and none of them needs it.

| Add-on | What it does | Button | Install | Page |
|---|---|---|---|---|
| **TW Market Helper** | Sells what you don't need in one go (filters, prices, market or shop). Last-second bids up to your cap, buy-now under your limits, prices, outbid telegrams. | red **Market** | [Install](https://raw.githubusercontent.com/opsecfreak/tw-autofarm/main/addons/tw-market-helper.user.js) | [[Market Helper]] |
| **TW Item Manager** | Lists spare items for town members by itself, and puts on your best gear | green **Items** | [Install](https://raw.githubusercontent.com/opsecfreak/tw-autofarm/item-manager/tw-item-manager.user.js) | [[Item Manager]] |

![The Market Helper's Sell tab](https://raw.githubusercontent.com/opsecfreak/tw-autofarm/main/docs/img/market/sell-filters.png)

## Which one do I want?

| You want to | Use |
|---|---|
| Sell a full bag at once, choosing what goes (clothes only, potions only…) | Market Helper → Sell |
| Win auctions without sitting there at the end | Market Helper → Auctions |
| Buy items when they're listed under your price | Market Helper → Buy-now |
| Know what an item really sells for | Market Helper → Prices and Browse |
| Put on your best set for a job, duels or travel | Item Manager → Gear |
| Have spare items listed for your town by themselves, after a day to look them over | Item Manager → Offload |

Both can run at once. The Market Helper's Sell tab has a button that turns the Item Manager's (and AutoFarm's)
automatic selling off, so only one of them sells from your bag.

## Where they live

| Add-on | File | Updates from |
|---|---|---|
| TW Market Helper | [`addons/tw-market-helper.user.js`](https://github.com/opsecfreak/tw-autofarm/blob/main/addons/tw-market-helper.user.js) | `main` |
| TW Item Manager | [`tw-item-manager.user.js`](https://github.com/opsecfreak/tw-autofarm/blob/item-manager/tw-item-manager.user.js) | `item-manager` |

All add-ons are listed in [addons/README.md](https://github.com/opsecfreak/tw-autofarm/blob/main/addons/README.md).

> The game's rules may not allow scripts that act for you, and these aren't approved by InnoGames. You use them at
> your own risk.
