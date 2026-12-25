# Which script do I need?

TW AutoFarm comes in **three editions**. Each one lives on its own branch of the repository and updates from that
branch. **Install one edition per character.** They replace each other and keep your settings, so you can switch
any time.

| You play | Install | Branch | Guide |
|---|---|---|---|
| **One character** | [Normal edition](https://raw.githubusercontent.com/opsecfreak/tw-autofarm/main/tw-autofarm.user.js) ([release](https://github.com/opsecfreak/tw-autofarm/releases/latest)) | [`main`](https://github.com/opsecfreak/tw-autofarm) | [[Installation]], [[Getting Started]], [[Command Card]] |
| **A main character and a helper** in the same town | [Helper edition](https://raw.githubusercontent.com/opsecfreak/tw-autofarm/helper/tw-autofarm.user.js) on both | [`helper`](https://github.com/opsecfreak/tw-autofarm/tree/helper) | [[Main and Helper Characters]] |
| **A main character and helpers you command by telegram** | [Telegram edition](https://raw.githubusercontent.com/opsecfreak/tw-autofarm/telegram/tw-autofarm.user.js) on every character | [`telegram`](https://github.com/opsecfreak/tw-autofarm/tree/telegram) | [[Telegram Commands]] |

> **The helper and telegram editions are for more than one account.** The West's terms allow one account per player
> per world (art. 5.4), and a second account of your own in the same world can get both banned. Automation is against
> the terms too (art. 11.1). You use them at your own risk.

## What each edition adds

Each edition contains everything in the one above it.

| | Normal | Helper | Telegram |
|---|:---:|:---:|:---:|
| Quests, XP grind, money, banking, sleep, clothes, duels, crafting, reports | ✓ | ✓ | ✓ |
| Main asks the helper for quest items (buy orders at the home market) | ✓ | ✓ | ✓ |
| The helper fills those orders and farms what was ordered, by itself | | ✓ | ✓ |
| The helper sends its bank money to the main (optional, off by default) | | ✓ | ✓ |
| Trades tab → **Main and helper**: say which character is which | | ✓ | ✓ |
| Commands from the main to its helpers by in-game telegram, answers in the same telegram | | | ✓ |
| Daily report telegram from each helper | | | ✓ |
| `work <job>` and `sell <item>` commands | | | ✓ |

## How to tell which one you have

The panel's title bar shows the version:

| Title bar | Edition |
|---|---|
| `TW AutoFarm 2.5.0` | Normal |
| `TW AutoFarm 2.5.0 helper` | Helper |
| `TW AutoFarm 2.5.0 telegram` | Telegram |

## Switching

1. Open the install link of the edition you want.
2. Press **Install**. Tampermonkey may call it an update or a downgrade; either is fine.
3. Reload the game.

Your settings, log and report stay. From then on, updates come from that edition's branch.

> Two editions at once would run twice in the same game tab. If the Tampermonkey Dashboard lists **TW AutoFarm**
> more than once, delete all but one.

## Add-on scripts: TW Market Helper and TW Item Manager

| Script | What it does | Install | Branch | Guide |
|---|---|---|---|---|
| **TW Market Helper** | Sells what you don't need in one go (filters, prices, market or shop). Last-second bids up to your cap, buy-now under your limits, prices, outbid telegrams. | [Market Helper](https://raw.githubusercontent.com/opsecfreak/tw-autofarm/main/addons/tw-market-helper.user.js) | `main` (`addons/`) | [[Market Helper]] |
| **TW Item Manager** | Sorts your bag into what you still need and what can go, lists spare items at your home-town market for town members, and puts on your best gear | [Item Manager](https://raw.githubusercontent.com/opsecfreak/tw-autofarm/item-manager/tw-item-manager.user.js) | [`item-manager`](https://github.com/opsecfreak/tw-autofarm/tree/item-manager) | [[Item Manager]] |

They aren't AutoFarm editions. Each one shows up in Tampermonkey as its own script, with its own button in the game:
the red **Market** button for the Market Helper, the green **Items** button for the Item Manager. Each runs alone or
next to any AutoFarm edition, and installing one never replaces AutoFarm. See [[Add-on Scripts]] for which to use.

## Questions

| Question | Answer |
|---|---|
| I play one character. Do I need the other editions? | No. Use the normal edition. |
| Can the main and the helper use different editions? | Use the same one on both. A helper needs the helper or telegram edition to fill orders, and the telegram edition to take commands. |
| Do I need the add-ons? | No. They're optional and work with or without AutoFarm. To sell, the Market Helper. For gear, the Item Manager. |
| Do the editions share settings? | Yes. Settings belong to the character and world in your browser, not to the edition. |
| Which one gets fixes first? | The normal edition. The helper and telegram branches take its changes soon after. |
