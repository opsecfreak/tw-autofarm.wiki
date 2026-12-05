# How it works

What happens on every check, in order, and the rules it plays by. Knowing this makes the log and the Status tab easy
to read.

## Where it runs

TW AutoFarm runs **inside your game tab**, as part of the page. It uses the game's own objects (`Character`,
`TaskQueue`, `JobList`, `Bag`, `Ajax`…) and sends the same requests the game's own buttons send, to the game server
you're logged in to. It has no server of its own. See [[Safety and Open Source]].

## Every check

About every 6 seconds (Settings → Long runs and safety → "Check every"), while you've pressed **Start**:

1. **Dresses** for the task that's about to start: the best clothes for the job, the duel set, or the fastest horse.
2. **Things that don't touch your queue,** done where you stand:
   - turns in finished saloon quests and picks up new ones in a town;
   - buys quest items on the shopping list, sells what nothing needs, then banks the rest (home town);
   - spends new skill points, collects the login bonus, opens bags and boxes, uses XP and money items, puts on quest
     clothes, crafts what it can;
   - an NPC duel in town, if you switched those on.
3. **Your own tasks:** with "Wait for my tasks" on, while a task you queued is in the queue it stops here and adds
   nothing until your tasks are done.
4. **Sleep or wake:** sleeps if energy or HP is too low; ends a sleep once rested.
5. **Fills the queue**, one task per free slot, picking the best next step:
   1. a walk home to bank, if you carry too much;
   2. a player duel, if you switched those on and the odds and safety rules allow;
   3. a quest stop: an item a quest needs, a job step, a turn-in, a quest giver to visit;
   4. otherwise the backup: the XP grind, town construction, or your chain of objectives.

Each decision is written in the **Log**, and the next steps are on the **Status** tab under **Plan**.

## How it picks a quest stop

- For each item a quest needs, it looks at every job you can do that drops it and compares the **expected items per
  energy point**, including the walk there.
- Steps that finish a quest go first, then the cheapest ones (Settings → Quests → Order).
- Stops near the current quest giver go first ("Finish the area first"). Walks longer than 5 minutes count double, so
  near work wins.
- On a long walk, it adds useful jobs that lie on the way.
- Items no job gives go on the **shopping list** (shops and market, within your limits).

## How it picks an XP job

- Every job you can do is scored by **XP per energy point**, with the walk from where the queue ends.
- It only switches to another job if it's at least 15% better, so it doesn't hop around.
- Town construction is chosen when it pays at least 60% of the best job.
- Run length: the one with the best XP per energy, unless you set one.

## Safety rules it never breaks

- It only ever **adds to the end** of your queue. It never cancels or moves a task you queued, and **Stop** cancels
  nothing.
- It never uses or spends nuggets, bonds, premium or VIP items, automation bonuses, tickets, reset items or
  character bonuses.
- It never spends more than your per-item and per-day limits.
- It never duels your town or alliance, and player duels only start with little cash on you and high HP.
- Only one game tab runs it at a time.

## When things go wrong

- **No reply from the game, or an error:** after several errors in a row (8), the page reloads and it carries on.
- **Nothing happening:** after 20 minutes with nothing done, the page reloads.
- **A job keeps failing:** it's skipped (blacklisted) for a while and another job is used. **Clear job blacklist**
  in Settings allows it again.
- **Logged out ("invalid session"):** it can't log you in. Log in again in that tab.
