# HoverPai Lab 1.6.3 使用指南

[回到首页](README.md) · [English](GUIDE.en.md) · [先在网页上试](https://www.hovpai.com/#demo) · [原版 1.5.2 指南](https://github.com/WayneZhon/HoverPai/blob/v1.5.2-preview.1/GUIDE.md)

[安装](#install) · [首次配对](#pair) · [浮条与快捷键](#layouts) · [登录启动](#login) · [更新](#updates) · [排查问题](#access) · [许可](#license) · [隐私](#privacy)

<a id="install"></a>

## 安装或升级

仅适用于 **Apple 芯片的 Mac，macOS 14 及以上**。应用使用简体中文。网站和本指南提供中英文。

> [!IMPORTANT]
> Lab 是独立的预览版，使用临时签名，尚无 Developer ID 签名和 Apple 公证。若 macOS 阻止打开，请保留系统安全设置，继续使用可用版本或[网页练习](https://www.hovpai.com/#demo)。

1. 在[版本页面](https://github.com/WayneZhon/HoverPai/releases/tag/v1.6.3-preview.1)的 Assets 下载 `HoverPai-Lab-1.6.3-preview.1-arm64.dmg`。GitHub 自动生成的 Source code 压缩包只含公开文档和素材。
2. 退出其他版本。保留原来的安装包或备份应用，再把 **HoverPai Lab** 拖到「应用程序」。从那里打开，别在磁盘映像里运行。
3. 首次启动进入「快速上手」。以后可右键点击 Mac 菜单栏的 HoverPai 图标，再选「快速上手」。左键打开分屏面板。

<details>
<summary>校验文件、旧版共存和回退</summary>

把 DMG 和同一版本的 `.dmg.sha256` 文件放在同一目录。打开终端，进入这个目录，运行下面的命令。未修改文件名时应看到 `OK`。

```sh
shasum -a 256 -c HoverPai-Lab-1.6.3-preview.1-arm64.dmg.sha256
```

- **已有 1.6.x Lab**　偏好、收藏和试用进度沿用 Lab 的本地数据。临时签名发生变化，升级后请复核[辅助功能](#access)。
- **已有原版 HoverPai 1.5.2**　Lab 使用单独的数据与应用名称。保留原应用即可，每次只运行一个版本，也只为常用的那个版本设置登录启动。
- **想切回去**　先退出 Lab。使用原版时直接打开原应用。回退 Lab 时从你保留的安装包恢复原来的 Lab，再复核权限。不要删除偏好或许可数据。

</details>

<a id="pair"></a>

## 让资料靠左，ChatGPT 靠右

### 用示例练一次

打开 **快速上手 → 互动体验**。点「看演示」看一遍，或直接拖动冰岛照片上方的 Safari 标题栏。小桌面不够大就点「放大体验」，当前步骤会保留。这个练习可以离线使用，试用和辅助功能都可以稍后再决定。

<a href="https://www.hovpai.com/#demo"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/lab-quickstart-dark.webp"><img src="assets/lab-quickstart.webp" width="100%" alt="快速上手中的七步示例，下面是试用和登录启动两个独立选项"></picture></a>

拖到左边缘 → 看清预览 → 松手 → 选择 ChatGPT → 拖中线 → 点「去开会」→ 点右上角「搭档」。示例里的会议和草稿只在练习桌面中，重来会清空示例内容。

### 换成真实窗口

1. 先打开两扇可调整大小的普通窗口，放在同一桌面。回到「快速上手」，主动开始 **30 天试用**，或[导入许可](#license)。
2. 点「打开系统设置」，在 **隐私与安全性 → 辅助功能** 中开启 **HoverPai Lab**。这项权限允许它识别和调整其他应用的窗口，请只授权你信任的应用。
3. 回到应用点「自动试排」。看到 **已验证分屏和还原**，表示临时窗口已排好并恢复。想自己控制位置，可以点「亲手拖一拖」打开三扇练习窗，约三分钟后自动关闭。

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/lab-ready-dark.webp"><img src="assets/lab-ready.webp" width="720" alt="授权完成后，快速上手显示亲手拖一拖和自动试排两个入口。"></picture>

4. 选中 Safari，把标题栏拖到屏幕左侧，看到轮廓后松手。也可以直接在 ChatGPT 的标题栏停一下，点「右半屏」。
5. 从对侧列表里点选具体窗口。若打开了多扇同一应用的窗口，请按标题确认。若只想排一个窗口，按 <kbd>Esc</kbd> 关闭建议。分屏后未出现列表，可检查 **分屏偏好 → 智能配对** 和候选窗口是否可用。
6. 配对成功时会有短暂眨眼反馈。把鼠标移到两窗接缝的中点，拖动把手改变两边宽度。窗口有最小尺寸限制，放不下时可以改用上下分屏。

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/lab-paired-dark.webp"><img src="assets/lab-paired.webp" width="450" alt="配对后的提示，可以收藏搭档或还原。"></picture>

### 暂时离开、回来或撤销

| 想做什么 | 在哪里操作 |
| --- | --- |
| 开完会回到刚才一组 | 左键点菜单栏「搭档」。最近一组在本次运行内有效。 |
| 以后固定用六四比例 | 调好后点「收藏搭档」。收藏后再临时调整，召回仍用收藏比例。右键点「搭档」可主动更新收藏。 |
| 撤销刚才的调整 | 拖动中按 Esc 取消。已松手可双击中线把手，或右键点「搭档」选「撤销比例调整」。 |
| 恢复分屏前的位置 | 配对后点「还原」，或在可用时右键点「搭档」选「整组还原」。 |
| 保存更多窗口 | 在「工作区」里保存布局。恢复前先打开所需窗口，切到相应桌面。同名窗口无法区分时先确认目标。 |

睡眠唤醒、外接屏重连后，由你主动点击恢复。HoverPai 不会代你重新打开关闭的文件，也不会找回已关闭的浏览器标签。

<a id="layouts"></a>

## 浮条、自由组合和快捷键

[<picture><source media="(prefers-color-scheme: dark)" srcset="assets/lab-quickbar-dark.webp"><img width="340" src="assets/lab-quickbar.webp" alt="浮条上的左半屏、右半屏、还原和网格按钮"></picture>](https://www.hovpai.com/#demo-hover)

**快捷浮条**　默认在整条标题栏任意位置停约 0.18 秒。进「分屏偏好 → 快捷浮条」，可改为「整个窗口」或「仅中间」。整个窗口的标准等待时间约为 0.6 秒。指向右侧网格可挑更多位置。

**一大两小**　拖动时瞄准上方布局条里的小格，出现预览后松手。每次放当前一扇窗。先把主窗放在左半屏，再把另外两扇分别放在右上和右下。先摆小窗也可以。想反过来摆，[在网页上点「左右换边」](https://www.hovpai.com/#demo-three)。

[![拖进布局条的右上格，预览右上四分之一](assets/lab-target.webp)](https://www.hovpai.com/#demo-three)

**减少误触**　在「分屏偏好 → 布局与拖动」选直接吸附、按住 Option 或关闭拖边。拖动时按住 <kbd>Control</kbd> 可自由移动。可单独设置顶部布局条、间距和联动调整。眨眼反馈在「智能配对」里关闭。

| 默认按住 <kbd>⌃ Control</kbd> + <kbd>⌥ Option</kbd> + <kbd>⇧ Shift</kbd> | 功能 |
| --- | --- |
| ←　→　↑　↓ | 左、右、上、下半屏 |
| U　I　J　K | 左上、右上、左下、右下 |
| D　F　G | 左、中、右三分之一 |
| E　R　T | 左、中、右三分之二 |
| Return　C　Delete | 最大化、居中、还原 |
| [　] | 上一台、下一台显示器 |

在「快捷键」可更改按键或关闭预设。若已切换预设，请以应用里显示的组合键为准。

<a id="login"></a>

## 登录 Mac 时启动

「快速上手」中，选择 **允许启动** 才会申请登录项。暂时不需要就点 **暂不开启**。跳过不影响手动启动和分屏。之后会显示为开关，也可在 **分屏偏好 → 启动与忽略** 中修改。

若出现 **前往允许**，说明还在等系统批准。点它前往系统「登录项」，核对 HoverPai Lab 的开关。也可点「取消申请」。登录时应用留在菜单栏。登录项和辅助功能各自独立。

<img src="assets/lab-startup.webp" width="700" alt="深色模式，辅助功能已经开启，登录项仍在等待系统批准。">

<a id="updates"></a>

## 发现新版本

左键打开菜单栏面板，点底部的 **检查更新…**。Lab 新安装默认关闭自动检查。打开「自动检查」后，运行期间约每 24 小时查一次，发现新版本时菜单栏出现蓝点。点版本链接看 GitHub 发布记录，包含预览版。由你决定何时下载安装。

也可以在 [GitHub](https://github.com/WayneZhon/HoverPai) 选择 **Watch → Custom → Releases**。收到通知后先核对是 Lab 还是原版。

<a id="access"></a>

## 遇到问题，先检查这几项

| 现象 | 下一步 |
| --- | --- |
| 已开启辅助功能，仍然提示等待 | 确认从「应用程序」打开的是 HoverPai Lab。退出再打开，点「辅助功能已经开启，仍然无法分屏？」。若升级导致旧记录失效，由你在辅助功能中只移除旧的 Lab 记录，重新添加 `/Applications/HoverPai Lab.app`，再点「自动试排」。 |
| 有浮条，拖动却没有框 | 检查「布局与拖动」的拖边模式、Option、顶部布局条及「启动与忽略」。Magnet 运行时，默认会暂停边缘吸附和经典预设快捷键。多个工具同时接管时，先只留一个拖边入口。 |
| 浮条没有出现 | 先选中普通、可缩放的前台窗口，停在标题栏空白处。检查快捷浮条开关及忽略应用。原生全屏、弹窗和部分特殊窗口可能无法移动。 |
| 某个窗口不按预览落位 | 先试临时练习窗，再换到目标应用的普通窗口。记录应用版本、桌面、外屏方向和间距。若应用限制最小宽度，试试更宽的布局。 |
| 更新检查失败 | 确认 GitHub 可访问，稍后重试，或直接查看[发布记录](https://github.com/WayneZhon/HoverPai/releases)。 |

<a id="license"></a>

## 试用与激活

手动开始试用后可用 30 天，无需账户，到期不扣款。**尚未开售**。请勿向第三方付款。

已有许可时打开「管理许可证」。粘贴完整激活码，或点「从文件导入…」选择文本文件，然后点「激活此 Mac」。妥善保留原始许可文件。停用此 Mac 只移除本机许可，不会重置试用。

<a id="privacy"></a>

## 哪些信息会离开 Mac

- 示例练习仅使用示例内容。网页上的收藏只用于本页演示，不会同步到 Mac 应用。
- 操作真实窗口时，辅助功能用于识别和移动窗口。选择搭档会显示候选标题。工作区和试用、许可信息保存在本机。分屏与许可校验可离线完成。
- 检查更新时会访问 GitHub 的公开发布记录。主动点「查看购买方式」时会查询官网的商品信息。请勿在公开反馈中附带激活码、订单或私人截图。

[反馈问题](https://github.com/WayneZhon/HoverPai/issues/new?template=bug_report.md) · [回到首页](README.md) · [English guide](GUIDE.en.md)
