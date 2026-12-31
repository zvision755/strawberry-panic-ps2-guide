# 《惊爆草莓》PS2 单对全收集攻略（Strawberry Panic! / SLPS-25612）

三位主角 × 九位攻略对象，共 27 对，每对一篇 **一图流**＋文字版。从空记忆卡开始照做，拿满这一对的 CG、场景回想和结局，顺带拿齐草莓检查里这一对的百合事件。

**网页版（推荐）**：[zvision.uk](https://zvision.uk/guides/strawberry-panic-ps2/) · [GitHub Pages](https://zvision755.github.io/strawberry-panic-ps2-guide/)

版本 **2.0.0**（2026-12-29）　更新记录：[CHANGELOG.md](CHANGELOG.md)

## 组合一览

| 攻略对象 | 主角 渚砂 | 主角 光莉 | 主角 绊奈 |
|---|---|---|---|
| 静马 | [渚砂×静马](nagisa-shizuma/README.md) | [光莉×静马](hikari-shizuma/README.md) | [绊奈×静马](kizuna-shizuma/README.md) |
| 千代 | [渚砂×千代](nagisa-chiyo/README.md) | [光莉×千代](hikari-chiyo/README.md) | [绊奈×千代](kizuna-chiyo/README.md) |
| 玉青 | [渚砂×玉青](nagisa-tamao/README.md) | [光莉×玉青](hikari-tamao/README.md) | [绊奈×玉青](kizuna-tamao/README.md) |
| 天音 | [渚砂×天音](nagisa-amane/README.md) | [光莉×天音](hikari-amane/README.md) | [绊奈×天音](kizuna-amane/README.md) |
| 蕾 | [渚砂×蕾](nagisa-tsubomi/README.md) | [光莉×蕾](hikari-tsubomi/README.md) | [绊奈×蕾](kizuna-tsubomi/README.md) |
| 夜夜 | [渚砂×夜夜](nagisa-yaya/README.md) | [光莉×夜夜](hikari-yaya/README.md) | [绊奈×夜夜](kizuna-yaya/README.md) |
| 千华留 | [渚砂×千华留](nagisa-chikaru/README.md) | [光莉×千华留](hikari-chikaru/README.md) | [绊奈×千华留](kizuna-chikaru/README.md) |
| 笼女 | [渚砂×笼女](nagisa-kagome/README.md) | [光莉×笼女](hikari-kagome/README.md) | [绊奈×笼女](kizuna-kagome/README.md) |
| 柠檬 | [渚砂×柠檬](nagisa-remon/README.md) | [光莉×柠檬](hikari-remon/README.md) | [绊奈×柠檬](kizuna-remon/README.md) |

## 说明

- 适用于中文汉化版（选项与台词取自汉化版画面）。全部用女孩模式。
- 只写操作，不写剧情；图为程序绘制，不含游戏 CG 或截图。本仓库不含游戏本体、剧本、图像等任何游戏资源。
- 别的攻略对象的 CG／场景回想尽量不解锁，避不开的少数例外写在各篇的查漏清单里。
- 全部 27 篇都在模拟器上由程序从空记忆卡按本攻略的走法跑通并核对过解锁结果，**尚未在实机上测试**。时长按快进估算；路线为启发式搜索，不保证理论最短。
- v1.x 的旧攻略并不是真正的全收集，已撤下（仍在提交历史里）。日文版暂无。

## 求解原始结果与录制配置

`play/`（游玩版）是求解器的原始输出备份，`record/` 是当前实际使用的逐段视频录制配置文件（均为纯数据 JSON，不含 `.ps2` 记忆卡或任何游戏资源）。

| 目录 | 说明 |
|---|---|
| `play/` | 从新记忆卡起达成该对的全收集（27 份原始求解结果，本攻略由它生成） |
| `record/` | 当前实录使用的 **153 份逐段视频录制配置文件**（`144` 份单配对分段含 `671` 个写卡检查点、`3` 份共通序章、`6` 份特殊结局，总索引见 [`record/manifest.json`](record/manifest.json)）。旧版 27 份录制版原始求解结果已作废替换（仍在提交历史里）。 |

字段说明：`play/` 中 `protag` 为主角（0 渚砂、1 光莉、2 绊奈），`target` 为对象编号，`runs` 为各条走法（`parent`、`fork`、`save` 表示从哪一条的哪一步分出、读哪里的存档），`at` 为剧本位置（剧本号、标签、行号）；`record/` 中每份 `video-*.json` 记录该段视频的 `protag`/`target`/`runs`、开录前 `before`、每次写卡检查点 `checkpoints`、段末 `after` 与配套起点卡哈希 `input_card_sha256` 等预期状态。

## 纠错与反馈

- 攻略纠错：[GitHub Issues](https://github.com/zvision755/strawberry-panic-ps2-guide/issues/new/choose)，或邮件 [zvision755@gmail.com](mailto:zvision755@gmail.com)，或 B站私信 浅蓝小鱼（UID：357983019）（请不要在视频评论区反馈）。
- 请写明：组合、第几段、游戏里的时间、攻略写的内容、实际结果，能附截图更好。
- **汉化补丁本身的问题**（文字错误、乱码、卡死等）请不要提交到本仓库，请按汉化补丁附带的《问题反馈模板》通过 B站私信反馈。

本攻略为非官方的玩家攻略，游戏名称、角色名称等归各自权利人所有。本仓库由作者本地项目中的程序生成，纠错请提交 Issue，不要直接改文件。
