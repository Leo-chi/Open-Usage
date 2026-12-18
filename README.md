# AI 用量表 · Open Usage

在 Mac 菜单栏就能看到 Codex 还剩多少额度、什么时候重置，以及 DeepSeek 账户里还有多少钱。

这是一个非官方定制版。我根据自己每天使用 Codex 和 DeepSeek 的习惯，在原版基础上做了不小的改动。

- 点击菜单栏指标，面板会在点击位置下方展开。底部增加了刷新按钮，点一下就能重新查询。
- 新增 DeepSeek 余额查询。填入自己的 API Key 后，人民币和美元余额分别显示。
- 简化了 Codex 周额度的显示，去掉使用节奏提示。暂时关闭某项指标时保留星标，重新开启后就能恢复。

原有的额度和重置时间查询、指标排序和菜单栏固定功能也都保留了。

## 安装

适用于 Apple 芯片 Mac，需 macOS 15 或更高版本。从 [Releases](https://github.com/Leo-chi/Open-Usage/releases) 下载 DMG，打开后将「AI 用量表.app」拖入「应用程序」。此版本采用本地临时签名，未经 Apple 公证，首次打开时 macOS 可能会阻止运行。

基于 Robin Ebers 的 [OpenUsage v0.7.15](https://github.com/robinebers/openusage/tree/v0.7.15) 开发，原项目采用 MIT 许可。

---

# AI 用量表 · Open Usage

See how much Codex quota you have left, when it resets, and how much money remains in your DeepSeek account, right in the Mac menu bar.

This is an unofficial fork. I made substantial changes to fit how I use Codex and DeepSeek every day.

- The panel opens below the menu bar metric you click. A new refresh button at the bottom lets you check usage on demand.
- You can now enter your own DeepSeek API key to see CNY and USD balances separately.
- The weekly Codex quota no longer shows a pacing note. Turning a metric off preserves its star so it returns when you re-enable it.

You can still check quotas and reset times, reorder metrics, and pin favorites to the menu bar.

## Installation

Requires an Apple silicon Mac running macOS 15 or later. Download the DMG from [Releases](https://github.com/Leo-chi/Open-Usage/releases), open it, and drag **AI 用量表.app** into Applications. This build is ad hoc signed and has not been notarized by Apple. macOS may block the first launch.

Based on Robin Ebers’ [OpenUsage v0.7.15](https://github.com/robinebers/openusage/tree/v0.7.15), distributed under the MIT License.
