# Mounted-browser keyboard observation

Date: 2026-11-17. Stillroom reference at 1280 × 720 CSS viewport, Chromium browser provided by the workspace.

Using browser click/fill/key actions (not synthetic KeyboardEvent): opened Workspace, entered `Keep this draft · 保留草稿`, changed to dark mode and sage, opened Language, searched 中文, pressed ArrowDown and Enter. Readback showed `lang=zh-Hans`, `data-theme=dark`, `data-preset=sage`, the exact draft intact, dialog closed, and active focus on `language-open`.

This verifies that particular keyboard commit path, focus return and draft retention. It is not a screen-reader audit or native-platform test. Later matrix checks use DOM-dispatched actions and identify themselves accordingly.

## v0.1.0 acceptance fixes: settings search and retry focus

Date: 2026-11-29. Stillroom reference at 1280 × 720 CSS viewport, Simplified Chinese, light mode, `lyt` preset. Chrome 158 in headless mode, driven through the DevTools Protocol: keys, text and clicks go through the browser input pipeline (`Input.dispatchKeyEvent`, `Input.insertText`, `Input.dispatchMouseEvent`), not synthetic `KeyboardEvent`. The in-app browser of the workspace was open but produced no animation frames in this session, so its dialog `close` events never fired; it was not used for these results.

Builds: `fe27022b7ac7` (v0.1.0) and `92ab04155c2e` (fixed). Each path starts from a fresh page load with the Controls panel open and focus in the settings search box.

| Path | v0.1.0 readback | Fixed readback |
| --- | --- | --- |
| Type the label shown under About, 「LYT UI／skill 版本」 | No results; the empty message and 清除搜索 are shown | One result, 关于 |
| Tab, then Enter on that result | Tab reaches 清除搜索; Enter only clears the query | Focus on `panel-about`; About visible, details expanded, the field at y = 654 inside the 720 px viewport |
| Tab ×9 to 重试示例, Enter, wait for 示例已恢复 | `activeElement` is `BODY`; 重试示例 is hidden | `activeElement` is `load-sample` (刷新示例): rendered, enabled, `:focus-visible`, scrolled into view |
| Tab after success | `A.skip` 跳到内容, the top of the document | `pin-example`, continuing forward in the panel |
| Enter on 重试示例, then Tab during the 700 ms wait | Focus stays on `BODY` | Focus moves to `A.skip` 跳到内容 and stays there after success |
| Enter on 重试示例, then Shift+Tab during the wait | Focus on the `summary` 关于这些示例 | Same, unchanged after success |
| Enter on 重试示例, then a mouse click on 默认视图 during the wait | Focus on `view-select` | Same, unchanged after success |

The Tab path to 重试示例 was `tab-controls → panel-controls → create-note → load-sample → pin-example → example-email → view-select → summary → retry-sample` in both builds.

This verifies these specific keyboard paths in one Chromium build. It is not a complete keyboard audit, a screen-reader test, or evidence for other browsers or native platforms.
