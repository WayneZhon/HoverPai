<p align="center">
  <img src="assets/tileflow.png" width="100%" alt="TileFlow · 一边查资料，一边问 AI。Safari 和 ChatGPT 各占半屏，浮条提供左半屏、右半屏和还原。">
</p>

<p align="center">
  <strong>TileFlow 是一款 macOS 菜单栏分屏工具。</strong><br>
  在窗口顶部停一下，选好一侧，再点选搭档窗口。
</p>

<p align="center">
  <a href="https://github.com/WayneZhon/TileFlow/releases/download/v1.5.0-preview.1/TileFlow-1.5.dmg"><img src="assets/download.png" width="254" alt="下载 TileFlow 1.5 预览版 DMG"></a>
</p>

<p align="center">
  <strong>Apple 芯片 · macOS 14 及以上 · 免费试用 30 天</strong><br>
  <a href="https://github.com/WayneZhon/TileFlow/releases/tag/v1.5.0-preview.1">版本说明</a> ·
  <a href="GUIDE.md">安装指南</a> ·
  <a href="https://github.com/WayneZhon/TileFlow/issues/new?template=bug_report.md">反馈</a> ·
  <a href="README.en.md">English</a>
</p>

> [!IMPORTANT]
> **安装前请留意**　1.5 是首个公开预览版，仅有本地临时签名，尚未通过 Apple 公证。macOS 可能阻止打开。若被拦截，请保留系统安全设置，等待签名并公证的版本。当前安装包不支持 Intel Mac。

## 让 ChatGPT 靠右，浏览器靠左

1. 点一下 ChatGPT 窗口，把鼠标移到**标题栏任意位置**，稍停就会出现快捷浮条。
2. 点 **右半屏**，再从「选择左侧窗口」里点选浏览器。默认各占一半。
3. 只想放好 ChatGPT 就按 <kbd>Esc</kbd> 收起候选列表。想撤回时，再次呼出浮条，点 **还原**。

<img src="assets/pair-demo.webp" width="100%" alt="分屏步骤示意。鼠标在 ChatGPT 标题栏停留，点击右半屏，再选择左侧的 Safari 开发文档。配对完成后可存为搭档。">

<sub>示例窗口 · TileFlow 1.5 实际面板 · <a href="GUIDE.md#pair">查看静态步骤</a></sub>

## 从两扇窗口到一整套工作区

<p><img src="assets/layouts.png" width="100%" alt="TileFlow 菜单栏面板。从左到右分别是深色单窗布局、三窗比例设置、常用搭档和已存工作区。"></p>

- **边看边写**　拖动两个窗口之间的边缘，另一侧跟着调整。遇到窗口最小尺寸限制时，按提示尝试合适的比例。
- **浏览器靠左，工具靠右**　浮条会为浏览器、办公聊天和 AI 工具提示推荐方向。你也可以在「分屏偏好 → 智能配对」里逐个指定。
- **三到五窗一起排**　点菜单栏双栏图标，打开「组合」，选窗口、比例和顺序，再点「应用布局」。
- **下次接着用**　配对后点「存为搭档」。下次打开这两个窗口，在「工作区 → 常用搭档」里恢复。工作区只整理当前桌面已打开、能识别的窗口。

## 第一次使用

把 TileFlow 拖进「应用程序」并打开。点「开始 30 天试用」，按提示在「系统设置 → 隐私与安全性 → 辅助功能」允许 TileFlow 控制窗口。回到「快速上手」点 **试排两个窗口**，练习窗口会自动分屏、还原并关闭。

<details>
<summary><strong>如何让整个窗口都能呼出浮条？</strong></summary>

打开「分屏偏好 → 快捷浮条 → 触发位置」，选择「整个窗口」。默认速度下，鼠标在正文区停稳约 0.6 秒就会显示。按住 <kbd>Control</kbd> 可暂时隐藏。

</details>

<details>
<summary><strong>已经开启辅助功能，为什么窗口没移动？</strong></summary>

先退出 macOS 原生全屏。若「快速上手」仍显示等待授权，请退出并重新打开 TileFlow。升级后旧授权可能失效，详见[授权排查](GUIDE.md#access)。

</details>

<details>
<summary><strong>试用、激活和隐私</strong></summary>

试用从点击开始时起算 30 天，所有分屏功能均可用，无需注册，到期不会自动扣费。已有许可可[直接激活](GUIDE.md#license)。目前暂无公开购买渠道。

分屏和许可验证在本机完成。工作区保存应用标识、相对位置、显示器摘要及加盐的标题或文档摘要，不保存原始标题、文档路径或窗口截图。[了解本机数据](GUIDE.md#privacy)

</details>

需要帮助时，先看[图文指南](GUIDE.md)，也可以[提交问题](https://github.com/WayneZhon/TileFlow/issues/new?template=bug_report.md)。请勿公开激活码、订单信息或含有私人内容的截图。

本仓库用于发布安装包、使用指南及收集反馈。请从 **Releases** 下载 `.dmg`，GitHub 自动生成的源码压缩包仅包含本仓库的公开资料。
