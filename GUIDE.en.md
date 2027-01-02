# HoverPai Lab 1.7.0 for Mac

[Overview](README.en.md) · [中文指南](GUIDE.md) · [Try it online](https://www.hovpai.com/en#demo) · [Original 1.5.2 guide](https://github.com/WayneZhon/HoverPai/blob/v1.5.2-preview.1/GUIDE.en.md)

[Install](#install) · [Pair](#pair) · [Switch in place](#switch) · [Layouts](#layouts) · [Open at login](#login) · [Updates](#updates) · [Troubleshoot](#access) · [License](#license) · [Privacy](#privacy)

<a id="install"></a>

## Install or upgrade

You’ll need **Apple silicon and macOS 14 or later**. The Mac app uses Simplified Chinese. This guide keeps the Chinese labels next to the English instructions so you can find each control.

> [!IMPORTANT]
> Lab is a separate preview. It uses an ad hoc signature and lacks Developer ID signing and Apple notarization. If macOS blocks it, keep your security settings intact. Stay with your working version or [try the demo](https://www.hovpai.com/en#demo).

1. Download `HoverPai-Lab-1.7.0-preview.1-arm64.dmg` under Assets on the [release page](https://github.com/WayneZhon/HoverPai/releases/tag/v1.7.0-preview.1). GitHub’s Source code archives contain only the public guides and artwork.
2. Quit any other version. Keep your old installer or back up your current app. Drag **HoverPai Lab** into Applications and launch it from there.
3. Quick Start (快速上手) opens on first launch. To return, right-click the HoverPai menu bar icon and select 快速上手. A normal click opens the tiling panel.

<details>
<summary>Verify the file, switch from the original app or roll back</summary>

Save the DMG and its matching `.dmg.sha256` file in the same folder. From that folder in Terminal, run the command below. Keep the original names and look for `OK`.

```sh
shasum -a 256 -c HoverPai-Lab-1.7.0-preview.1-arm64.dmg.sha256
```

- **Earlier 1.6.x Lab** retains local preferences, favorites and trial progress. An ad hoc signature can change between builds. Recheck [Accessibility](#access) after upgrading.
- **Original HoverPai 1.5.2** keeps its own app and data. Run only one edition at a time and choose just one to start at login.
- **To go back**, quit Lab. Open the original app, or restore the earlier Lab from your backup and recheck its permissions. Keep your preferences and license data.

</details>

<a id="pair"></a>

## Put research on the left and ChatGPT on the right

### Try the sample desktop

Choose **快速上手 → 互动体验** (Quick Start → Practice). Click 看演示 (Play tour) or drag the Safari title bar above the Iceland photo. Click 放大体验 (Expand) to continue with more room. This offline exercise works before you start your trial or grant access.

<a href="https://www.hovpai.com/en#demo"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/lab-quickstart-dark.webp"><img src="assets/lab-quickstart.webp" width="100%" alt="Quick Start with sample windows, a trial button and a separate login option."></picture></a>

Drag left → preview → release → pick ChatGPT → resize → go to a meeting (去开会) → click Pair (搭档) at the top right to come back. The meeting and draft are simulated. Restarting the exercise clears the sample draft.

### Try your own windows

1. Open two resizable windows on the same desktop. In Quick Start, choose 开始 30 天试用 (Start 30-day trial) or [import a license](#license).
2. Click 打开系统设置 (Open System Settings). Under **Privacy & Security → Accessibility**, enable **HoverPai Lab**. This lets it identify and move other apps’ windows. Only grant access to apps you trust.
3. Return to Quick Start and click 自动试排 (Test automatically). 已验证分屏和还原 means Lab successfully tiled and restored the temporary windows. To try dragging for yourself, choose 亲手拖一拖. Its three practice windows close after about three minutes.

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/lab-ready-dark.webp"><img src="assets/lab-ready.webp" width="720" alt="Quick Start after Accessibility approval with manual and automatic practice buttons."></picture>

4. Drag Safari by its title bar to the left edge. Wait for the preview and release. Alternatively, hover over the ChatGPT title bar and click 右半屏 (Right half).
5. Pick the exact window you want on the other side. Check the titles if several belong to the same app. Press <kbd>Esc</kbd> to dismiss the suggestions and keep one window in place. If you see no suggestions, check 分屏偏好 → 智能配对 (Preferences → Smart pairing) and make sure a suitable window is available.
6. Watch for the wink when the pair lands. Move the pointer to the middle of the seam and drag the handle. Minimum window sizes vary. Try stacking windows vertically if the pair won’t fit.

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/lab-paired-dark.webp"><img src="assets/lab-paired.webp" width="450" alt="After pairing, choose 收藏搭档 to save the pair or 还原 to restore the original positions."></picture>

### Recall, save and undo

| To do this | Use this control |
| --- | --- |
| Return after a meeting | Click 搭档 (Pair) in the menu bar. Lab remembers the latest pair for the current session. |
| Always return at 60/40 | Resize, then choose 收藏搭档 (Save pair). Temporary changes leave the saved ratio intact. Right-click 搭档 to update it explicitly. |
| Undo a resize | Press Esc while dragging. After releasing, double-click the handle or right-click 搭档 and choose 撤销比例调整 (Undo resize). |
| Restore the original positions | Choose 还原 (Restore) after pairing or right-click 搭档 and choose 整组还原 (Restore group) when available. |
| Save more windows | Use 工作区 (Workspaces). Reopen the required windows and switch to the right desktop before restoring. Check any ambiguous titles. |

Windows stay put after your Mac wakes or a display reconnects until you ask for your pair. Reopen closed documents and browser tabs yourself before recalling the layout.

<a id="switch"></a>

## Switch windows in the same tile

[Try it in your browser](https://www.hovpai.com/stack-en) · [Watch the tour or jump to 00:52](https://www.hovpai.com/en#tour)

1. Place two regular, resizable windows into the same left half, one at a time. Keep your draft on the right.
2. Hover on the front window’s title bar. On the Mac, look just below the quick bar for a second row. The browser demo places the count directly in the example title bar.
3. With two windows, choose 切到 (Switch to). With three or more, hover over the count to look and click a title to switch. To use the keyboard, click the count first, then use ↑ or ↓ and Return. Esc cancels.
4. Search by app or title from seven identified windows. Click the draft to type again. Hover over the left window and choose 切回 (Back) to return to the previous window if it is still there.

<p align="center"><img width="36%" src="assets/stack-mac.png" alt="Mac quick bar, window count and four sample titles">　<picture><source media="(prefers-color-scheme: dark)" srcset="assets/stack-settings-dark.webp"><img width="57%" src="assets/stack-settings.webp" alt="Quick bar and switch-in-place preferences"></picture></p>

**No extra row?** One window adds nothing. Check both 显示快捷分屏条 and 同格切换 under 分屏偏好 → 快捷浮条. Holding Control temporarily hides the bar. Your existing title bar, whole window or center trigger still applies.

**Can’t select a window?** All four edges must align on the same display and desktop. Partial overlaps, hidden, minimized, full-screen, excluded and other-desktop windows do not qualify. Ambiguous titles, a closed window, a pin or another window at risk of being covered may require a manual choice. Switching does not edit the layout, saved ratios or tiling undo history.

**Privacy**　Window identities, frames, app names and titles are processed locally. Titles can contain filenames. This feature does not capture the screen, read chat bodies or write switch history to disk. Hide sensitive titles before sharing images.

<a id="layouts"></a>

## Quick bar, three windows and shortcuts

[<picture><source media="(prefers-color-scheme: dark)" srcset="assets/lab-quickbar-dark.webp"><img width="340" src="assets/lab-quickbar.webp" alt="Quick bar controls, from left to right, are Left half, Right half, Restore and the layout grid."></picture>](https://www.hovpai.com/en#demo-hover)

**Quick bar.** Pause anywhere along the title bar for about 0.18 seconds. Under 分屏偏好 → 快捷浮条 (Preferences → Quick bar), choose 整个窗口 (Whole window) or 仅中间 (Center only) if you prefer. The standard whole-window delay is 0.6 seconds. Hover over the grid icon for more targets.

**One half, two quarters.** Drag a title bar into a cell in the strip at the top of the screen. Check the preview, then release. Each drop moves one window. Fill the left half and stack two windows on the right, in any order. To see the reverse layout, [try Swap sides in the browser](https://www.hovpai.com/en#demo-three).

[![The top strip highlights the upper-right cell and previews the corresponding quarter of the desktop.](assets/lab-target.webp)](https://www.hovpai.com/en#demo-three)

**Accidental snaps.** In 分屏偏好 → 布局与拖动 (Preferences → Layout and dragging), choose direct snapping, hold Option to snap, or turn snapping off. Hold <kbd>Control</kbd> as you drag to move freely. Adjust the strip, gap and linked resizing separately. To turn the wink off, open 智能配对 (Smart pairing).

| Hold <kbd>⌃ Control</kbd> + <kbd>⌥ Option</kbd> + <kbd>⇧ Shift</kbd> | Default action |
| --- | --- |
| ←　→　↑　↓ | Left, right, top, bottom half |
| U　I　J　K | Top left, top right, bottom left, bottom right |
| D　F　G | Left, middle, right third |
| E　R　T | Left, middle, right two thirds |
| Return　C　Delete | Maximize, center, restore |
| [　] | Previous, next display |

Change or disable presets under 快捷键 (Shortcuts). If you’ve changed the preset, follow the shortcuts displayed in the app.

<a id="login"></a>

## Open at login

Choose **允许启动** (Allow startup) in Quick Start to request a login item. Choose **暂不开启** (Skip for now) to keep launching manually. After your choice, look for the switch here or under **分屏偏好 → 启动与忽略** (Preferences → Startup and exclusions).

If you see **前往允许** (Go to settings), macOS is waiting for approval. Open Login Items and check HoverPai Lab. You can also choose 取消申请 (Cancel request). At login, Lab stays in the menu bar. The login item and Accessibility are independent.

<img src="assets/lab-startup.webp" width="700" alt="Quick Start in dark mode. Accessibility is on while login approval is pending.">

<a id="updates"></a>

## Find new releases

Open the menu bar panel and choose **检查更新…** (Check for updates) at the bottom. A fresh Lab install leaves 自动检查 (Automatic checks) off. If you opt in, Lab checks about once a day while running and shows a blue dot when it finds an update. Click the version link for release details, including previews. You choose when to download and install.

You can also choose **Watch → Custom → Releases** on [GitHub](https://github.com/WayneZhon/HoverPai). Check whether a release is for Lab or the original app before installing it.

<a id="access"></a>

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| The system switch is on but Lab is waiting for access | Quit and reopen HoverPai Lab from Applications. Click 辅助功能已经开启，仍然无法分屏？ in Quick Start. If an upgrade left a stale entry, remove only that Lab entry in Accessibility and add `/Applications/HoverPai Lab.app` again. Retry 自动试排. |
| The quick bar works but dragging shows no preview | Check the drag mode, Option requirement, layout strip and exclusions. If Magnet is running, Lab pauses edge snapping and classic preset shortcuts by default. Let just one tool handle edge snapping. |
| No quick bar | Try a normal, resizable foreground window. Pause over blank space on its title bar. Check the quick bar toggle and app exclusions. Full-screen windows, dialogs and special panels may be ineligible. |
| A window misses the preview | Try the temporary windows first, then a normal window in the affected app. Note the app version, desktop, display orientation and gap. Some apps require a wider layout. |
| Update check failed | Check that you can reach GitHub, try again later or open [Releases](https://github.com/WayneZhon/HoverPai/releases). |

<a id="license"></a>

## Trial and activation

The 30-day trial starts when you choose it. You don’t need an account and won’t be charged when it ends. **Sales haven’t opened.** Avoid paying third parties.

If you already have a license, open 管理许可证 (Manage license). Paste the full code or choose 从文件导入… (Import from file), then 激活此 Mac (Activate this Mac). Keep the original license file. Deactivating removes the local license and leaves trial progress intact.

<a id="privacy"></a>

## What stays local

- Practice uses sample content. Browser favorites belong to the current demo page and stay separate from the Mac app.
- Lab uses Accessibility to identify and move real windows. The partner picker shows candidate titles. Workspaces, trial state and licenses stay on the device. Tiling and license verification work offline.
- Update checks read public releases from GitHub. Choosing 查看购买方式 (View purchase options) checks the official site for an offer. Keep codes, receipts and private screenshots out of public reports.

[Report an issue](https://github.com/WayneZhon/HoverPai/issues/new?template=bug_report.md) · [Overview](README.en.md) · [中文指南](GUIDE.md)
