[![深蓝推演 · DeepBlue Sonar](assets/deepblue-github-zh.png)](https://lichenglicheng0057-dotcom.github.io/deepblue-sonar/)

# 深蓝推演｜海岛奇兵声呐行动 · 数学概率与策略的极致推演

**[立即在线使用](https://lichenglicheng0057-dotcom.github.io/deepblue-sonar/)**　·　[English](README_EN.md)　·　[离线下载](https://github.com/lichenglicheng0057-dotcom/deepblue-sonar/releases/download/v0.1.0-beta.4/DeepBlue-Sonar-v0.1.0-beta.4.html)　·　[新手图解](https://lichenglicheng0057-dotcom.github.io/deepblue-sonar/guide.html)　·　[数学原理](mathematics/README.md)　·　[反馈与贡献](CONTRIBUTING.md)

**v0.1.0-beta.4**　免费使用　·　十种语言　·　手机与电脑　·　无需登录

**刚打中一艘潜艇，手里只剩最后一枚普通弹。你会选命中率最高的那格吗？**

在《海岛奇兵》声呐行动（Boom Beach Sonar Ops）第 3 号海域，按默认配置，把 A2 记为「命中未沉」。此时 A3 的命中率是 **51.2%**，A1 只有 **46.2%**。最后一发，深蓝推演（DeepBlue Sonar）会推荐 **A1**。在符合记录的 625 种布局里，打 A1 能当场击沉潜艇的情况比打 A3 多 **52 种**。

- **一部手机就够了。** 浏览器点开就用，无需下载、登录或配置模拟器。正常联网玩，随时切回网页记结果，不用断网回档。
- **每发只推荐一格。** 选好海域，填上余弹，照着金黄色格子在游戏里投弹。打空、命中还是击沉，点一下就能看到下一发建议。投在别处也能手动选格。
- **每条线索都参与计算。** 程序只用你记录的结果，逐一排除不相符的潜艇布局。能精确计数时就数完，组合太多时用加权抽样估算。只剩一枚普通弹时，优先考虑当发击沉。

为了弄清弹药有限时该怎么选，我在研发阶段让几种策略在模拟海域里打了 **41,074 局**，共投下 **423,695 枚普通弹**。

[![我在模拟海域里浪费了42万枚炸弹，希望能帮你在游戏里少浪费几枚](assets/deepblue-420k-zh-v1.png)](https://lichenglicheng0057-dotcom.github.io/deepblue-sonar/)

**[打开深蓝推演，试试最后一枚弹该往哪儿投](https://lichenglicheng0057-dotcom.github.io/deepblue-sonar/)**

这是非官方玩家工具，未获 Supercell 认可。详见 [Supercell 玩家内容条款](https://supercell.com/en/fan-content-policy/cn/)。

## 海岛奇兵声呐行动怎么选点？

用手机或电脑浏览器[打开深蓝推演](https://lichenglicheng0057-dotcom.github.io/deepblue-sonar/)，无需安装。想离线使用，可以下载单文件网页，也可以打开源码包中的 [docs/index.html](docs/index.html)。首次打开会匹配浏览器语言，右上角可以切换。未匹配时使用英语。

1. 选择海域，填入两种余弹。点击棋盘左侧的潜艇清单，核对开局艇数和艇长。
2. 找到金黄色推荐格。最上方为 A1，沿左边向下依次是 B1、C1，沿右边向下是 A2、A3。
3. 在游戏中投弹。在助手里点「打空」「命中未沉」或「击沉」。若投在别处，先点实际落点。记错了就点已记录的格子，改结果或清除标记，余弹不变。点「撤销上一步」可恢复原记录。
4. 红弹用「红弹批量录入」。按实机结果标记各格，整批确认只扣一枚。清场进入下一海域，余弹结转。

<table>
<tr><td width="33%" align="center"><img src="assets/screenshots/zh-center.png" alt="两次打空后锁定 B2" width="300"><br><b>两次打空后锁定 B2</b></td><td width="33%" align="center"><img src="assets/screenshots/zh-hit.png" alt="沿已命中位置追击" width="300"><br><b>沿已命中位置追击</b></td><td width="33%" align="center"><img src="assets/screenshots/zh-large.png" alt="10×10 首发推荐" width="300"><br><b>10×10 首发推荐</b></td></tr>
</table>

## 两次打空，为什么 B2 反而必中？

试试第 1 号海域的默认盘。填 6 枚普通弹，先把 A1 记为打空。此时程序已经推荐 B2。为了复现实例，**手动点 C3** 再记一次打空。

| 已知结果 | 合法布局 | B2 命中率 | B2 当发击沉率 |
|---|---:|---:|---:|
| 尚未投弹 | 6 | 33.3% | 0% |
| A1 打空 | 4 | 50% | 0% |
| A1、C3 打空 | 2 | **100%** | **0%** |

唯一的潜艇长 3 格。剩下的两种摆法是中间一行和中间一列，都经过 B2。按这个模型，下一发必然命中，但它只能打中艇身第一格。

**最后一枚弹会改变选择。** 第 3 号海域默认开局，手动将 A2 记为命中未沉。剩两枚时推荐 A3，命中率为 51.2%。把余弹改成一枚，推荐会切换为 A1。当发击沉率从 19.5% 提高到 27.8%。[查看两张实测截图和 625 种布局的计数](mathematics/README.md)

## 怎么理解概率

- 假设本局潜艇位置固定，合法布局等可能，潜艇沿行列放置，不能互相贴边或贴角。默认空盘和第 1–4 号海域的默认配置使用完整布局计数。实际游戏的布局分布尚未确认。
- 大盘有投弹记录后，程序会在可行时直接计数。组合太多时，从符合记录的完整布局中加权抽样，比较各格后推荐一格。样本不够时不显示百分比。百分比只描述这一发，不能保证全局最优、实际奖励或命中结果。
- 1–13 号海域有本期实机截图依据，14–50 号默认沿用第 13 号配置，请以游戏为准。红弹仅记录可见结果，暂不预测散落和保底。10×10 盘可放大、拖动。

## 备份和换设备

展开「存档管理」并导出 JSON 文件。换浏览器、网址或设备前先在**原地址和原浏览器**备份，切勿先清空数据。在新页面导入，核对摘要。建议先备份新页面的现有进度，再确认替换。导入保留目标设备的语言。不要把完整存档贴到公开反馈区。

计算与存档保留在本机，程序不接入第三方统计。隐私模式、清理网站数据或移动本地文件可能影响保存。[本地文件的存储行为因浏览器而异](https://developer.mozilla.org/zh-CN/docs/Web/API/Window/localStorage)。若通过 GitHub Pages 访问，托管平台会[为安全目的记录访问 IP](https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages)。

**界面语言**　简体中文 · 繁體中文 · English · 日本語 · 한국어 · Русский · Español · Português (Brasil) · Français · Deutsch

## 作者与贡献榜

**[郝东春](https://github.com/lichenglicheng0057-dotcom)**　·　[反馈 Bug 或异常计算](mailto:2088367731@qq.com)　·　[更新记录](CHANGELOG.md)

欢迎通过仓库 Issues 提交可复现案例，或[参与改进](CONTRIBUTING.md)。目前尚无已采纳的外部贡献。今后按首次采纳时间列出署名、内容与版本，详见[贡献名单](CONTRIBUTORS.md)。

## 使用许可

源码公开，符合条件的非商业使用免费。分享修改版须保留署名、公开相应源码并遵守[许可全文](LICENSE)。商业使用须预先取得相关权利人书面授权并约定收益分成。游戏名称和商标归相应权利人所有，本项目的授权不涵盖第三方权利。
