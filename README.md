<p align="center">
  <img src="assets/hoverpai.png" width="100%" alt="HoverPai · 一边查资料，一边问 AI。Safari 和 ChatGPT 各占半屏，浮条提供左半屏、右半屏和还原。">
</p>

<p align="center">
  <strong>HoverPai 是一款 macOS 菜单栏分屏工具。</strong><br>
  在窗口顶部停一下，选好一侧，再点选搭档窗口。
</p>

<p align="center">
  <a href="https://github.com/WayneZhon/HoverPai/releases/download/v1.5.1-preview.1/HoverPai-1.5.1.dmg"><img src="assets/download.png" width="254" alt="下载 HoverPai 1.5.1 预览版 DMG"></a>
</p>

<p align="center">
  <strong>Apple 芯片 · macOS 14 及以上 · 免费试用 30 天</strong><br>
  <a href="https://github.com/WayneZhon/HoverPai/releases/tag/v1.5.1-preview.1">版本说明</a> ·
  <a href="GUIDE.md">安装指南</a> ·
  <a href="https://github.com/WayneZhon/HoverPai/issues/new?template=bug_report.md">反馈</a> ·
  <a href="README.en.md">English</a>
</p>

> [!IMPORTANT]
> **安装前请留意**　1.5.1 预览版仅有本地临时签名，尚未通过 Apple 公证。macOS 可能阻止打开。若被拦截，请保留系统安全设置，等待签名并公证的版本。当前安装包不支持 Intel Mac。

**从 TileFlow 升级**　请先退出 TileFlow，再打开 HoverPai。原有许可、试用进度和分屏偏好会沿用。若窗口无法移动，请[检查辅助功能授权](GUIDE.md#access)。

## 快捷浮条 · 鼠标停一下，选左边或右边

<p><img src="assets/quickbar.png" width="100%" alt="悬停呼出快捷浮条，提供左半屏、右半屏和还原三个按钮。"></p>

鼠标移到当前窗口**标题栏的任意位置**，停约 0.18 秒，浮条就在指针附近出现。点「左半屏」或「右半屏」摆好窗口，想撤回就点「还原」。

## 分屏偏好 · 整个窗口都能触发

打开 **分屏偏好 → 快捷浮条 → 触发位置**，选「整个窗口」。在正文区停稳约 0.6 秒就能分屏，无需把鼠标移到窗口顶部。

<p><img src="assets/preferences.png" width="100%" alt="分屏偏好中的快捷浮条。选中整个窗口和标准 600 毫秒，下方可直接试用浮条。"></p>

- **触发范围**　可选整条标题栏、整个窗口或仅中间。默认使用整条标题栏。
- **停留时间**　可选快速、标准或稍慢。在下方虚线区域里就能试手感。
- **临时隐藏**　按住 <kbd>Control</kbd> 隐藏浮条。点击正文、滚动或拖动也会收起。

## 智能配对 · 浏览器靠左，ChatGPT 靠右

1. 选中 ChatGPT，在浮条上点 **右半屏**。
2. 在「选择左侧窗口」里点选浏览器的具体页面，两扇窗口默认各占一半。只用一侧时，按 <kbd>Esc</kbd> 收起列表。
3. 拖动两窗相邻的边缘，一边变宽，另一边跟着变窄。

<p><img src="assets/pair-demo.webp" width="100%" alt="示例窗口演示。在 ChatGPT 标题栏呼出快捷浮条，点右半屏，再选 Safari 的开发文档，完成左右分屏。"></p>

在「分屏偏好 → 智能配对」里，可以为浏览器、办公聊天、AI 和开发工具分别指定推荐方向。手动选择优先。 [查看静态步骤](GUIDE.md#pair)

## 调整比例，记住常用搭档

<p><img src="assets/extras.png" width="100%" alt="左右各半放不下时建议 60/40，配对成功可存为搭档，显示器变化后可恢复布局。"></p>

- **建议比例**　如果应用有最小宽度限制，HoverPai 会在有合适方案时建议其他比例，由你确认后调整。
- **常用搭档**　配对后点「存为搭档」。同一个笔记窗口可以分别搭配视频和 AI 工具。
- **恢复布局**　唤醒或重连显示器后，已保存的布局出现明显错位时，可以按提示恢复。

## 单窗、组合与工作区

<p><img src="assets/layouts.png" width="100%" alt="菜单栏面板。从左到右分别是深色单窗布局、三窗比例设置、常用搭档和已存工作区。"></p>

- **单窗**　从菜单栏选择半屏、四角、三分之一、居中、临时置顶或移动到另一块屏幕。
- **组合**　同时安排 2 到 5 个窗口，选好比例和顺序，点「应用布局」。
- **工作区**　保存一组窗口的位置，下次打开对应窗口后恢复。只整理当前桌面已打开且能识别的窗口。
- **默认位置**　在分屏偏好中为应用记住窗口位置和大小。支持的应用下次启动或新建窗口时会沿用。

## 第一次使用

把 HoverPai 拖进「应用程序」并打开。点「开始 30 天试用」，按提示在「系统设置 → 隐私与安全性 → 辅助功能」允许 HoverPai 控制窗口。回到「快速上手」点 **试排两个窗口**，练习窗口会自动分屏、还原并关闭。

<details>
<summary><strong>已经开启辅助功能，为什么窗口没移动？</strong></summary>

先退出 macOS 原生全屏。若「快速上手」仍显示等待授权，请退出并重新打开 HoverPai。升级后旧授权可能失效，详见[授权排查](GUIDE.md#access)。

</details>

<details>
<summary><strong>试用、激活和隐私</strong></summary>

试用从点击开始时起算 30 天，所有分屏功能均可用，无需注册，到期不会自动扣费。已有许可可[直接激活](GUIDE.md#license)。目前暂无公开购买渠道。

分屏和许可验证在本机完成。工作区保存应用标识、相对位置、显示器摘要及加盐的标题或文档摘要，不保存原始标题、文档路径或窗口截图。[了解本机数据](GUIDE.md#privacy)

</details>

需要帮助时，先看[图文指南](GUIDE.md)，也可以[提交问题](https://github.com/WayneZhon/HoverPai/issues/new?template=bug_report.md)。请勿公开激活码、订单信息或含有私人内容的截图。

本仓库用于发布安装包、使用指南及收集反馈。请从 **Releases** 下载 `.dmg`，GitHub 自动生成的源码压缩包仅包含本仓库的公开资料。
