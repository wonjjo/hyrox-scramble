# Hyrox Training

A small platform of Hyrox training tools, run on one touchscreen or iPad. It's hosted on GitHub Pages at **`https://wonjjo.github.io/hyrox-training/`** and has no backend.

- **Hyrox Scramble** (this document): a team event where 2–8 athletes share the blocks of one or more Hyrox, with one team clock.
- **Hyrox Shuffle**: the same team event, but each athlete is dealt an equal share of the work at random and sees only their next block (see **Hyrox Shuffle** below). It has its own Home card, setup page and Records category.
- **Hyrox Sim**: singles workouts and **doubles teams**, each with its own clock, up to 6 on the board at once (see **Hyrox Sim** below; it was called **Hyrox Timer** until Dec 14, 2026). Individual and doubles workouts each have their own Event Data category; see `hyrox-platform-timer-spec.md` in the project.

All tools share Home and **Event Data** (called Records until Dec 15, 2026).

## The event

- A team of **2–8 athletes** completes a set number of HYROX races together. The default is **4 athletes and 2 Hyrox**, which is **86 activity blocks**.
- The Hyrox count can be set from **0.5× to 8×** in steps of 0.5.
- Athletes work in parallel. Each one finishes a block, then moves to any other block.
- **Team time** runs from Start until the last block is complete. The goal is the lowest team time.

One Hyrox is **43 blocks**. Each block type scales with the Hyrox count:

| Block | Volume per block | Per Hyrox | Default (2×) | Example (2.5×) |
|---|---|---|---|---|
| Run | 1 km | 8 | 16 | 20 |
| SkiErg | 250 m | 4 | 8 | 10 |
| Sled Push | 1 length | 4 | 8 | 10 |
| Sled Pull | 1 length | 4 | 8 | 10 |
| Burpee Broad Jump | 1 length | 4 | 8 | 10 |
| RowErg | 250 m | 4 | 8 | 10 |
| Farmers Carry | 1 lap | 5 | 10 | 13* |
| Sandbag Lunges | 1 length | 5 | 10 | 13* |
| Wall Balls | 20 reps | 5 | 10 | 13* |
| **Total** | | **43** | **86** | **109** |

\* At odd half-Hyrox counts (0.5×, 1.5×, 2.5×, …), these three come to half a block, so each is **rounded up** to a whole block. The setup screen says when this happens.

Equipment: 1 sled, 2 SkiErgs, 2 rowers, 2 wall ball targets. The app doesn't track equipment.

## How the app works

**Home** ("Hyrox Training") is the start page and picks the tool. It opens every time, except when a Scramble event is running; then the app goes straight back to the event screen. Three cards sit side by side in landscape (each with a thin colored top edge: Scramble orange, Shuffle purple, Sim teal); in portrait they stack, with each card's Event Data to the right. There is no separate Records card: each event card ends with its own **Event Data** section.
- **Hyrox Scramble and Hyrox Shuffle cards:**
  - Next event: the setup (athletes, Hyrox, division, blocks) and names entered so far, with **Open event screen** and **Setup & names**. **Add** (save) or **Cancel** in setup goes to that event's screen, ready to Start (or back to the running event). After a finished event it goes Home instead, where **Start a new event…** is. Shuffle also shows whether the deal is ready (and each share) and the passes.
  - While an event is running: **In progress**, with Back to the event and Edit names.
  - After a finished event: **Last event** with its team time, View results and Download CSV. **Start a new event…** clears it from the device after a confirmation.
- **Hyrox Sim card:** who's running (one line each, with a live clock and the workout), who's finished and who's waiting, plus **Open Sim** and **+ Add athletes** (opens Sim with the Add athletes window).
- **Event Data section** on each card: two small blocks and a button that opens the Event Data page straight to that event's category.
  - Scramble and Shuffle: **Events** (finished count and best solo-equivalent) and **Latest** (team time, date, athletes, Hyrox). Buttons **Scramble data ›** and **Shuffle data ›**.
  - Sim: **Singles** and **Doubles** (finished count and best projected full Hyrox). Button **Sim data ›**, which opens Sim · singles.
  - **n not uploaded** appears on the button when finished events or workouts on this device aren't in `records/` yet. On Sim data it opens the Workouts list filtered to them.
- Home is also in the ••• menu, and it's the back button from Event Data and from a finished event's results.

**Setup** (Home → Event setup & names, or ••• menu)
- Opens as a **sheet over the event board** (over Home after a finished event, since that's where Save and Cancel go), like Sim's Add athletes. The board shows faintly behind it and its clock keeps running mid-event. The sheet scrolls on its own, and a bar pinned to its bottom keeps **Cancel** and **Save** in view, with a summary (athletes · Hyrox · division · blocks, and "Re-deal before saving" for a Shuffle whose deal is out of date). The scroll position stays put as settings change.
- Choose the number of **athletes** (2–8), **Hyrox** (0.5×–8×) and **division** (**Open** or **Pro**, default Open) from the drop-downs. The screen shows the total blocks, the blocks of each type with what one block is (for example, "1 km per block"), and the Hyrox per athlete. The event screen shows only the block names, to keep it clean.
- Enter a name for each athlete. Names are **optional**: blank ones stay "Athlete 1", "Athlete 2" and so on, and can be filled in any time, even mid-event. Settings and names are saved on the device.
- The athlete count, Hyrox and division are **locked once an event starts**, so they always match the event's log. Names can still be edited. To change the setup, reset the event first.

**Event screen** (best in landscape)
- **Start** starts the team clock.
- There are 9 rows, one per block type. Each row shows the number of blocks **left** in large type, so it can be read from across the gym, with "LEFT" directly under it. The done/total count (for example, `6/8 done`) appears in smaller type to the side. Finished rows turn green and show a ✓.
- The area behind each workout name works as a **progress bar**. A colored fill grows from left to right as blocks are done, over a faint gray track. Its color shifts from orange (just started) through yellow to green (nearly done), so the status of every row can be read at a glance from across the gym.
- **Athlete headers** sit above the button columns, as on Sim: each athlete's name in a card with their color along the top, and their total blocks done. From 5 athletes up (and in portrait) the count goes under the name.
- Each row also has one button per athlete, in the athlete's color with **white lettering**: a large **count** of that athlete's blocks of this station, with their **name** in small capitals under it. A zero count is faded. Before **Start** the buttons are a darker tint of each athlete's color with white numbers (like Sim before an athlete starts), and they turn solid once the clock runs.
- Each athlete's buttons have their own color, in the order the names were entered: blue, orange, green, gold, pink, bright green, violet, red. With 5 or more athletes, the buttons and labels get a little smaller to fit.
- An athlete taps their button in a row when they **finish** a block of that type. Each tap is saved with a timestamp. If someone finishes several blocks before logging, they tap once for each block. See *Blocks logged together* below.
- A full row locks, so extra taps aren't logged.
- The clock stops automatically on the final block, and the app opens Results.
- The header has large **Undo** and **Redo** buttons, set apart from the **•••** menu. The menu has View results, Event setup & names, Download CSV log and Reset event.
- When pressed, a button flashes white and shows a large **+1** (or **+2**, **+3**… when that athlete has tapped several blocks in a row, each tap less than 15 seconds after the one before), then fades back to the updated count and name with the color, over about 1 second. **Undo** flashes `−1` and **Redo** `+1` on the button they change.
- There is no line under the clock (removed Dec 15, 2026): the counts on the buttons and in the headers confirm each tap.

**Safeguards**
- **Undo** removes the most recent tap. You can press it several times to step further back. If the final block is undone, the clock starts again.
- **Redo** puts undone taps back with their original timestamps, so an extra Undo is easy to fix. Redo is cleared as soon as anyone makes a new tap.
- **Crash-safe:** every tap is saved right away. Reloading or reopening the page brings back the clock and the log.
- **Screen stays awake** while the event runs, on devices that support it (iPadOS 16.4 and later).

## Timing rules

- **Split** is the time from an athlete's **previous tap on any row** to this tap. For an athlete's first block, it's the time from Start.
- Splits include moving to the station and resting, so the splits for each athlete add up to all of their time.
- **Team time** is the time from Start to the final tap.

### Blocks logged together
Sometimes an athlete finishes several blocks and logs them one after another. Each tap after the first is then only a second or two after the previous one, so its raw split is meaningless.

- Taps by the **same athlete** that are **less than 15 seconds apart** count as blocks logged together.
- The time from that athlete's tap before the group to the last tap in it is **divided evenly** across the blocks in the group.
- Every stat, chart and the CSV `split` column use this adjusted split. The CSV also has `raw_split` and `logged_together` (the group size) so you can check it.
- If the blocks in a group were different types, an even split is only an estimate for each type.

## Hyrox Shuffle

A separate team event with its own card on Home (next to Hyrox Scramble) and its own **Hyrox Shuffle setup** page. It used to be Scramble's **Blind Draw** mode. Scramble and Shuffle keep separate setups, names and events on the device, so one can be set up or even running while the other is too; each Home card shows its own status and buttons. A Blind Draw event or setup saved before the change moves to Shuffle automatically.

The team does the same blocks as in Scramble, but they are **dealt to the athletes at random, in equal shares of the estimated work time**. Each athlete's list stays hidden: only their current block shows, and **Done** reveals the next.

**Setup:** the same Athletes, Hyrox and Division dropdowns and name boxes as Scramble, plus a **The deal** section:
- **Passes per athlete** (dropdown): None, 1, 3, 5 or **Unlimited** (default).
- **Block times & weights** (collapsed section; tap to open; it shows "adjusted" when a time has been changed). One tile per block, in the same style as the block-count tiles:
  - **The block's time**, how long one block is expected to take, with large **−** / **+** buttons that change it by **5 s**. Changing one block's time doesn't touch any other block.
  - The default under it: each block's **median split across every finished Scramble and Shuffle event in Event Data** (one copy per event), so it shifts as more events are recorded; **est.** for a block with fewer than 4 results (estimated from the starting proportions, scaled to the measured blocks; with no records at all, a 5:00 run and the rest in proportion). Offline, the last medians worked out on the device are used. A changed block is marked **adjusted**.
  - **Its weight: the % of the work**, which is just that block type's share of the total time (time × number of blocks ÷ total).
  - **Total:** the estimated total work time and the time per athlete. **Reset to defaults** goes back to the medians.
  - Changing a time makes the current deal uneven: the Deal check turns amber, and **Save is disabled until you tap ↻ Re-deal**.
  - Before Dec 15, 2026 this was a fixed total of 200 work points per Hyrox; point changes saved in setup from then are dropped (back to the median times).
- **Deal check:** each athlete's **share of the work in %** (aiming for 100 ÷ athletes, for example 25% with 4) and their estimated time. **This is the deal that will be used.** Changing athletes or Hyrox deals again automatically; after changing a time you must **↻ Re-deal**, which can also be tapped any time to shuffle again. **View the deal…** (after a confirm, since it spoils the surprise) shows each athlete's block counts per station, block total and share, and their hidden list in draw order (passes during the event can change that order). Re-deal if someone saw their list. **Save** keeps it, and **Start** uses exactly that deal. Renaming keeps the deal. Each deal is used for one event; the next one gets a fresh deal.
- **How it deals:** blocks are spread at random, then moved and swapped between the heaviest and lightest lists until the estimated times match (usually within 0.02 percentage points of an equal share; 8 athletes at 1× can be a few tenths off, as there are few blocks each). Each list is then shuffled. Athletes may get different numbers of blocks, since a run takes far longer than a Farmers Carry lap.

**Board:**
- **Header:** Home, the title (athletes · Hyrox · blocks), the team clock, Undo / Redo, •••. Home is the same size as Undo / Redo. Before the start, **Start** sits in the center of the header; once started, the **clock** takes its place: the same size and font as Scramble's, centered (in portrait, Start and then the clock get their own centered row under the header). The header keeps the same height before and after the start. Team progress is shown in the station column, not the header.
- **Station column (left):** Run, Ski, Push, Pull, BBJ, Row, Carry, Lunge, WB, each with team done/total, a progress bar and ✓ when complete. Equipment notes ("1 of 2 in use", "sled in use · DavidB", "waiting · Mxue", amber when full). With 6 or more athletes it shows counts only. In portrait it becomes chips across the top.
- **Athlete cards:** 2×2 for 2–4 athletes (with 2 or 3 the cards keep the 4-athlete size rather than stretching tall; any empty spot in the grid shows a dashed outline, like Sim's empty columns, so the screen stays balanced), 3×2 for 5–6, 4×2 for 7–8 (2 columns in portrait, at least 2 rows). Each shows:
  - name, x of n blocks, % of their own work done and passes left;
  - the current block in a panel tinted with the station color, with an equipment badge;
  - **Pass** and **Done ✓** side by side, the same size;
  - the hidden-card count and their last split.
  - Before Start, cards show how many cards are dealt, face down, and that athlete's share of the work.
- **Card timer:** the bottom right of each card face shows the time on the current card, counted from when it was revealed (so it matches the split that's recorded, including after a Pass or Claim).
- **Done** logs the block and reveals the next card. The card timer holds the finished split in green (✓ 3:13) for about 2 seconds, then fades into the new card's running time; nothing covers the card. Pass, Claim, Undo and Redo show a short note there the same way.
- **Pass** puts the current block back into the athlete's own hidden list at a random later spot and draws the next one. It's disabled on the last card or when no passes are left.
- **Equipment** (1 sled shared by push and pull, 2 SkiErgs, 2 rowers, 2 wall ball targets): whoever drew a card needing it first holds it; later ones wait. When the equipment is taken, Pass turns amber and says why ("Pass · sled busy"). It updates on every tap. The app only knows taps, not where people stand.
- **All done:** a finished athlete's card shows **✓ All done** and, optionally, **Claim a hidden card** from any teammate with hidden cards (their hidden count and estimated time left are shown). A claim takes a random hidden card, never the one they're on, and it counts for the claimer.
- **Undo / Redo** cover Done, Pass and Claim, board-wide; the changed card shows "Undone" or "Redone".
- The team clock stops when every block is done, and the results open.

**Splits:** each block is timed from the moment its card was revealed (the athlete's previous Done, Pass or Claim, or Start) to Done. Time spent on a passed card, or waiting before a claim, isn't counted, and Scramble's back-to-back batching rule doesn't apply. This also applies when reading older Shuffle CSVs, since their passes and claims are in the log.

**Results:** the usual Scramble report, labelled **Hyrox Shuffle**, plus **the deal revealed**: for each athlete, the share of the work dealt and done (%), the block times used for the deal, passes, claims, and their blocks in the order done (⇠ marks a claimed block).

**CSV:** the Scramble columns with `event_type,hyrox-shuffle`, plus `bd_passes`, `bd_times_sec` (the block times used for the deal, in seconds; older files have `bd_points`, which still load and show as shares), one `bd_dealt` row per athlete (their dealt list), and one `bd_action` row per pass or claim (time, athlete, `pass` or `claim`, block, and who it was claimed from). The file name starts with `hyrox-shuffle`, for example `hyrox-shuffle-2026-12-14-1100-4ath-2x.csv`. Older files with `mode,blind-draw` (and `-blind` names) still load as Shuffle events.

## Hyrox Sim

Singles workouts (and doubles teams, below) on the same iPad. Each athlete has their own workout and their own clock, and athletes can start at different times.

**Add athletes** (header **+ Add athletes**, or **+ Add athletes** in an empty slot). One window adds either a single athlete or a doubles team: a **Singles | Doubles team** toggle sits at the top right. Switching keeps the workout and the first name, and carries the division over (for example Men's Pro ↔ Doubles Men's Pro; Mixed falls back to Men's Open). Edit workout has no toggle. The window has the same look as Event setup and reads top to bottom; the summary and **Cancel / Add** stay pinned at the bottom while it scrolls.
- **Name:** a large name box with the athlete's color dot, with suggestions from names used before.
- **Preset** (buttons, all visible, each showing what's in it): Full Hyrox (8 × 1 km, all stations 100%) · Half Hyrox (8 × 500 m, all 50%) · **Front 4** (4 × 1 km + SkiErg, Sled Push, Sled Pull, Burpee Broad Jump) · **Back 4** (4 × 1 km + RowErg, Farmers Carry, Sandbag Lunges, Wall Balls) · **Power 4** (4 × 1 km + Sled Push, Sled Pull, Sandbag Lunges, Wall Balls) · **Speed 4** (4 × 1 km + SkiErg, Burpee Broad Jump, RowErg, Farmers Carry), all stations at 100% · Runs only · Stations only · **Open ended** (see below). The old My last workout preset was replaced by Open ended. **Custom** is always shown last and can be tapped any time: it keeps the current settings as a starting point for your own. It also lights up by itself when anything below no longer matches a preset.
- **Open ended:** no targets. All 8 stations are on, their checkboxes greyed like the run Count (each at the % chosen; All stations sets them together), runs use the chosen distance, and nothing has a count or an order. On the board, each button counts up with **no target number** (`3`, not `3/4`), the header shows just the count and there's no NEXT. The workout **never finishes by itself**: it ends only with **Finish workout** in the athlete menu. The result is recorded as what was done (for example 3 runs + SkiErg, RowErg and 3 × Wall Balls is a Custom; exactly the Front 4 blocks is a Front 4). Event Data and the result page tag it **Open ended**, and the CSV adds `open_ended,yes`. Until it's finished, its result page and a downloaded CSV show what's been done so far.
- **Division** (buttons): Men's Open, Men's Pro, Women's Open or Women's Pro. Logged in the CSV only.
- Below a divider, the settings the preset fills in:
  - **Runs:** **Count** (0–16) and **Distance** (1 km, 800, 500, 400, 250 or 200 m) dropdowns.
  - **Stations:** one row per station, all the same height. A large check box turns it on or off ("not in workout" when off); a **%** dropdown sets its volume; **− / +** sets how many times it's in the workout (×1 to ×8), for example SkiErg ×2 and Wall Balls ×2 for a 4-station workout. Each repeat is its own segment and tap, and the board cell shows 0/2. **All stations** (dropdown on the heading) sets every station's %.
  - **Order** (dropdown on the heading): **Planned** or **Any order**.
    - Planned starts as the standard Hyrox order, with extra runs or stations spread evenly (8 runs + 4 stations = R R S R R S…), and repeats alternating (Ski, Wall, Ski, Wall). It's shown as a **vertical list** with rows the same size as the station rows: each has a drag handle (⠿), its number, color, name and amount, and **▲ / ▼** buttons. Drag a row up or down **by its ⠿ handle** (the rest of the row scrolls the window), or use the arrows. While dragging, the row lifts and follows your finger, the rows it passes slide out of the way and the numbers update, so you see the order it will drop into; near the top or bottom edge the window scrolls; the dropdown then shows **Planned (custom)**. Changing runs or stations resets the order.
    - **Any order** has no planned order and no NEXT highlight.
- A summary shows the segments, distance, stations and **Hyrox volume**, plus **Last time with this workout** (and best, when done more than once). It's taken from this athlete's finished workouts with exactly the same setup, in `records/` or kept on this device, so removing a test run from Event Data (**Remove from this device…**) removes it here too.
- **Add** puts the athlete on the board; their clock starts when you tap their **Start** button.

**Doubles team** (the **Doubles team** side of the Add athletes toggle), for pairs training together, for example for a Hyrox Doubles race:
- **Partner 1** and **Partner 2**, with name suggestions.
- The same presets (Open ended included), runs, stations, volume and order as singles.
- **Division:** Doubles Men's, Women's or Mixed × Open or Pro. Logged in the CSV only.
- A team is **one column with one clock**, labeled **DOUBLES** with both names. It counts as one of the 6 columns. Taps, NEXT, Undo/Redo, finishing, Reset timer and Rename (both partners) work as for an athlete.
- **Team time only:** one tap per segment, with no record of which partner did the work, since partners can share the work within a station.

**Board:**
- **Header:** **Home**, the title, then **+ Add athletes**, a divider, **Undo**, **Redo**, a divider and **•••**. Home, + Add athletes, Undo and Redo are all the same height.
- The 9 exercise rows, with one column per athlete (up to 6). With 1–3 athletes each column is a fixed third, and empty slots show **+ Add athletes** (singles or a doubles team). With 4–6, the columns share the width and the text gets smaller.
- **Column header:** name, x/y segments, then a big **Start** button with the plan under it. Start is centered in the space under the name, exactly where the clock will sit (the plan line hangs below it without shifting it), so a waiting athlete's Start lines up with a running athlete's clock. Once started, the athlete's own **clock** fills the header under the name, centered across and down. There's no plan or Next line under it (NEXT still shows on the station button). It's 58 px with up to 3 columns, 47 px with 4–5, 33 px with 6, and smaller in portrait. The header keeps the same height before and after Start. Tap the name for that athlete's menu: **Edit workout** (before their clock starts: reopens the setup, filled in, to change the name, preset, runs, stations, order or division; **Save** keeps their column and color), View result, Download CSV, Rename, **Reset timer** (once started: stops the clock and clears their taps, keeping them on the board with the same workout, ready to Start again), Remove from board.
- **Split timer:** once started, a smaller time sits centered under each athlete's clock, in a lighter shade of their color: the time on the current segment, counted from their last tap (or Start), exactly as the split is recorded. It goes back to 0:00 on each tap (the button still flashes the finished split), follows Undo / Redo, works for Open ended, scales with the clock, and disappears when the athlete finishes.
- **Home** (house button, top left next to the title) goes back to Home without stopping any clocks. The Hyrox Scramble event screen has the same button.
- **Cells:** done/planned and the amount per segment. Exercises not in the workout are hatched. Finished exercises are outlined with ✓.
- **NEXT** highlights the first segment in the athlete's planned order that isn't done. It's only a guide: any segment in the workout can be tapped at any time.
- **Tapping a cell logs that segment.** It flashes the segment's split time. A split runs from the athlete's previous tap (or Start), so it includes the transition.
- **Undo / Redo** in the header work board-wide on the most recent tap, flashing −1 / +1 on that athlete's cell.
- When an athlete's last segment is tapped, their clock stops and the column turns green. Others keep going. There are no extra lines under a finished clock: **the clock itself is a button** (as is the name) that opens the athlete's menu, which shows the finish time, **where the result is saved** (✓ Uploaded to records/, ⏳ uploading after the 30 s wait or waiting for a connection, or Not uploaded yet: on this iPad only), and View result, Download CSV, Rename, Reset timer and Remove from board.
- **Finish workout** (athlete menu, only while their clock runs): the **first item** in the menu, larger, with a border and tint in the athlete's color and a gap below it. Its subtitle shows the progress ("5 of 8 segments done · record what's done so far"; for Open ended, "End the open-ended workout and record what was done"). It ends a set workout early, and it's the only way an Open ended workout ends. **Extend workout** (running) or **Keep going** (finished) comes right after it, the same size with a lighter tint and a thin border in the athlete's color, then a line separates these from the rest of the menu. The confirmation shows the **last completed segment** (with its time) and the **block in progress** (with the time spent on it so far; with Any order, a picker chooses which block it was). There are two choices, plus Cancel:
  - **End at <last segment>**: the clock stops at that tap, and the block in progress is dropped.
  - **End now, including the partial <block>**: the total runs to now, and the block is kept as **partial**.
- **Extending a workout** (a set workout that's running), three ways:
  - **Tap a greyed button.** While the clock runs, a "not in workout" station, or one already done (all planned runs done, a station done), can be tapped. A confirm asks "Add RowErg for JohnO?" with Cancel and Add. The block is counted at the moment it was **tapped**, not when Add is pressed, so stopping to confirm adds nothing to the split.
  - **Extend workout** in the athlete menu (while running).
  - **Keep going** in the menu of a **finished** athlete (it confirms first). It reopens the workout, and the clock carries on from the original Start. The finished result is taken back: the device copy goes, and an uploaded file is removed from `records/` (as with Undo) and uploaded again at the finish.
  - In every case the workout becomes **open ended** from then on: every station is active (stations already in it keep their %; the rest use the workout's %), there are no targets or NEXT, and it ends with **Finish workout**. The menu shows "Front 4, extended (open ended)".
  - **Undo** of the tap that extended it puts the original workout back. Redo extends it again. **Reset timer** goes back to the original workout.
  - The result is recorded as what was done (Front 4 + a 5th run and another SkiErg is Custom), tagged **Extended** in Event Data, with an **Extended** note on the result page ("Planned: Front 4 · …, extended during the workout"). The CSV adds `extended,yes` and `planned_workout`.
- **What a stopped-early (or open-ended) workout is recorded as:** the workout **actually completed**, not the one set up. Runs and stations done (with their %) become the plan, so the preset is detected from it. A Full Hyrox stopped exactly halfway is a **Front 4**, and a Front 4 with 3 of its stations done is **Custom**. The result page shows a **Stopped early** note with the planned workout, Event Data tags it **Stopped early**, and the CSV adds `stopped_early`, `planned_workout` and, if kept, `partial_block` (block, time, seconds) rows.
- **A partial block:** it's in the total time and listed last in Segments, hatched and tagged **partial**. It is **not a completed segment**: it has no "vs your best", and isn't in station or run stats, rate or the projection. The whole workout is labelled **<preset> + partial** and grouped apart, so it's **never ranked** with clean workouts of that preset (no PB, not "last time with this workout"). Its **completed** segments still count toward the athlete's station and run averages and records. Ended at the last completed segment, the workout is a clean one and is ranked normally.
- **Undo** on a stopped-early athlete puts back the original workout and restarts their clock (one tap back, as usual). **Reset timer** keeps the stopped-early result and sets them up again with the original workout. There's no separate Resume.
- **Phones in portrait** (narrower than 700 px): the Scramble and Shuffle boards keep their iPad-portrait layout at 720 px wide and scroll sideways, filling the screen's height, like Sim does. Scramble rows use short station names (Ski, Push, BBJ, Farmers, Lunges, Wall balls), smaller counts and "8 LEFT" beside "0/8", so each row fits on a short screen; the Start button is a bit smaller. Sim uses the short names too in portrait.
- **Shuffle in portrait:** the team's stations show as a row of 9 blocks (short name on top, count under it, and a progress bar along the bottom in the station's color, like the landscape list; no colored edge, like the other boards' station labels; ✓ in green when done). On phones the athlete cards are compact (one-line header and footer, smaller Now panel, 46 px Pass / Done), so 4 athletes fit the screen; with 5–6 the page scrolls instead of cutting a card off. "Unlimited passes" is left off the card header on phones (a pass count still shows).
- **Phones in landscape** (shorter than 500 px): the same idea turned 90°. The Scramble, Shuffle and Sim boards keep at least 620 px of height and scroll up and down, instead of squeezing nine rows into ~390 px, with the same compact Scramble rows and slightly smaller Sim labels. A phone held upright is taller than 620 px, so portrait still fits without scrolling. iPads and computers are unchanged.
- **No pinch-zoom:** pinching (and double-tap zoom) doesn't zoom the app; one-finger scrolling works as normal. Edge/Chrome on Windows touchscreens and Android honor a page-wide touch setting; Safari on iPad/iPhone ignores the usual "no zoom" tag, so its pinch gesture and two-finger moves are cancelled too; trackpad pinch (Ctrl + wheel) and Ctrl +/−/0 are cancelled as well.
- **Battery:** where the browser shares the battery (Edge and Chrome, so the Surface kiosk; not Safari on iPad or iPhone, where nothing shows), a low battery shows without a banner. At **20% or less and not charging**, an amber badge ("🔋 18%") sits on the corner of every board's ••• button and a chip appears in Home's header; at **10% or less** it turns red, and Home reads "plug in". Every ••• menu shows a line: "Battery 64% · charging" or "Battery 18% · about 1.2 h left". It updates by itself when the level or the charger changes (no redraw mid-workout), and goes away when plugged in.
- **True black (for OLED screens, everywhere):** the background is pure black (#000), so on an OLED screen like the Surface Pro 11 those pixels are fully off, with neutral near-black cards and panels (#121212 / #1b1b1b / #2a2a2a). The solid athlete-color buttons on the Scramble and Sim boards, and Shuffle's Done buttons, are 14% deeper than the athlete colors, so a full board gives off about a quarter less light and the black between buttons sharpens their edges. The colors stay as easy to tell apart.
- **No bounce on touch, where there's nothing to scroll:** a page that fits the screen (the Scramble, Shuffle and Sim boards, and Home or Event Data when they fit) doesn't move when dragged. That's the rubber-band overscroll of Edge/Chrome on Windows touchscreens and iPad Safari. Pages that do scroll (reports, a long Home in portrait) keep the browser's normal behavior: a flick coasts, and there's a little give at the ends. The app rechecks whenever a page's size or the window changes.
- **Upload now (with a token):** a finished athlete's menu on the Sim board has **Upload now**, which sends that result to `records/` right away instead of waiting the 30 s. The menu stays open and its status line goes from "⏳ Uploading…" to "✓ Uploaded"; the button goes away once it's uploaded (or if that file was changed on GitHub). Event Data has **⬆ Upload N not uploaded** next to Open CSV files: everything this device could add to `records/` (results finished here and not uploaded yet, plus CSV files opened with Open CSV files that aren't in `records/`). It lists the files and asks before sending; opened files go up exactly as opened, under the standard file name. It reads "✓ All uploaded" when there's nothing left, and neither button shows without a token. Both use the same queue and safety checks as auto-upload (a file changed on GitHub is never replaced). Data Source' "Upload now" covers opened files too.
- **No banners over the board.** Finishing, uploading and an Undo that removes an uploaded file show no pop-up message: the column turns green, and the athlete menu shows ✓ Uploaded. Finish workout is greyed ("Tap a finished segment first") until a segment is done. In the Add / Edit athletes sheet and in Rename, a missing or clashing name shows red text under the field ("Athlete name is required", "Partner name is required", "The partners need different names", "JohnO is already on the board"), which clears as you type. On Home, + Add athletes reads **Board full** (greyed) when 6 are on the board. Upload problems don't show a banner either (on any board): the **•••** button turns amber with a **⚠**, and its menu opens with a note ("Upload stopped: the token was refused…", or which files were changed on GitHub and so left as is) and an **Data Source** button. The athlete menu also says "⚠ Upload stopped". The ⚠ clears once the token works again, or, for files changed on GitHub, once Data Source (which lists them) has been opened.
- **Download reminder:** the athlete menu says whether a finished result is uploaded, and whether its CSV was downloaded. **Not uploaded** in Event Data clears once the file is in `records/`. **Download all CSVs** shows how many are still to download, and **Clear finished** / **Remove from board** say whose CSV hasn't been downloaded. Nothing blocks you: the workouts stay in Event Data on this device either way.
- **•••** menu: Home, Event Data, Download all CSVs, Clear finished athletes.
- Everything is saved with every tap. A reload, or a trip to Home, never loses a clock. Home shows the live Sim clocks.

**Result** (per athlete):
- Total time, average run pace per km, station time, **Hyrox volume** (with "at today's rate"), and **Projected full Hyrox**.
- Under Total time: **PB** (with the old best) or "best before", when the athlete has finished this exact workout before, in the same division (Pro and Open are never compared).
- **Projected full Hyrox (from parts)** adds up today's run pace × 8 km, today's stations scaled to full volume, and, for stations not done today, the athlete's **own average per full volume** from their other finished Sim workouts (dashed orange, "your avg ×n"). With no history for a station it uses a typical time (dashed gray). Scramble data isn't used here.
- A segment strip and a table: volume, split, per full volume (pace per km for runs), **vs your best** and clock time. *vs your best* compares each segment with the athlete's best per full volume for that station in earlier Sim workouts (runs: pace per km at the same run distance). **PB** means faster by at least a second; within a second shows "= best"; "first" means no earlier one.

**Doubles CSV:** the same columns, with `event_type,hyrox-timer-doubles`, `team`, `partner_1`, `partner_2` and the doubles division (for example `doubles-mixed-open`) in place of `athlete`. File name example: `hyrox-sim-doubles-2026-12-11-0630-JohnO-Alex-front4.csv`.

The **4 + 4** preset (SkiErg, Sled Push, Sled Pull, RowErg) was retired; older 4 + 4 workouts keep that name in Event Data.

**Repeated stations** count fully in Hyrox volume (two 100% SkiErgs = 200%). In the CSV a repeat is written as `SkiErg 100% x2` in `stations`. Custom workouts are compared in Event Data only with the same stations and repeats.

**Sim CSV** (one file per athlete workout, for example `hyrox-sim-singles-2026-12-11-0602-JohnO-front4.csv`; doubles files start `hyrox-sim-doubles-`. The `event_type` stays `hyrox-timer` / `hyrox-timer-doubles`, so files from before the rename (`hyrox-timer-…`, `hyrox-doubles-…`) load the same way): `press, athlete, block, segment, block_number, amount, volume_pct, timestamp, elapsed, elapsed_seconds, split, split_seconds, per_full_volume, per_full_volume_seconds`, then `event_type,hyrox-timer`, athlete, division, start, end, total time, workout, runs, run distance, stations with %, order (or `any`), total segments and Hyrox volume. Add them to `records/` like Scramble CSVs (see **Event Data → Sim** below). The app reads them back, including the workout and planned order.

## Results (event report)

The current event, and every event in Event Data, uses the same report:

- **Headline:** team time, time per Hyrox, solo-equivalent Hyrox and utilization. These are marked *Projected* if the event isn't finished.
- **Highlights**, when Event Data has other events: the event's rank by solo-equivalent, **all-time station records** it set and **personal bests** (PBs) for each athlete. Records and PBs count only earlier events. PBs are listed biggest improvement first.
- **Key numbers:** Hyrox per athlete, average run and station split, average and fastest split, and team pace, with a "How these are calculated" note.
- **Timeline** and **team progress** charts. Tap an athlete's name on the timeline to open **their timeline full screen**:
  - blocks colored by type (runs in cream), each labeled with its working time and block number (÷N marks blocks logged together)
  - the view scrolls sideways, with an overview strip of the whole event to tap or drag on
  - ✕ Close returns to the report
- **Athletes:** blocks, share, Hyrox equivalent, working time, average run and station split, fastest split and time done before the finish.
- **Work is weighted by typical block time.** Share, Hyrox equivalent, Load (per event and on average), Work done on an athlete's page, the Hyrox column in Athlete careers and the Most work leaderboard all weigh each block by the same times Shuffle's default deal uses: the median split of each block type over every finished Scramble and Shuffle event (starting estimates fill any block type with fewer than 4 results). A run counts for about five Farmers Carry laps, so an athlete who did fewer but longer blocks isn't shown as carrying less. One Hyrox = the weight of its 43 blocks, so a finished team still adds up to exactly its Hyrox count. Block counts are still shown as plain counts. As more events are recorded the weights (and so these numbers) shift a little, the same way Shuffle's default times do.
- **Work by station** (spider chart): one spoke per station and one shape per athlete, in their colors. Each spoke is on a relative scale, since runs take far longer than stations and one athlete may do every run:
  - **Share** (default): the athlete's share of the station's blocks (distance or reps, not time, so a fast athlete isn't shrunk for being fast). 100% = they did all of it.
  - **Pace vs team:** the team's average split there ÷ the athlete's. The dashed ring is the team average; further out = faster. Stations they didn't do sit at the center (hollow dot).
  - Tap or hover a point for the numbers. The names beside it (with working time) toggle athletes on and off, any mix; **Show all** and **Clear** sit under them (greyed out when already in effect). On phones the names sit under the chart.
- **Stations:** for each block type, the average, fastest and slowest split, plus each athlete's average × blocks, with the best average highlighted.
- **Full log:** every tap, folded away until you tap to show it.

The device keeps only the current event. The CSV is the permanent record, so download it before choosing **Reset event**.

## Data source (which repo holds the data)

The app is one copy, hosted here, that any gym can use with its own data. Each **device** has a **data source**: the GitHub repo (`owner/repo`) whose `records/` folder Event Data shows and where that device's results upload. This repo, `wonjjo/hyrox-training`, holds both the app and our records.

- **Setting it:** Event Data → **Data Source** (one window for the repo and, optionally, uploading). Enter `owner/repo` (a github.com link works too) and Save. It's saved in that browser only.
- **The Data Source window** has two parts: **Event Data** (the repo) and **Uploading** (optional: token, branch, auto-upload; leave the token empty on a viewing-only device). **Test** checks both at once: that the repo can be read, and, with a token, that it can save there. Upload problems (⚠) show at the top of it, and the ⚠ notes in the ••• menus open it. If the repo is changed to one the saved token can't write to, uploads pause with the ⚠ until a token for that repo is entered.
- **By link:** opening the app with **`?data=owner/repo`** at the end of its address sets it, and it's remembered, e.g. `https://wonjjo.github.io/hyrox-training/?data=wonjjo/hyrox-training`. A link naming a repo wins over the saved setting; the plain address keeps whatever is saved. A kiosk can open its link every launch so it can never drift.
- **Blank = no Event Data.** The boards still work; Event Data, "last time with this workout", Sim averages and projections, and Shuffle's default block times (which fall back to the starting estimates) need data.
- **Reading:** the file list comes from GitHub's API (remembered for 5 minutes); the files come from that repo's GitHub Pages site (`owner.github.io/repo/records/…`), or GitHub's raw copy right after an upload or if Pages isn't on for it (that copy can lag up to about 5 minutes). The repo must be public.
- **Uploads** go to the data source, with that gym's token (set in the same Data Source window). A token only writes to the repo it was made for; pointed elsewhere, uploads pause with the ⚠.
- **Another gym, once:** create a public repo with a `records/` folder (a placeholder file is enough), turn on **Settings → Pages** (deploy from `main`), make a fine-grained token for it (Contents: read and write) for devices that upload, and open `https://wonjjo.github.io/hyrox-training/?data=<their-owner>/<their-repo>` once on each device.
- Everyone runs this one copy of the app, so a change pushed here reaches every gym right away.

## Upload to GitHub (no download needed)

Finished events and Sim workouts can be saved straight to `records/` from the iPad, instead of downloading the CSV and adding it by hand.

- **Setup, once per device:** Event Data → **Data Source**, in its optional **Uploading** section. Paste a GitHub **fine-grained personal access token**, tap **Test**, then **Save**. The window has step-by-step instructions to make one: *Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token*, Repository access **only this repo**, Repository permissions **Contents: Read and write**, nothing else, with an expiration date.
- **Where the token lives:** only in this browser's storage on that device. It is never in the code or the repo, so visitors to the public site can't upload (they see no difference). Lost device: delete the token on GitHub and it stops working at once. **Remove token** in the window turns uploading off on the device.
- **Auto-upload** (on by default): each Scramble or Shuffle event and each Sim workout (singles or doubles) is uploaded **30 seconds** after it **finishes** (so a quick Undo never reaches GitHub; if the iPad sleeps meanwhile, it uploads when the app is next open), under the same file name as its CSV download, with a commit message "Add … (uploaded by the app)". A short message confirms it, it shows in Event Data at once, and the **not uploaded** tags clear. Only work finished **after** auto-upload was turned on is uploaded automatically; older work on the device is listed under **Upload n not uploaded now** in the same window.
- **Offline:** uploads wait in a queue on the device and retry when the connection is back (and every minute).
- **Undo after upload:** an **Undo** that reopens an uploaded Sim workout or Scramble / Shuffle event removes its file from `records/` (commit "Delete … (undone in the app)"), so records only hold finished work; finishing again uploads it again. Offline, the removal waits in the queue. **Reset timer** on a finished Sim athlete means "go again": the uploaded result is **kept**. Removing an athlete from the board, Start a new event… and Remove from this device also keep it.
- **Changes after upload:** if a finished event changes on the device and finishes again, the file is replaced, but only if it's still exactly what this device uploaded. **A file changed on GitHub (for example a hand correction) is never overwritten or removed by Undo**; the app says so and leaves it.
- **Problems:** if GitHub refuses the token (expired, deleted, or no write access), uploading stops, the Event Data button shows **⚠ Upload**, and the window explains why. Download CSV still works as before.
- The repository is worked out from the site's address (`wonjjo.github.io/<repo>`), so it follows a repo rename; it can also be edited in the window, with the branch (`main`).
- New files are read from GitHub directly until GitHub Pages republishes them (about a minute).
- **Delete…** (only on a device with a token): on an event's **Event report** page (Scramble and Shuffle) and on a Sim workout's page, for anything in `records/`. A red confirmation names the event and its file. Deleting removes the file from `records/` on GitHub (commit "Delete … (deleted in the app)") **and** this device's own copy (a finished event still on the device, or a Sim workout in its history), so no "Not uploaded" leftover appears and it can't upload again. A Sim athlete whose finished workout is deleted **stays on the board** with the timer reset (same name and workout, ready to Start again), as with Reset timer; the confirmation says so. If the file was changed on GitHub since Event Data loaded it, nothing is deleted (tap Refresh and look first). Any file can be deleted, including ones added by hand; GitHub keeps deleted files in the repo's history, so a mistake can be restored.

## Event Data

**Event Data** (called **Records** until Dec 15, 2026) collects finished events and compares them. At the top, a filter picks the category: **Hyrox Scramble**, **Hyrox Shuffle**, **Sim · singles** or **Sim · doubles**. Shuffle events have the same tabs and athlete profiles as Scramble, but their own leaderboards and stats. Leaderboards, PBs and stats are never mixed between categories; athlete profiles add a combined **All events** view (below). Doubles has its own category (below). Open it from an event's **… data ›** button on Home, **••• → Event Data**, or the **Event Data** button on the results page.

**Adding an event:** after an event, choose **Download CSV**. Then add that file to the **`records/`** folder in the GitHub repo, either with **Add file → Upload files** on github.com or by asking Claude. The app lists the folder through GitHub's public API, so there's nothing else to update. The list is cached for 5 minutes; **Refresh** reloads it. If GitHub's API is unavailable, the app falls back to `records/index.json`, an optional JSON list of the file names.

**Removing a result that's only on this device:** an event or Sim workout that isn't in `records/` (finished here and not uploaded, or a CSV opened with Open CSV files) has **Remove from this device…** on its report. It needs no token or data source, changes nothing on GitHub, and also cancels its pending upload. A finished Scramble / Shuffle event removed this way clears that event slot, like starting a new event. (A finished Sim athlete still on the board: Reset timer first, then remove the kept result.) Results already in `records/` use **Delete…** instead, which needs a token.

**Previewing:** **Open CSV files** loads CSVs on the current device only. This is useful for checking a file before uploading it. A finished event on the device that isn't in `records/` yet is included and tagged *Not uploaded*.

The division is recorded with every event and shown in the report header and the Events list. Results and Event Data don't yet separate or compare by division; that will be decided later.

**DQ and adjusted events.** A CSV can carry a `status` row (and an optional `status_note` explaining it):
- `status,dq`: the log is kept **as recorded** but isn't official, for example a mis-tap that left the event partial. It's listed in Event Data with a red **DQ** tag and opens as a full report with the note. It's left out of rankings, records, PBs and athlete stats.
- `status,adjusted`: an **estimated correction** of an event, for example a missing block filled in. It has a blue **Adjusted** tag and the note, and counts in rankings and stats like an official event.
- No `status` row means an official event.

The same event can be in `records/` twice, once as a DQ log and once as an adjusted copy. The app keeps them as separate events.

Athletes are matched across events **by name**, ignoring capitals and extra spaces, so keep names consistent at setup. Unfinished events appear in the list but are left out of rankings and stats.

| Tab | What's in it |
|---|---|
| **Events** | Every event, newest first: setup, athletes, team time, time per Hyrox, solo-equivalent, utilization and rank. Tap one for its report. |
| **Leaderboards** | Events ranked by solo-equivalent Hyrox; fastest average run (3+ runs); fastest average station (6+ blocks); top 10 single runs; most work. |
| **Athletes** | Career table: events, blocks, Hyrox, working time, average and best run, average station, **load** (blocks compared with an even share, 1.00× = even) and average time done before the finish. Tap an athlete for their profile: station averages, bests and rank among all athletes, run and station trends, and every event they did. |
| **Stations** | For each block type: count, average, median and the top 3 fastest splits, plus an athletes × stations table of averages with the best in each column highlighted. |
| **Trends** | Charts of solo-equivalent, time per Hyrox, utilization, and average run and station split (team and each athlete) by event, plus a table of each station's team average by event. |

### Event Data → Sim · singles

**Not uploaded:** Home's **Sim data** button shows **n not uploaded**, which opens Event Data filtered to those workouts (the **Not uploaded** chip on the Workouts tab).

**Where Sim workouts come from:**
- CSVs in `records/` (and files opened with **Open CSV files**).
- **Finished workouts on this device.** When an athlete finishes on the board, the workout is kept on the iPad, tagged **Not uploaded**, so clearing the board or removing the athlete doesn't lose it. Each finished run is kept separately (matched by athlete and start time), so an athlete can go again. Only **Undo** after the last tap takes it back out (the run is no longer finished). **Reset timer** ("go again"), **Remove from board** and **Clear finished** keep it. The only ways a result is lost: it was never uploaded and is removed from this device (Remove from this device…, or clearing the browser's data), with no downloaded CSV. Once its CSV is in `records/`, the file is used instead (matched by athlete and start time). A device-only workout's result has **Download CSV** and **Remove from this device…**.
- Unfinished workouts (from a CSV) are listed but left out of leaderboards and stats.

**Tiles:** best projected full Hyrox, fastest run pace (a workout's average per km), total Hyrox volume and distance run.

| Tab | What's in it |
|---|---|
| **Workouts** | Every workout, newest first: athlete, workout, time, run pace, station time, volume and projected full Hyrox. Chips filter by workout (Full Hyrox, Half Hyrox, 4 + 4, Custom…). Tap one for its full result. |
| **Leaderboards** | Each athlete's best projected full Hyrox; run pace (average per km, 3+ runs); most work (Hyrox volume); and **best times by workout**, top 5 for each exact workout (same runs, distance, stations, % and **division**, so Men's Pro and Men's Open are separate cards, titled for example "Full Hyrox – Men's Pro"). |
| **Athletes** | Workouts, volume, km run, average run pace, best projected and latest workout. Tap an athlete for their Sim profile. |
| **Stations** | Per station, per full volume: count, average, the typical value used as a stand-in, and the top 3; then **Athletes compared by station**, a spider chart of each athlete's (or team's) average per full volume against everyone's average, with run pace as a spoke (dashed ring = everyone's average, further out = faster; it starts with the two who have the most workouts and names toggle on and off in any mix); plus an athletes × stations table of averages. |
| **Trends** | Projected full Hyrox and run pace by day, one line per athlete. |

**Sim athlete profile:** best projected, run pace, volume and station time; each station's average and best per full volume and rank; projected and run pace charts; **Same workout** (each exact workout with best, latest and latest vs best); **All events**; and every workout.

### Event Data → Sim · doubles

The same tabs, tiles and result pages as Sim · singles, for teams instead of athletes:
- A team is identified by **both names, in either order** ("JohnO & Alex" = "Alex & JohnO").
- Leaderboards, best times by workout, PBs, *vs your best* and projections use **the team's own history** only. Projections fill skipped stations from the team's own averages.
- **Doubles never feed singles stats**, PBs, projections or All events. A singles profile (Scramble or Sim) only shows a link such as **Also in doubles with Alex (3 workouts) →**, and a team profile links to each partner's individual Sim profile.
- Finished doubles workouts are kept on the device (*Not uploaded*) until their CSV is in `records/`, as for singles.

### All events (athlete profiles)

Both the Scramble and the Sim profile of an athlete show **All events** once they have finished both a Scramble or Shuffle event and a Sim workout (profiles link to each other):
- A chart of run pace over time: Scramble 1 km run splits and Sim pace per km.
- A table of each station **per full volume** for Scramble, Sim and both together. A Scramble station block is part of a full station (one ÷ its blocks per Hyrox, e.g. a 250 m SkiErg block is ¼), so its split is scaled up the same way as a Sim station at 25%.
- Scramble splits come from a relay and Sim splits from a solo effort, and both include transitions, so they're shown side by side rather than ranked together.

### Comparing Scramble events with different setups

| Metric | How it's calculated | What it tells you |
|---|---|---|
| Time per Hyrox | team time ÷ Hyrox completed | Team clock time for each Hyrox |
| Solo-equivalent Hyrox | team time × athletes ÷ Hyrox | Athlete-time each Hyrox cost. Comparable to a solo race time |
| Hyrox per athlete | Hyrox ÷ athletes | Workload per person |
| Avg run split | mean split of run blocks | Running pace per km, including transition |
| Avg station split | mean split of non-run blocks | Station pace, including transition |
| Utilization | Σ (each athlete's last finish) ÷ (athletes × team time) | How evenly the work was shared. 100% means everyone finished together |
| Team pace | team time ÷ blocks | Depends on team size, so compare it only between events with the same number of athletes |

For an **unfinished event**, these metrics are marked **Projected**. They're estimated from the blocks done so far, as a share of the Hyrox, for example "18 of 86 blocks (0.42 Hyrox)", and the time so far, treating every block as equal work. They become final when the last block is logged. The CSV row `metrics_basis` says whether the numbers are `final` or projected.

### Scramble CSV columns
`press, athlete, block, block_number, block_total, timestamp (UTC), elapsed, elapsed_seconds, split, split_seconds, raw_split, raw_split_seconds, logged_together`, followed by `event_type,hyrox-scramble` and the event start, end and team time. Files without an `event_type` row, from before the platform, are read as Scramble. Then come the setup (athletes, Hyrox multiplier, division (`Open`, `Pro`, or `not recorded` for events from before divisions existed), total blocks, blocks per type, athlete names) and the comparison metrics: hyrox_completed, time_per_hyrox, solo_equivalent_hyrox, hyrox_per_athlete, team_pace_per_block, avg_run_split_per_km, avg_station_split and utilization_pct. The file name includes the start time and setup, for example `hyrox-scramble-2026-12-08-0930-5ath-2.5x.csv`. The app can read CSVs from every earlier version.

## Deploying to GitHub Pages

1. Create a repository (this one is `hyrox-training`, renamed from `hyrox-scramble`) and add `index.html` and this README.
2. In the repository, go to **Settings → Pages → Build and deployment**, choose **Deploy from a branch**, then select `main` and `/ (root)`.
3. After a minute or so, the app is live at `https://<your-username>.github.io/<repo-name>/`. The app works out the repo name from its own address, so Event Data keeps working after a rename.
4. On the iPad, open that URL in Safari and choose **Share → Add to Home Screen**. It then opens full screen, like an app.

## Notes

- Data is stored in the browser's local storage on that one device. In Safari, clearing website data deletes it.
- After the page has loaded, the app works without a connection. Reloading it without a connection needs offline support, which isn't built yet (see the possible next steps below).

## Possible next steps
- Offline support (a service worker), so the app opens with no Wi-Fi.
- A practice mode or a short demo event for testing.
- Event names or notes (venue, format tweaks) saved into the CSV.
