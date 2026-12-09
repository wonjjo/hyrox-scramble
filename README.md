# Hyrox Scramble

A single-page timing app for the Hyrox Scramble, run on one touchscreen or iPad that the whole team shares. It's hosted on GitHub Pages and has no backend.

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

**Setup** (••• → Event setup & names)
- Choose the number of **athletes** (2–8) and **Hyrox** (0.5×–8×) from the drop-downs. The screen shows the total blocks, the blocks of each type and the Hyrox per athlete.
- Enter a name for each athlete. Settings and names are saved on the device.
- The athlete count and Hyrox are **locked once an event starts**, so they always match the event's log. Names can still be edited. To change the setup, reset the event first.

**Event screen** (best in landscape)
- **Start** starts the team clock.
- There are 9 rows, one per block type. Each row shows the number of blocks **left** in large type, so it can be read from across the gym, with "LEFT" directly under it. The done/total count (for example, `6/8 done`) appears in smaller type to the side. Finished rows turn green and show a ✓.
- Each row also has one button per athlete.
- Each athlete's buttons have their own color, in the order the names were entered: blue, orange, green, gold, pink, bright green, violet, red. With 5 or more athletes, the buttons and labels get a little smaller to fit.
- An athlete taps their name in a row when they **finish** a block of that type. Each tap is saved with a timestamp. If someone finishes several blocks before logging, they tap once for each block. See *Blocks logged together* below.
- A full row locks, so extra taps aren't logged.
- The clock stops automatically on the final block, and the app opens Results.
- The header has large **Undo** and **Redo** buttons, set apart from the **•••** menu. The menu has View results, Event setup & names, Download CSV log and Reset event.
- When pressed, a button flashes white and shows a large number: how many blocks that athlete has now tapped in a row, each tap less than 15 seconds after the one before (`1` for a normal single tap). The number fades back to the name as the color fades, over about 1 second. **Undo** flashes `−1` on the button whose tap it removed, and **Redo** flashes `+1` on the button it restored. The count comes from the log, so after 4 quick taps and 2 undos, the next quick tap shows `3`.
- The line under the clock confirms the last tap, with the athlete, block and split.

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

## Results

- **Headline:** team time, time per Hyrox, solo-equivalent Hyrox and utilization.
- **Compare with other events:** numbers scaled for team size and Hyrox count, so events with different setups can be compared (see below).
- **Timeline:** one lane per athlete, with each block drawn as a bar. Tap a bar for details.
- **Team progress:** blocks completed over time.
- **Athletes:** blocks done, share of blocks, Hyrox equivalent (blocks ÷ 43), working time, average, fastest and slowest splits, and how long before the team finished each athlete's last block ended.
- **Block types:** count, average, fastest and slowest (with who), and total time.
- **Who did what:** blocks and average split for each athlete and block type.
- **Full log** of every tap, with a **CSV download**.

The device keeps only the current event. The CSV is the permanent record, so download it before choosing **Reset event**.

### Comparing events with different setups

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

### CSV columns
`press, athlete, block, block_number, block_total, timestamp (UTC), elapsed, elapsed_seconds, split, split_seconds, raw_split, raw_split_seconds, logged_together`, followed by the event start, end and team time. Then come the setup (athletes, Hyrox multiplier, total blocks, blocks per type, athlete names) and the comparison metrics: hyrox_completed, time_per_hyrox, solo_equivalent_hyrox, hyrox_per_athlete, team_pace_per_block, avg_run_split_per_km, avg_station_split and utilization_pct. The file name includes the setup, for example `hyrox-scramble-2026-12-08-5ath-2.5x.csv`.

## Deploying to GitHub Pages

1. Create a repository (for example, `hyrox-scramble`) and add `index.html` and this README.
2. In the repository, go to **Settings → Pages → Build and deployment**, choose **Deploy from a branch**, then select `main` and `/ (root)`.
3. After a minute or so, the app is live at `https://<your-username>.github.io/hyrox-scramble/`.
4. On the iPad, open that URL in Safari and choose **Share → Add to Home Screen**. It then opens full screen, like an app.

## Notes

- Data is stored in the browser's local storage on that one device. In Safari, clearing website data deletes it.
- After the page has loaded, the app works without a connection. Reloading it without a connection needs offline support, which isn't built yet (see the possible next steps below).

## Possible next steps
- Offline support (a service worker), so the app opens with no Wi-Fi.
- A practice mode or a short demo event for testing.
