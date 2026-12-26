# Why the last bomb changes the target

[Home](../README_EN.md) · [简体中文](README.md) · [App source](../docs/index.html)

## Would you choose A3 or A1?

Start with the default fleet in zone 3 and three standard bombs. Select A2 manually and record **Hit, not sunk**. With two standard bombs left, the app suggests **A3**. Change only the standard bomb count to one. The suggested target moves to **A1**.

<table>
<tr><td width="50%" align="center"><img src="../assets/screenshots/en-hit.png" width="320" alt="Two bombs left · A3"><br><b>Two bombs left · A3</b></td><td width="50%" align="center"><img src="../assets/screenshots/en-sink.png" width="320" alt="One bomb left · A1"><br><b>One bomb left · A1</b></td></tr>
</table>

Of the 1,956 legal starting layouts, 625 match the hit at A2. The board and the probabilities for each cell stay the same when you change the bomb count. What changes is the goal for the next shot.

| Target | Hit on this shot | Sink on this shot |
|---|---:|---:|
| A3 | 320 / 625 = **51.2%** | 122 / 625 ≈ 19.5% |
| A1 | 289 / 625 ≈ 46.2% | 174 / 625 ≈ **27.8%** |

For a shot at A1 to sink a sub, a two-cell sub must occupy A1 and A2. A longer sub would still have at least one unhit cell. Compared with A3, A1 gives you a hit in 31 fewer layouts and a sink in 52 more. The increase in sink probability is 52 / 625, or **8.32 percentage points**.

With two standard bombs left, the app prioritizes the chance of a hit on the next shot. With one left, it prioritizes the chance of sinking a sub immediately. It doesn’t search every possible sequence of future shots.

## How the model counts layouts

Each submarine occupies consecutive cells in a single row or column. Subs stay in place and cannot overlap or touch, even at a corner. A layout must leave misses and revealed water empty, cover every hit and match the recorded sinks exactly. Swapping two identical subs does not create a new layout.

The model gives every legal starting layout equal weight. The actual distribution in the game is unknown.

Let E be the results you recorded and N the number of complete layouts consistent with E. For an untried cell x and N greater than zero,

- **P(hit at x | E)** is the number of those layouts in which a sub covers x, divided by N.
- **P(sink at x | E)** is the number in which x is the last unhit cell of a sub, divided by N.

Every sink counts as a hit. Adding the two probabilities would count sinks twice. If no layout fits, check the fleet and the recorded results.

### Reproduce the counts

List every horizontal and vertical position for each sub length. Place one sub at a time, excluding the cells occupied by other subs and all cells adjacent to them, including diagonals. For subs of the same length, take positions in increasing order of their list index to avoid counting swaps. Finally, keep only layouts that match the recorded results.

A second implementation checked the spacing by comparing pairs of cells and reproduced these starting counts.

| Zone | Board | Sub lengths | Starting layouts |
|---|---|---|---:|
| 1 | 3×3 | 3 | 6 |
| 2 | 4×4 | 2, 2 | 98 |
| 3 | 5×5 | 2, 2, 3 | 1,956 |
| 4 | 6×6 | 2, 3, 4 | 11,520 |

In zones 1–4, `usesExactModel` enables enumeration through `legalLayouts` and `exactScores` when the starting fleet has at most three subs. All other boards use the method below.

## How the app estimates probabilities on larger boards

1. **Score the cells.** For each remaining sub length, `approximateScores` counts the possible positions that cover each unknown cell, weighting each position by the number of subs of that length. If any position can explain existing hits, the hit score instead counts how many hits each position explains, with the same weight for repeated lengths. Positions with only one unhit cell also contribute to that cell’s sink score. Scoring individual positions doesn’t establish that the whole fleet can fit together.
2. **Choose a target.** `chooseCell` considers unknown cells with a positive hit score. Normally the highest hit score wins, with the sink score breaking ties. With one standard bomb left, the order reverses. Any remaining tie goes to the first cell in row order, then column order. The same priorities apply to exact counts.
3. **Estimate the odds for that target.** `estimateShot` makes 1,024 attempts to build a complete layout. Each attempt covers unresolved hits first, then places the remaining subs from longest to shortest. It discards incomplete layouts. For each completed attempt, the weight w is the product of the numbers of choices available at each step. For a hit or a sink, divide the sum of weights for attempts with that outcome by the total weight of all completed attempts. A fixed seed makes the estimate repeatable for the same board and app version.
4. **Check the sample.** The effective sample size, (Σw)² / Σ(w²), falls when a few attempts carry most of the weight. If no attempt succeeds or the effective sample size is below 32, the app omits both percentages.

Try a fresh zone 13 board with the default fleet and 12 standard bombs. This version suggests E5 and estimates a 15.9% chance of hitting a sub there. The app chooses E5 **before** sampling. The estimate describes that cell alone and cannot establish whether another cell has a higher hit probability.

## Evidence and limits

The [event announcement](https://supercell.com/en/games/boombeach/blog/blog/new-event-sonar-ops/) and player observations informed the rules. Fixed positions, spacing and equal layout probabilities are modeling assumptions. Zones 14–50 use the zone 13 preset. Red bombs update the board through the results you record. The app does not predict their scatter or optimize rewards across zones. See [Sources](../SOURCES.md).
