# Tweaking settings

How to fine-tune the bot for your character: what to change when you see a particular behaviour, and how to tell
whether a change helped. For complete setups by goal, see [[Best Settings]]; for every option, [[Settings Reference]].

## How to tweak well

1. **Change one thing at a time.** Two changes at once and you won't know which one helped.
2. **Read the log first.** Most "why is it doing that?" questions are answered there in plain words ([[Using the Log
   and Report]]).
3. **Give it time.** Judge a change after a few hours, not a few minutes. Energy, sleep and walks even out over time.
4. **Measure.** Press **Start a new report** (Report tab) when you change something, and compare XP and money per
   hour afterwards. The [[HTML Reports]] viewer shows the rates for you.
5. **Undo freely.** Every setting can be changed back, and **Reset settings** restores all the defaults.

Settings save as you type and take effect on the next check (a few seconds). Nothing already queued is cancelled.

## "It's doing X, I want Y"

### Walking and jobs

| You see | Change | Where |
|---|---|---|
| It walks a lot between XP jobs | Lower **XP grind: longest walk to a job** (20 → 10–15) | Settings → Queue, travel and XP backup |
| It keeps switching between similar jobs | Raise **XP grind: switch job only if better by** (15 → 25) | Settings → Queue, travel and XP backup |
| It walks far for quest items when near ones exist | Lower **Walks longer than this count double** (5 → 3) | Settings → Quests |
| It leaves a quest area too early / too late | Change **Finish the area first: the area is this walk** (30) | Settings → Quests |
| Long walks feel wasted | Raise **Jobs on the way: up to this many minutes per trip** (30 → 45) | Settings → Quests |
| It uses 10-minute runs where you'd like hour-long ones | **Run length for quest items** → 1 h | Settings → Quests |
| The XP farm picks short runs | **Run length** on the Farm tab | Farm tab |
| A job keeps failing and is skipped | **Clear job blacklist** | Settings → Long runs and safety |

### Energy, sleep and health

| You see | Change | Where |
|---|---|---|
| It sleeps too long | Lower **Otherwise wake at energy** (95 → 70–80) and **Wake at HP** (90 → 70) | Settings → Sleep and health |
| It wakes up and goes straight back to bed | Raise **Wake early for quest work at energy** (20 → 40) | Settings → Sleep and health |
| It gets knocked out on dangerous jobs | Raise **Low HP: under this HP check each job's danger** (30 → 50), lower **skip jobs more dangerous than** (15 → 10) | Settings → Sleep and health |
| It sleeps with energy items in the bag | Switch on **Out of energy: eat or drink an energy item before going to sleep** | Level up tab |
| Sleeping in another town would be cheaper or nearer | **Town id to sleep in** | Settings → Sleep and health |

### Money and banking

| You see | Change | Where |
|---|---|---|
| It carries too much cash around | Lower **Duel safety: walk home to bank at** (1,000 → 500) | Farm tab |
| It walks home to bank too often | Raise **Walk home to bank at** (5,000) or the duel-safety amount | Settings → Money / Farm tab |
| You want pocket money for shopping | Raise **Keep this much cash** | Settings → Money |
| It won't buy a quest item | Raise **Market and shops: at most this per item** (300) or **…this much a day** (1,000) | Settings → Money |
| It sells things you want to keep | Add them to **Keep in stock**, or raise **Selling: keep this many of each** (3) | Items tab / Settings → Money |
| You'd rather keep all deposits | **Of every deposit, this % to the town treasury** → 0 | Settings → Money |

### Duels

| You see | Change | Where |
|---|---|---|
| No duels at all | Switch on **Player duels** / **NPC duels**, pick a risk other than Off | Main switches / Duels tab |
| Too many losses | A safer risk level (Bold → Balanced → Safe) | Duels tab |
| Too few duels | A bolder risk, or raise **Player duels a day** | Duels tab / Settings → Duels |
| Duels wait for HP | Lower **Duels only with HP at least** (80 → 70), knowing losses get likelier | Settings → Duels |
| Duels never start because of cash | Lower the duel-safety banking amount so it banks sooner | Farm tab |

### Quests

| You see | Change | Where |
|---|---|---|
| It picks the "wrong" quest first | **Order** → **My order**, then arrange quests with the arrows | Settings → Quests / Quests tab |
| Quests with a reward choice wait for you | Switch on **Pick first reward** (or off, to choose yourself) | Main switches |
| Repeatable quests clog the log | Switch off **Also pick up repeatable quests** | Settings → Quests |
| It never goes to the far quest places | Use **Going away?** before leaving, or set the far-trip spots | Status tab |

### Clothes

| You see | Change | Where |
|---|---|---|
| It changes back into the wrong clothes | Put on your normal set, press **Save what I am wearing now** | Items tab |
| You'd rather dress yourself | Switch off **Best clothes per job** | Main switches |
| It rides a slow animal on walks | Switch on **Fast horse for walks** | Main switches |

### Long runs

| You see | Change | Where |
|---|---|---|
| The page sometimes freezes overnight | Lower **Reload the page if nothing happens** (20 → 10–15), set **Also reload every** 6 h | Settings → Long runs and safety |
| It uses too much of your computer | Raise **Check every (seconds)** (6 → 10) | Settings → Long runs and safety |

## Checking a tweak worked

- **Report tab:** XP gained, money earned, job runs, sleep time. Start a new report when you change something.
- **Advisor tab:** XP per energy point for each job you actually ran, and duel results.
- **Status tab:** the plan for the next steps, right after the change.
- **Log tab:** the decisions themselves.
- **[[HTML Reports]]:** paste two reports and compare the per-hour numbers.

## Things not to tweak

- **Wait for my tasks:** leave it on unless you never queue anything yourself.
- **Check every (seconds):** below 6 gains nothing (the game doesn't change that fast).
- **Reload after this many errors:** the default (8) already recovers from server hiccups.
