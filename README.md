<p align="center"><strong>简体中文</strong>　·　<a href="README.en.md">English</a></p>

<h1 align="center">HoverPai for Mac</h1>
<p align="center"><strong>在窗口上停一下，选好左右，再点一个搭档。</strong><br>把浏览器和 ChatGPT 排成一对。拖动中线，两边一起调整。</p>

<p align="center">
  <a href="https://github.com/WayneZhon/HoverPai/releases/download/v1.5.2-preview.1/HoverPai-1.5.2.dmg"><img width="254" src="assets/download.png" alt="下载 HoverPai 1.5.2 安装包"></a>
  <a href="https://www.hovpai.com/#features"><img width="254" src="assets/try.png" alt="打开官网，直接试排窗口"></a>
</p>
<p align="center">Apple 芯片 · macOS 14+ · 30 天免费试用 · 简体中文界面<br>
  <a href="GUIDE.md">安装与升级</a> · <a href="https://github.com/WayneZhon/HoverPai/releases/tag/v1.5.2-preview.1">1.5.2 预览版与校验值</a> · <a href="https://www.hovpai.com/">官网</a> · <a href="https://github.com/WayneZhon/HoverPai/issues/new?template=bug_report.md">反馈</a>
</p>

<p align="center">
 <a href="https://www.hovpai.com/#demo"><img src="assets/demo-zh.gif" width="800" alt="5 秒演示。悬停后把 ChatGPT 放到右半屏，在左侧选 Safari，拖动中线调整两窗比例。"></a><br>
 <a href="https://www.hovpai.com/#demo">自己拖动分屏线</a>　·　<a href="https://www.hovpai.com/assets/demo-5s.mp4">播放 5 秒有声演示</a>　·　<a href="GUIDE.md#pair">查看分步截图</a>
</p>

> [!IMPORTANT]
> 本预览版采用临时签名，尚未通过 Apple 公证，暂不支持 Intel Mac。若 macOS 阻止打开，请保留现有安全设置，等待正式签名并公证的版本。

## 点一个功能，直接试

以下链接会在官网打开对应面板，只操作示例窗口，无需安装或授权。

| 你想做什么 | 打开演示后试一试 |
| --- | --- |
| [单窗布局](https://www.hovpai.com/#features-single) | 把 ChatGPT 放到右半屏、左上角或中间三分之一，再点「还原」。 |
| [组合布局](https://www.hovpai.com/#features-combo) | 从两窗切到五窗。试试三窗的 25 / 50 / 25，再对调首尾。 |
| [快捷浮条](https://www.hovpai.com/#features-float) | 选择「整个窗口」，在正文停一下，点浮条上的「右半屏」。 |
| [智能配对](https://www.hovpai.com/#features-pair) | 让浏览器靠左，AI 靠右。试着互换位置，再调窗口间距。 |
| [常用搭档](https://www.hovpai.com/#features-saved) | 在已保存的组合间切换，看看应用顺序和宽度怎么恢复。 |
| [工作区](https://www.hovpai.com/#layouts) | 切换浏览与 AI、专注开发、四窗协作三种桌面。 |

### 鼠标不用回到标题栏中间

默认在整条标题栏停留约 **0.18 秒** 就能调出浮条。想在正文里操作，打开 **分屏偏好 → 快捷浮条 → 触发位置**，选「整个窗口」。标准停留时间是 **0.6 秒**，也可选快速或稍慢。按住 <kbd>Control</kbd> 暂时隐藏。

<a href="https://www.hovpai.com/#features-float"><img src="assets/float-zh.png" width="100%" alt="点击试用浮条。左侧选择触发区域与停留时间，右侧旅行手记的正文上出现左半屏、右半屏、还原。"></a>

<details>
<summary>展开查看 Mac 版的浮条和分屏偏好</summary>

<img src="assets/quickbar.png" width="100%" alt="原生快捷分屏条。">
<img src="assets/preferences.png" width="100%" alt="整窗触发和标准停留时间设置。">

</details>

### 一边查资料，一边写，一边问 AI

给中间的主窗口留一半空间，左右各放一份参考资料。双窗和三窗可调比例，四窗和五窗可换顺序。窗口太窄时，HoverPai 会在有可用方案时建议其他比例，由你确认。

<a href="https://www.hovpai.com/#features-combo"><img src="assets/combo-zh.png" width="100%" alt="点击试排三窗。Safari、ChatGPT 和备忘录按 25%、50%、25% 排列。"></a>

- **常用搭档**　配对后点「存为搭档」。同一个笔记窗口可以分别搭配浏览器和 AI。
- **工作区**　保存多窗的位置和大小。重新打开对应窗口后，一键恢复。显示器重连或唤醒后如有明显错位，可按提示重新排列。
- **默认位置**　为应用记住窗口的位置和大小。支持的应用启动或新建窗口时可沿用。
- **更多操作**　支持自定义快捷键、拖到屏幕边缘分屏、临时置顶和跨屏移动。[查看图文指南](GUIDE.md#layouts)

## 1.5.2 新增登录启动引导和更新提醒

**登录时启动** 可以在「快速上手」里直接开启。以后也可以右键点菜单栏图标，在「分屏偏好 → 启动与忽略」更改。

**发现新版** 时，菜单栏图标会出现蓝点。左键点开面板，点击版本号查看发布记录。默认在运行期间每天检查一次，可关闭自动检查或手动检查。下载和安装由你决定。[查看更新说明](GUIDE.md#updates)

<details>
<summary>展开查看登录启动和检查更新的具体位置</summary>

<img src="assets/login.png" width="100%" alt="登录时启动开关在快速上手页的辅助功能提示下方。">
<p align="center"><img src="assets/updates.png" width="374" alt="检查更新和自动检查位于菜单栏面板底部。"></p>

</details>

## 第一次使用

1. 从 [Releases](https://github.com/WayneZhon/HoverPai/releases/tag/v1.5.2-preview.1) 下载 `HoverPai-1.5.2.dmg`，把 HoverPai 拖到「应用程序」后打开。GitHub 自动生成的源码压缩包只含公开文档和演示素材。
2. 开始 30 天试用或导入已有许可。按提示开启辅助功能，在「快速上手」点「试排两个窗口」。
3. 选中 ChatGPT，悬停后点「右半屏」，再点一个浏览器窗口。只想移动一个窗口时，按 <kbd>Esc</kbd> 收起候选列表。

**已有 HoverPai 或 TileFlow？** 先退出旧版。若原来使用 TileFlow，请先关闭它的登录启动。许可、试用进度、快捷键和工作区沿用。升级后如无法移动窗口，请看[授权排查](GUIDE.md#access)。

试用无需注册，到期不自动扣费。已有许可可[直接激活](GUIDE.md#license)，目前尚未开放购买。窗口布局和许可验证在本机完成，检查更新会访问 GitHub。[隐私说明](GUIDE.md#privacy) · [提交问题](https://github.com/WayneZhon/HoverPai/issues/new?template=bug_report.md)
