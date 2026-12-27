# 更新记录 · Changelog

## v0.1.0-beta.4 · 2026-12-27 · 更正旧标记 / Edit recorded results

- 在普通弹模式下点已记录的格子，可改为「打空」「命中未沉」「击沉」或清除标记。更正和清除都不改变余弹。确认后重新推演，点「撤销上一步」可恢复更正前的盘面。
- 如果更正与其他记录冲突，或无法核实更正后的布局，页面会保留原记录并提示核对。红弹继续按批次录入。
- 沿用 beta.3 的选点算法和格式 2 存档。更换离线文件前，请先在旧版「存档管理」中导出 JSON，必要时在新版导入。

- In standard bomb mode, tap a marked cell to change the result to **Miss**, **Hit, not sunk** or **Sunk**, or clear the mark. Your bomb counts stay the same. The app recalculates the recommendation after the edit. **Undo** restores the previous board.
- If an edit conflicts with other records or the resulting layout cannot be verified, the app keeps the original record and prompts you to check it. Red bomb results are still entered in batches.
- This release uses the beta.3 targeting algorithm and supports format 2 saves. Before switching offline files, export a JSON backup under **Manage saves** and import it into the new file if needed.

## v0.1.0-beta.3 · 2026-12-27 · 普通弹选点 / Standard bomb targeting

- 默认开局按完整舰队的合法布局精确计数。以第 5 号海域为例，首发推荐从 D4 改为 A4。按模型计算，两格的命中率分别为 20.37% 和 32.42%。
- 记录投弹结果或调整艇数后，程序根据当前盘面重新推荐一格。组合过多时按完整布局加权抽样，样本不足时隐藏百分比。只剩一枚普通弹时优先考虑当发击沉。
- 红弹用于批量记录结果。第 14–50 号海域使用第 13 号预设。沿用格式 2 存档。更换离线文件前，请先在旧版「存档管理」中导出 JSON，必要时在新版导入。

- Default openings now use exact counts of legal fleet layouts. In zone 5, the first recommendation moves from D4 to A4. The model gives these cells hit probabilities of 20.37% and 32.42%, respectively.
- The app recalculates a single recommendation after each result or fleet change. For large sets of possible layouts, it uses weighted samples of complete fleets and hides percentages when the sample is too small. With one standard bomb left, it prioritizes the chance of sinking a submarine on that shot.
- Red bombs support batch entry of results. Zones 14–50 use the zone 13 preset. Format 2 saves are supported. Before switching offline files, export a JSON backup under **Manage saves** and import it into the new file if needed.

## v0.1.0-beta.2 · 2026-12-27 · 页头署名 / Author credit

- 网页版和离线版都在「深蓝推演」标题下显示「© 郝东春」。联网时点击署名，可在新标签页打开[作者的 GitHub 主页](https://github.com/lichenglicheng0057-dotcom)。使用说明底部保留项目链接、版本号和反馈邮箱。
- 沿用版本 2 存档。升级离线版前，请在旧文件中导出 JSON 备份。打开新文件后，若进度没有自动显示，请在「存档管理」中导入并核对。
- 适用范围沿用首版。大盘概率为估算值，红弹只记录结果，14–50 号海域沿用第 13 号预设。

- The web app and standalone HTML now display “© 郝东春” below the title. Tap the name while online to open the [author’s GitHub profile](https://github.com/lichenglicheng0057-dotcom) in a new tab. The help section includes the repository link, version and feedback address.
- This release supports format 2 saves. Export a JSON backup before switching offline files. If your progress is missing in the new file, import the backup under **Manage saves** and check the preview.
- Large-board probabilities are estimates. Red bombs support result entry only. Zones 14–50 use the zone 13 preset.

## v0.1.0-beta.1 · 2026-12-26 · 首轮公开测试版 / Public beta

**首次试用**　选择海域，填写余弹，根据实机投弹结果更新棋盘。推荐区会同时给出命中和当发击沉概率。普通弹只剩一枚时优先比较击沉得分。

- 1–50 号海域、可调艇数、清场后推进、余弹结转、撤销与标记纠正。
- 普通弹推荐、红弹批量记录、10×10 棋盘放大和拖动。
- 十种界面语言。保存语言偏好，切换时保留盘面。
- 支持导入、导出 JSON 备份。现有版本 2 进度沿用原存储键，换网址前请先备份。程序版本号与存档格式版本各自独立。
- 已知限制包括红弹仅记录结果，14–50 号海域沿用 13 号预设。大盘概率为估算，样本不足时可能不显示概率。各浏览器对离线文件的本地存储支持不同。

**First use**　Select a zone, enter your inventory and record the outcomes you see in the game. The suggested cell has separate hit and immediate sink estimates. With one standard bomb left, the sink score takes priority.

- Zones 1–50, editable fleets, automatic advance, inventory carryover, undo and mark correction.
- Standard-shot suggestions, batch entry for red bombs, zoom and pan on 10×10 boards.
- Ten interface languages with a separate language preference. Switching keeps the position intact.
- JSON import and export. Existing format-2 saves use the same storage key. Export before changing sites. App and save format versions are independent.
- Limitations include result entry only for red bombs and zone 13 presets for zones 14–50. Large-board probabilities are estimates and may be withheld when samples are insufficient. Local file storage varies by browser.

[作者与贡献者 / Credits](CONTRIBUTORS.md) · [反馈 / Feedback](CONTRIBUTING.md)
