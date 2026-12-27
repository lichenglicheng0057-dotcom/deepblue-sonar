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

## Opening shots and larger boards

1. **Default openings.** Before publication, we count complete fleets by scanning cells in row order. Each state records the remaining fleet and the cells that earlier placements rule out. Each step skips a cell or starts a sub there. For each placement, multiplying the number of paths to that step by the number of valid completions gives its coverage count. The app looks up the resulting counts by board size and fleet.
2. **After a shot.** Small boards still use enumeration. On a 7×7 board or with at most three subs remaining, the app tries to count all completions within 45,000 placement checks. If it reaches the limit, it discards partial counts and switches to sampling.
3. **Sampling complete layouts.** The app tries 2,048 draws. It covers unresolved hits first, then places the remaining subs in descending length order. It discards incomplete attempts and weights each completed layout by the product of the numbers of choices at each step. Each layout contributes to the hit and immediate sink estimates for all unknown cells. A fixed seed makes the result repeatable.
4. **Choosing a cell.** The app normally compares hit probability first, then immediate sink probability. With one standard bomb left, it reverses those priorities. Remaining ties go to the first cell in row order. If no attempt succeeds or the effective sample size (Σw)² / Σ(w²) is below 32, the app uses individual placements to suggest a cell and hides the percentages.

On the default zone 5 opening, 129,962 of 400,880 legal layouts cover A4, for a **32.4%** hit probability. In zone 13, the app suggests A5 with a **19.1%** hit probability. These probabilities apply to a single shot under the model. The actual distribution in the game is unknown.

## Evidence and limits

The [event announcement](https://supercell.com/en/games/boombeach/blog/blog/new-event-sonar-ops/) and player observations informed the rules. Fixed positions, spacing and equal layout probabilities are modeling assumptions. Zones 14–50 use the zone 13 preset. Red bombs update the board through the results you record. The app does not predict their scatter or optimize rewards across zones. See [Sources](../SOURCES.md).
