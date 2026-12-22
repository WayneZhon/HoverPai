[简体中文](README.md) · [Release notes & SHA-256](https://github.com/WayneZhon/HoverPai/releases/tag/v1.5.1-preview.1) · [Report a problem](https://github.com/WayneZhon/HoverPai/issues/new)

# HoverPai for Mac

Hover over a window’s title bar, pick a side, then choose a second window to fill the other half. HoverPai lives in the menu bar. The app interface is currently in Simplified Chinese.

**[Download HoverPai 1.5.1 Preview for Apple silicon](https://github.com/WayneZhon/HoverPai/releases/download/v1.5.1-preview.1/HoverPai-1.5.1.dmg)** · macOS 14 or later · 30-day trial

> [!IMPORTANT]
> This preview uses an ad hoc signature and has not been notarized by Apple. macOS may block it from opening. If that happens, keep your security settings in place and wait for a Developer ID–signed, notarized build. This download does not run on Intel Macs.

**Upgrading from TileFlow?** Quit TileFlow before opening HoverPai. Your existing license, trial dates and preferences carry over. macOS may ask you to grant Accessibility access again.

## Choose where the quick bar appears

<p><img src="assets/quickbar.png" width="100%" alt="The quick bar offers left half, right half and restore."></p>

By default, pause anywhere on the title bar for about 180 ms. To trigger the bar inside a window, open **分屏偏好 → 快捷浮条** and select **整个窗口**. The standard delay in this mode is 600 ms. Try it inside the dashed area. Hold **Control** to hide the bar temporarily.

<p><img src="assets/preferences.png" width="100%" alt="Quick bar preferences with the whole window selected and a 600 ms delay."></p>

## Put ChatGPT on the right and Safari on the left

1. Focus ChatGPT and pause anywhere on its title bar. Click **右半屏** to move the window to the right.
2. Select a Safari window in **选择左侧窗口**. Press **Esc** to leave the other side alone.
3. Drag the shared edge to adjust the split. Choose **还原** to undo the move, or **存为搭档** to save the pair.

<img src="assets/pair-demo.webp" width="100%" alt="Illustrated walkthrough with sample windows. The pointer opens HoverPai’s quick bar, chooses the right half, then picks a Safari window for the left.">

## Adjust the split or save a layout

If an app needs more room, HoverPai can suggest a different ratio. A saved workspace can also help restore misplaced windows after the Mac wakes up or a display reconnects.

<p><img src="assets/extras.png" width="100%" alt="A 60/40 suggestion, a saved pair and a workspace recovery prompt."></p>

For more than two windows, open **组合** in the menu bar panel. Choose up to five windows, adjust their proportions, and click **应用布局**. The **工作区** tab restores saved arrangements of windows that are already open and identifiable on the current desktop.

<img src="assets/layouts.png" width="100%" alt="The single-window panel in dark mode, a three-window split, and saved workspaces.">

## First launch

Open the DMG, drag HoverPai to Applications, then launch it from there. Select **开始 30 天试用** to start the full trial. No account is required and there is no automatic charge.

Open System Settings → Privacy & Security → Accessibility. HoverPai uses this permission to identify, move and resize windows. After granting access, click **试排两个窗口** on the **快速上手** page to test the split and restore two temporary practice windows.

If an upgrade leaves the app waiting for permission, quit and reopen it. If the problem persists, remove only the previous entry for TileFlow or HoverPai from Accessibility and add the installed app again.

## Activation and privacy

Already have a license? Right-click the HoverPai menu bar icon, select **管理许可证**, paste your full code or import the text file with **从文件导入…**, then click **激活此 Mac**. Keep the original file for reinstalls. Public sales are not open yet.

Window management and license checks work offline. Workspaces save application IDs, relative positions, display fingerprints and salted hashes of window titles or document references locally. They do not store screenshots, raw titles or document paths. Please remove personal details, license codes and private screenshots before posting an issue.

This repository hosts documentation, release downloads and feedback. Get the DMG from Releases. The automatically generated source archives contain the public documentation and images.
