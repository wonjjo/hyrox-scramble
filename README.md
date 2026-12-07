# Hyrox Scramble

A single-page timing app for the Hyrox Scramble, run on one touchscreen or iPad that all four athletes share. It's hosted on GitHub Pages and has no backend.

## The event

- A team of 4 completes the equivalent of **2 HYROX races**, split into **86 activity blocks**.
- Athletes work in parallel. Each one finishes a block, then moves to any other block.
- **Team time** runs from Start until the last block is complete. The goal is the lowest team time.

| Block | Volume per block | Blocks |
|---|---|---|
| Run | 1 km | 16 |
| SkiErg | 250 m | 8 |
| Sled Push | 1 length | 8 |
| Sled Pull | 1 length | 8 |
| Burpee Broad Jump | 1 length | 8 |
| RowErg | 250 m | 8 |
| Farmers Carry | 1 lap | 10 |
| Sandbag Lunges | 1 length | 10 |
| Wall Balls | 20 reps | 10 |
| **Total** | | **86** |

Equipment: 1 sled, 2 SkiErgs, 2 rowers, 2 wall ball targets. The app doesn't track equipment.

## How the app works

**Setup.** Enter the 4 athlete names once. They're saved on the device and can be changed from the ••• menu.

**Event screen** (best in landscape)
- **Start** starts the team clock.
- There are 9 rows, one per block type. Each row shows the number of blocks **left** in large type, so it can be read from across the gym, with "LEFT" directly under it. The done/total count (for example, `6/8 done`) appears in smaller type to the side. Finished rows turn green and show a ✓.
- Each row also has one button per athlete.
- Each athlete's buttons have their own color: blue, orange, green or gold, in the order the names were entered.
- An athlete taps their name in a row when they **finish** a block of that type. Each tap is saved with a timestamp. If someone finishes several blocks before logging, they tap once for each block. See *Blocks logged together* below.
- A full row locks, so extra taps aren't logged.
- The clock stops automatically on the 86th block, and the app opens Results.
- The header has large **Undo** and **Redo** buttons, set apart from the **•••** menu. The menu has View results, Edit athlete names, Download CSV log and Reset event.
- When pressed, a button flashes white and shows a large number: how many blocks that athlete has now tapped in a row, each tap less than 15 seconds after the one before (`1` for a normal single tap). The number fades back to the name as the color fades, over about 1 second.
- The line under the clock confirms the last tap, with the athlete, block and split.

**Safeguards**
- **Undo** removes the most recent tap. You can press it several times to step further back. If the final block is undone, the clock starts again.
- **Redo** puts undone taps back with their original timestamps, so an extra Undo is easy to fix. Redo is cleared as soon as anyone makes a new tap.
- **Crash-safe:** every tap is saved right away. Reloading or reopening the page brings back the clock and the log.
- **Screen stays awake** while the event runs, on devices that support it (iPadOS 16.4 and later).

## Timing rules

- **Split** is the time from an athlete's **previous tap on any row** to this tap. For an athlete's first block, it's the time from Start.
- Splits include moving to the station and resting, so the splits for each athlete add up to all of their time.
- **Team time** is the time from Start to the 86th tap.

### Blocks logged together
Sometimes an athlete finishes several blocks and logs them one after another. Each tap after the first is then only a second or two after the previous one, so its raw split is meaningless.

- Taps by the **same athlete** that are **less than 15 seconds apart** count as blocks logged together.
- The time from that athlete's tap before the group to the last tap in it is **divided evenly** across the blocks in the group.
- Every stat, chart and the CSV `split` column use this adjusted split. The CSV also has `raw_split` and `logged_together` (the group size) so you can check it.
- If the blocks in a group were different types, an even split is only an estimate for each type.

## Results

- Team time, team pace, average split and fastest split.
- **Timeline:** one lane per athlete, with each block drawn as a bar. Tap a bar for details.
- **Team progress:** blocks completed over time.
- **Athletes:** blocks done, share of blocks, working time, average, fastest and slowest splits, and how long before the team finished each athlete's last block ended.
- **Block types:** count, average, fastest and slowest (with who), and total time.
- **Who did what:** blocks and average split for each athlete and block type.
- **Full log** of every tap, with a **CSV download**.

The device keeps only the current event. The CSV is the permanent record, so download it before choosing **Reset event**.

### CSV columns
`press, athlete, block, block_number, block_total, timestamp (UTC), elapsed, elapsed_seconds, split, split_seconds, raw_split, raw_split_seconds, logged_together`, followed by the event start, end and team time.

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
