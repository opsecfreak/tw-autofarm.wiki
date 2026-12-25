# Troubleshooting and FAQ

## Something's wrong

| Problem | Fix |
|---|---|
| No **AutoFarm** button | 1. Tampermonkey icon: is **TW AutoFarm** listed and switched on? 2. Chrome, Edge or Brave: is **Allow User Scripts** on (see [[Installation]])? 3. Reload the game page. |
| "Another game tab is running AutoFarm: this tab waits" | Close the other game tab. This tab takes over within a minute. |
| The panel is off the screen | Zoom the browser out (Ctrl and −) until you see it, drag its title bar back, then zoom in again (Ctrl and 0). |
| It stopped doing anything | Read the top line of the **Status** tab and the end of the **Log**. Most often it's out of energy and asleep, or waiting for your own tasks to finish. |
| It doesn't take new quests when it gets somewhere | Your quest log is probably full (30 of 30): the game refuses new quests then, and the log says so. Drop quests that can't be finished: Quests tab → **Drop**. |
| It builds the town instead of doing quests | Every open quest is waiting on something it can't do; the Quests tab says why for each. Building is the XP it falls back to. Pick unknown places once (Status tab), drop stuck quests, or get the missing items yourself. |
| It isn't banking | The log says why. The common reasons are in the table below. |
| "invalid session" in the log | You were logged out, or logged in somewhere else. Log in again in this tab. |
| A quest step says "Do this one yourself" | That step needs you (a fort battle, for example). The rest of the quest is still worked on. |
| Anything else | Open an [issue](https://github.com/opsecfreak/tw-autofarm/issues) with **Copy log** and diagnostics (Status tab → **Diagnostics**, then **Copy diagnostics**). |

### Why it isn't banking

| Log message | Means |
|---|---|
| "…but banking is switched off" | Switch **Bank at home** back on at the top of Settings. |
| "…not depositing: 'deposit when cash is at least' is $…" | Your cash is under that amount. |
| "Carrying $… but home is … away, over the … min limit" | Raise "…up to this walk (min)" in Settings → Money. |
| "Could not deposit: …" | The game refused (no bank in the town, for example). The game's reason follows. |

## FAQ

**Is it free?**
Yes. No payments, no accounts, no ads.

**Does it need my password?**
No. It runs inside the game tab you're already logged in to and never reads your password or cookies. See
[[Safety and Open Source]].

**Can I get banned?**
The West's rules may not allow automation, and no script can promise your account is safe. Weigh that yourself
before you use it.

**Will it mess up what I'm doing by hand?**
No. While tasks you queued yourself are in the queue, it adds and cancels nothing. **Stop** never cancels anything
either.

**Does it keep running with the panel closed?**
Yes. Closing the panel only hides it. The button shows `AutoFarm ●` while it runs.

**Does it run with the browser closed?**
No. It runs inside the game page, so the tab has to stay open. It keeps working in a background tab or a minimised
window, though the browser may slow it down a little there.

**Does it work on several characters?**
Yes. Settings are kept per character and world. Use one game tab per browser profile at a time.

**Will it spend my nuggets or bonds?**
Never. It never uses or spends nuggets, bonds, premium items or automation bonuses.

**How do I just try it?**
Turn on **Dry run** (Settings → Long runs and safety). It plans and logs everything but queues nothing.

**Where do my settings go when it updates?**
They stay. Updates replace the script only, not what's stored in your browser.

**It's walking a lot. Can I make it walk less?**
Lower "XP grind: longest walk to a job" (Settings → Queue, travel and XP backup), and raise "switch job only if better
by". Quest walks follow your quests; "Finish the area first" keeps them grouped.

**It sleeps too long.**
Lower the wake levels (Settings → Sleep and health), and keep **Use helpful items** on so energy items keep it going.

**It didn't duel anyone.**
Player duels need **Player duels** switched on, a risk level on the Duels tab, $100 or less on you and HP 80%+. The
**Check opponents now** button shows who's in range and your chance against each.

**A quest is stuck.**
Look the quest up on the **Quests** tab: it shows what each step still needs and the plan for it. Steps marked "Do this
one yourself" need you.

**Can I change the order of my quests?**
Yes: Settings → Quests → Order → **My order**, then move quests up and down with the arrows on the Quests tab.

**Does it update by itself? Can I stop that?**
Yes, about once a day. You can switch updates off and update by hand: see
[Safety and Open Source](Safety-and-Open-Source#staying-on-a-version-and-reviewing-updates).

**More tips?**
See [[Getting the Most Out of It]] and [[Settings Reference]].

**How do I report a bug?**
Open an [issue](https://github.com/opsecfreak/tw-autofarm/issues) with **Copy log** and diagnostics (Status tab → **Diagnostics**, then **Copy diagnostics**).
