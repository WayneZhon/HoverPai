# HoverPai 1.5.2 Preview for Mac

[Home](README.en.md) · [中文指南](GUIDE.md) · [Try the interactive demo](https://www.hovpai.com/en#features) · [Download and verify](https://github.com/WayneZhon/HoverPai/releases/tag/v1.5.2-preview.1)

[Install or upgrade](#install) · [Split two windows](#pair) · [Layouts](#layouts) · [Open at login](#login) · [Update alerts](#updates) · [Troubleshooting](#access) · [License](#license) · [Privacy](#privacy)

> [!IMPORTANT]
> This preview requires **Apple silicon and macOS 14 or later**. Intel Macs are unsupported. The app uses an ad hoc signature and has not been signed with Developer ID or notarized by Apple. If macOS blocks it, keep your security settings in place and wait for a signed, notarized build.

The app interface is in Simplified Chinese. This guide includes the labels you’ll see on screen.

<a id="install"></a>

## Install or upgrade

Download **HoverPai-1.5.2.dmg** under **Assets** on the [release page](https://github.com/WayneZhon/HoverPai/releases/tag/v1.5.2-preview.1). The Source code archives contain only public documentation and images. To verify the download, type `shasum -a 256` followed by a space in Terminal. Drag the DMG into Terminal, press Return and compare the result with `SHA256SUMS.txt` from the same release.

**Already using HoverPai or TileFlow?** Quit the previous version first. If you still use TileFlow, disable its login item before quitting. Your license, trial dates, shortcuts and workspaces carry over. Run only HoverPai after installing. Check [Open at login](#login) and [Accessibility access](#access).

1. Open the DMG and drag HoverPai to Applications. Replace the existing copy if prompted, then launch HoverPai from Applications.
2. In **快速上手** (Quick Start), click **开始 30 天试用** to begin the trial, or [activate an existing license](#license). Skip this if your trial or license is already active.
3. Click **打开系统设置** (Open System Settings), then go to Privacy & Security → Accessibility. This permission lets HoverPai read window information, move windows and resize them. Enable HoverPai if you agree to grant access.
4. Return to Quick Start and click **试排两个窗口** (Try two windows). HoverPai splits, restores and closes two practice windows. **已验证分屏和还原** confirms that both operations worked.

<img src="assets/start.png" width="100%" alt="The Quick Start page with the button to begin a 30-day trial.">

**Find the two-pane icon in the menu bar.** Click it to open the layout panel or right-click for preferences. Closing the settings window leaves HoverPai running. To quit, click the power icon at the lower right of the panel.

<a id="pair"></a>

## Put ChatGPT on the right and Safari on the left

Open both windows on the same desktop and exit macOS full-screen mode.

**1. Click the ChatGPT window.** Pause anywhere on its title bar for about 180 ms. Click the middle button, **右半屏** (Right Half). You can also go to **快速上手 → 选择应用**, select ChatGPT, then click **右半屏**. This moves the actual window.

<img src="assets/right-half.png" width="260" alt="Right Half is the middle quick bar button.">

**2. Choose a Safari window.** In **选择左侧窗口** (Choose a window for the left), select the page you want. Press <kbd>Esc</kbd> or click × to leave the other side alone. The picker may stay closed if the other side is already arranged, there are no candidates or pairing suggestions are off. In that case, select Safari and click **左半屏** (Left Half).

<img src="assets/choose-left.png" width="326" alt="The picker lists individual Safari windows by title.">

**3. Resize or undo.** The default split is 50/50. Drag the shared edge to resize both windows together. If a window has a minimum width, HoverPai may suggest another ratio. Select **存为搭档** (Save Pair) to reuse the pair or **还原** (Restore) to undo the split.

<a id="layouts"></a>

## Customize the quick bar and layouts

- **Hover anywhere.** In **分屏偏好 → 快捷浮条 → 触发位置** (Preferences → Quick Bar → Trigger area), select **整个窗口** (Entire Window). The standard delay is 600 ms. Adjust the delay and test it in the dashed area. Hold <kbd>Control</kbd> to hide the bar temporarily.
- **Choose a preferred side.** Under **智能配对 → 单独指定方向** (Smart Pairing → Set per app), pick a side for an app. Your manual choices take priority. For new windows, arrange a window first, then select it in **默认位置** (Default Position) and click **记住位置** (Remember Position). Support varies by app.
- **Arrange two to five windows.** Click the menu bar icon and select **组合** (Group). Choose the window count, order and available proportions, then click **应用布局** (Apply Layout). Move browser tabs into separate windows first.
- **Reuse a workspace.** Choose **工作区 → 保存当前布局…** (Workspaces → Save Current Layout), select windows and name the layout. Next time, open those windows and click the workspace name. When your Mac wakes or a display reconnects, **恢复布局** (Restore Layout) may appear if the windows and displays match and the arrangement has shifted significantly. Disable these reminders under **分屏偏好 → 布局与拖动** (Layout & Dragging).

### Default shortcuts

Hold <kbd>Control</kbd> + <kbd>Option</kbd> + <kbd>Shift</kbd> and press a key below. In **快捷键** (Shortcuts), you can change a shortcut or assign one to a saved workspace.

| Keys | Actions |
| --- | --- |
| ← / → / ↑ / ↓ | Left / right / top / bottom half |
| U / I / J / K | Top left / top right / bottom left / bottom right |
| D / F / G or E / R / T | One third or two thirds |
| Return / Space / C / Delete | Maximize / focus / center / restore |
| [ / ] | Previous / next display |

<a id="login"></a>

## Open at login (optional)

Enable **登录时启动 HoverPai** (Open HoverPai at Login) in **快速上手** (Quick Start). You can also right-click the menu bar icon and open **分屏偏好 → 启动与忽略** (Startup & Exclusions). Both switches control the same login item. You can leave it off and launch HoverPai yourself.

If you see **需在系统设置中允许** (Approval needed), click **查看登录项** (View Login Items) and allow HoverPai in System Settings. The switch refreshes when you return. If registration fails, reopen HoverPai from Applications and try again.

<img src="assets/login.png" width="100%" alt="The optional Open HoverPai at Login switch below the Accessibility prompt in Quick Start.">

<a id="updates"></a>

## Check for updates

Click the menu bar icon and select **检查更新…** (Check for Updates) at the bottom of the panel. A blue dot on the menu bar icon indicates an available update. Click the version marked **新版** (New Version) to open [GitHub Releases](https://github.com/WayneZhon/HoverPai/releases). Follow the [upgrade steps](#install) to download and install the new version yourself. HoverPai never downloads or installs it automatically.

<img src="assets/updates.png" width="374" alt="The bottom row shows Check for Updates, the version link and the automatic check switch.">

- **自动检查** (Automatic Checks) is on by default. HoverPai checks on first launch and roughly every 24 hours after the last check while running, including preview releases. Turn the switch off to stop future automatic checks. Manual checks still work, and an earlier update alert may remain visible.
- **If a check fails**, make sure you’re online. If GitHub limits API access, HoverPai tries the repository’s public Atom feed. If that also fails, try later or visit GitHub Releases directly.
- **Still on 1.5.1?** That version has no in-app update alerts. Download this release directly or sign in to the [GitHub project](https://github.com/WayneZhon/HoverPai), choose **Watch → Custom → Releases** and save. Delivery depends on your [GitHub notification settings](https://docs.github.com/en/subscriptions-and-notifications/get-started/configuring-notifications).

<a id="access"></a>

## Troubleshoot window control

- **Accessibility is on but the app is still waiting.** Quit HoverPai and reopen it from Applications. If needed, remove only the old TileFlow or HoverPai entry in Accessibility, click + to add `/Applications/HoverPai.app`, grant access and repeat the practice test.
- **The quick bar is missing.** Focus a resizable standard window. Check the switch and trigger area under **分屏偏好 → 快捷浮条**. The bar skips full-screen windows, floating dialogs, excluded apps and windows with less than 280 × 135 points visible.
- **A shortcut or edge snap fails.** Change conflicting bindings under **快捷键**. When Magnet is running, HoverPai pauses edge snapping and the Classic shortcut preset by default. Change this behavior in **启动与忽略**.
- **A workspace cannot find a window.** Restoring a workspace won’t launch apps, open files or switch desktops. Make the windows visible on this desktop. If two windows are indistinguishable, give them distinct titles and save again.

<a id="license"></a>

## Trial and activation

The trial runs for 30 days from the time you start it. No account is required and there is no automatic charge. To activate a license, right-click the menu bar icon and choose **管理许可证** (Manage License) in the sidebar. Paste your full code or use **从文件导入…** (Import from File) to select your `.txt` file. Click **激活此 Mac** (Activate This Mac).

<img src="assets/license.png" width="100%" alt="Manage License with a code field, Import from File and Activate This Mac.">

Keep the original file for reinstalls or a new Mac. Deactivation removes only the local license and does not reset the trial. Annual licenses run for 365 days from issue. Perpetual licenses do not expire. Public sales have not opened.

<a id="privacy"></a>

## Local data and network access

Window management and license checks work offline. The pairing picker shows window titles so you can distinguish windows. Workspaces store app IDs, relative positions, display fingerprints and salted hashes of titles or document references locally. They do not store raw titles, document paths or screenshots. Preferences, trial dates and activation status also stay on your Mac.

Update checks read public release information from GitHub. HoverPai saves the last check time and any newer release tag locally. It does not send window contents, license details, device identifiers or usage history with the request.

[Home](README.en.md) · [中文指南](GUIDE.md) · [Report a problem](https://github.com/WayneZhon/HoverPai/issues/new?template=bug_report.md). Issues are public. Remove personal details and keep codes, order information and license files private.
