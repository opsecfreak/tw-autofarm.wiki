# Main and helper characters

For players who run a **main character** and a **helper character** in the same town, there's a separate
**helper edition** on the [`helper` branch](https://github.com/opsecfreak/tw-autofarm/tree/helper). In it, the
helper fills the main's buy orders at the home-town market by itself. It can also send its bank money to the main
character.

> **Read this first. The West's terms forbid a second account of your own in the same world.**
> [General Terms and Conditions](https://legal.innogames.com/west/en_DK/agb), art. 5.4: one account per game world,
> and multi-accounts can be punished with an immediate ban. If both characters are yours and in the same world, both
> accounts can be banned. Automation is against the terms too (art. 11.1).
>
> The game's rules do allow **two different players** to trade and use the bank transfer with each other, even on a
> shared connection, as long as they never duel each other or put bounties on each other
> ([The West support](https://support.innogames.com/kb/TheWest/en_DK/886)). You use this at your own risk.

**[➜ Install the helper edition](https://raw.githubusercontent.com/opsecfreak/tw-autofarm/helper/tw-autofarm.user.js)**
on both characters. It replaces the normal edition and keeps your settings. Updates come from the `helper` branch.

## What it does

| | Main character | Helper character |
|---|---|---|
| Orders | Posts buy orders at the home market for quest items that are slow to farm or that no job gives | Reads them every 10 minutes in town, by the main's player id |
| Farming | | Farms what the main ordered (stock list) |
| Delivery | Picks the items up at home | Sells into exactly those orders; its own quests keep what they need |
| Money | Receives bank transfers | Optional, off by default: sends its bank money above $300 to the main |

## Set it up

Trades tab → **Main and helper** on each character:

| On the main character | On the helper character |
|---|---|
| This character is: **the main character** | This character is: **the helper** |
| Type the helper's name, tick **Ask the helper for items** | Type the main's **name** and **player id** (the main's box shows both) |
| | Optional: tick **Send bank money to it** |

Then pick the **same daily meeting hour** on both (Trades tab). Each character plays in its own browser or browser
profile, in one tab.

![Main and helper on the helper character](https://raw.githubusercontent.com/opsecfreak/tw-autofarm/helper/docs/img/helper-role-helper.png)

The full guide, with every setting and log line, is
**[HELPER.md](https://github.com/opsecfreak/tw-autofarm/blob/helper/HELPER.md)**.

## Commands by telegram

The [[Telegram Commands|telegram edition]] includes everything on this page, plus commands from the main to its
helpers and their reports by in-game telegram. See [[Which Script Do I Need]].

## Back to the normal edition

Install from the [normal link](https://raw.githubusercontent.com/opsecfreak/tw-autofarm/main/tw-autofarm.user.js). It
replaces the helper edition and keeps your settings.
