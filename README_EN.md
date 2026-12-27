[![DeepBlue Sonar for Boom Beach Sonar Ops](assets/deepblue-github-en.png)](https://lichenglicheng0057-dotcom.github.io/deepblue-sonar/)

# DeepBlue Sonar | Boom Beach Sonar Ops · Advanced Probability & Strategy

**[Open DeepBlue Sonar](https://lichenglicheng0057-dotcom.github.io/deepblue-sonar/)**　·　[简体中文](README.md)　·　[Offline download](https://github.com/lichenglicheng0057-dotcom/deepblue-sonar/releases/download/v0.1.0-beta.4/DeepBlue-Sonar-v0.1.0-beta.4.html)　·　[Worked example in Chinese](https://lichenglicheng0057-dotcom.github.io/deepblue-sonar/guide.html)　·　[The math](mathematics/README_EN.md)　·　[Feedback and contributions](CONTRIBUTING.md)

**v0.1.0-beta.4**　Free for noncommercial use · 10 languages · Mobile and desktop · No login

**You’ve just hit a sub and have one standard bomb left. Would you pick the cell with the best chance of a hit?**

In zone 3 of Boom Beach Sonar Ops, start with the default fleet and mark A2 as **Hit, not sunk**. The model gives A3 a **51.2%** chance of a hit and A1 just **46.2%**. For your last bomb, DeepBlue Sonar picks **A1**. Of the 625 layouts that fit your result, a shot at A1 sinks a sub in **174**. A shot at A3 does so in **122**.

- **All you need is a phone.** Open the page in your browser. There’s no download, sign-in or emulator setup. Stay online and switch back to the page to record each result.
- **One target at a time.** Pick your zone, enter your remaining bombs and look for the gold cell. Take the shot in the game, then tap the result to see where to aim next. If you chose a different spot, tap that cell first.
- **Every result counts.** The app uses your entries to narrow down the possible fleet layouts. It counts them exactly when feasible and uses weighted sampling for larger searches. On your last standard bomb, it prioritizes the chance of sinking a sub.

To see how different strategies spend a limited supply of bombs, I ran **41,074 simulated games** during development. The strategies dropped **423,695 standard bombs** in those trials.

**[Open DeepBlue Sonar and try the last-bomb decision yourself](https://lichenglicheng0057-dotcom.github.io/deepblue-sonar/)**

This unofficial fan tool is not endorsed by Supercell. See the [Supercell Fan Content Policy](https://supercell.com/en/fan-content-policy/).

## Try your first board

[Open DeepBlue Sonar](https://lichenglicheng0057-dotcom.github.io/deepblue-sonar/) in a phone or desktop browser. For offline use, download the standalone HTML file or open [docs/index.html](docs/index.html) from the source archive. On your first visit, the app looks for a supported browser language and falls back to English. You can switch languages at the top right.

1. **Set up the board.** Choose your zone and enter the remaining counts for both bomb types. Tap the fleet list to check how many subs of each length were there at the start, including any you’ve sunk.
2. **Find the gold cell.** A1 is at the top of the board. B1 and C1 run down the left edge. A2 and A3 run down the right.
3. **Record a standard shot.** Fire in the game. The suggested cell is already selected in the app. If you fired elsewhere, tap that cell first. Then choose **Miss**, **Hit, not sunk** or **Sunk**. To fix an earlier entry, tap the marked cell and change or clear the mark. Your bomb counts stay the same. Tap **Undo** to restore the previous record.
4. **Record a red bomb.** Choose **Red bomb results**. Mark every visible result, including misses. For each sub you sank, mark exactly one of its cells as **Sunk**. Tap **Confirm 1 red bomb** once for the whole batch.

When you clear a zone, the app moves to the next one and carries over both bomb counts. On a 10×10 board, tap **Zoom** and drag to see other cells.

<table>
<tr><td width="33%" align="center"><img src="assets/screenshots/en-center.png" alt="B2 after two misses" width="300"><br><b>B2 after two misses</b></td><td width="33%" align="center"><img src="assets/screenshots/en-hit.png" alt="A3 after a hit at A2" width="300"><br><b>A3 after a hit at A2</b></td><td width="33%" align="center"><img src="assets/screenshots/en-large.png" alt="Opening shot on a 10×10 board" width="300"><br><b>Opening shot on a 10×10 board</b></td></tr>
</table>

## Why does B2 show a 100% hit chance and a 0% sink chance?

Try this on a fresh board in zone 1 with the default fleet and six standard bombs. Record a miss at A1. The app suggests B2. For this example, **select C3 manually** and record a second miss there.

| Results so far | Possible layouts | Hit at B2 | Sink at B2 on this shot |
|---|---:|---:|---:|
| No shots yet | 6 | 33.3% | 0% |
| Miss at A1 | 4 | 50% | 0% |
| Misses at A1 and C3 | 2 | **100%** | **0%** |

The only sub is three cells long. Under the model’s rules, it must now occupy the middle row or the middle column. Both pass through B2. A shot there would be the first hit on the sub, leaving two cells to hit.

**What if you have just one standard bomb left?** Start a fresh board in zone 3 with the default fleet and three standard bombs. Record **Hit, not sunk** at A2. With two bombs left, the app suggests A3, which has a 51.2% chance of a hit. Change only the standard bomb count to one. The suggestion switches to A1. Your chance of sinking a sub on this shot rises from 19.5% to 27.8%, while your hit chance falls to 46.2%. [Compare the two shots across all 625 possible layouts](mathematics/README_EN.md).

## How to read the numbers

- **Exact model.** The app counts all legal layouts for default openings and for all positions with the default fleets in zones 1–4. It assumes each legal layout is equally likely, subs stay in place and each sub runs straight along a row or column. Subs cannot touch, even at a corner. The game’s actual layout distribution is unknown.
- **Estimate.** When exact counting is impractical, the app compares cells using a weighted sample of complete layouts consistent with your entries. If the effective sample size is too small, it leaves the percentages out.
- **Presets.** Zones 1–13 reflect observations from one event. Zones 14–50 use the zone 13 preset. Check the fleet against your game and adjust it if needed.

The app records red bomb results without modeling scatter or guaranteed hits. Its calculations cover the next standard shot. They cannot guarantee a hit, a reward or the best strategy for an entire run.

## Backups and privacy

To move your progress, start at the **original address in the original browser**. Open **Manage saves** and select **Export save**. Keep the downloaded JSON file and your original progress until you’ve checked the new copy.

At the destination, export any progress you want to keep first. Choose **Import save**, select the file and compare the two summaries. **Replace save** overwrites all local boards, bomb counts, undo history and drafts for this app. It keeps your language preference.

The app runs calculations and stores your progress in your browser, with no third-party analytics. Private browsing, clearing site data or moving the HTML file can affect your saves. [Storage for local files varies by browser](https://developer.mozilla.org/en-US/docs/Web/API/Window/localStorage). If you use GitHub Pages, the host [logs IP addresses for security](https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages).

**Languages**　简体中文 · 繁體中文 · English · 日本語 · 한국어 · Русский · Español · Português (Brasil) · Français · Deutsch

## Author and contributors

**[郝东春](https://github.com/lichenglicheng0057-dotcom)**　·　[Email a bug report](mailto:2088367731@qq.com)　·　[Release notes](CHANGELOG.md)

To report a problem by email or in GitHub Issues, include the version, zone, steps to reproduce it and what you expected to see. Please keep full save files out of public reports.

Want to [contribute an improvement](CONTRIBUTING.md)? We list contributors in the [credits](CONTRIBUTORS.md) in the order we first accept their work, along with the change and release. We haven’t accepted any external contributions yet.

## License

The [license](LICENSE) allows free noncommercial use. Keep the attribution and license notices when sharing the project. If you publish a modified version, identify your changes and provide the complete corresponding editable source.

For commercial use, contact the author in advance and obtain written permission and a written revenue-sharing agreement from the relevant rights holders. Game names and trademarks belong to their respective owners. This project cannot grant third-party rights.
