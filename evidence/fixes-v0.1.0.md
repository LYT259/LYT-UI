# v0.1.0 独立验收问题修复记录

日期：2026-11-29。修复前基线是 v0.1.0（`fe27022b7ac7`）；修复提交为 `222cfd5`（色块）、`1f4e37e`（设置搜索）、`92ab041`（焦点），构建标识 `92ab04155c2e`，位于 PR #1 的 README 提交之上。改动范围是 Web 参考演示 `demo/` 与回归测试 `tests/`；skill 资源、`tokens.json`、`trial/` 与两份 README 没有改动。

## 运行方式

- 自动测试：`npm run verify`，20 项通过（原 16 项，新增 4 项）。
- 浏览器检查：与 [HANDOFF.md](../HANDOFF.md) 相同的三次运行（1280、390、320），在演示网页的 JavaScript 执行环境中导入 `./checks/browser-check.mjs`。本次由 Chrome 158 无头模式通过 DevTools 协议承载：页面正常出帧，键盘路径使用浏览器输入管线的可信事件。工作区内置浏览器当时没有出帧，对话框 `close` 事件因此不会派发，未用于取证。
- 修复前结果：把同一份最终 harness 放进 v0.1.0 构建的 `dist/checks/`，以 `run({widths:[1280],stopOnFailure:false})` 等三次运行收集。`stopOnFailure:false` 只用于一次收集全部失败项；默认遇失败即停的行为不变。
- harness 每个宽度批次从 34 项增加到 46 项。新增 12 项里 8 项在 v0.1.0 上失败（即三个问题的回归），另外 4 项是修复前后都通过的守卫。

## 问题 1：主题预览色块读取主题配置

修复前：`demo/app.css` 写死 `.blue-swatch{background:#205bc5}` 与 `.sage-swatch{background:#286348}`，没有任何脚本给色块赋值。

fork 场景（构建与基线只差 `skill/assets/tokens.json`，其中 `presets.sage.light.accent` 改为 `#594189`），浅色模式：

| 对象 | v0.1.0 | 修复后 |
| --- | --- | --- |
| 主按钮「创建笔记」 | `rgb(89, 65, 137)` | `rgb(89, 65, 137)` |
| sage 色块（已选中） | `rgb(40, 99, 72)`，仍是 `#286348` | `rgb(89, 65, 137)` |
| lyt 色块（未选中） | `rgb(32, 91, 197)` | `rgb(32, 91, 197)` |

截图：[修复前](fork-sage-before.png)、[修复后](fork-sage-after.png)。

未修改令牌时，v0.1.0 在深色模式下两个色块显示的也是浅色值；修复后跟随当前模式，未选中的预设同样正确：

| 模式 | 显示的预设 | 期望 | v0.1.0 实际 | 修复后实际 |
| --- | --- | --- | --- | --- |
| 深色 | lyt | `#98bcff` | `#205bc5` | `#98bcff` |
| 深色 | sage | `#9bd4b0` | `#286348` | `#9bd4b0` |

修复：`appearance()` 在每次应用主题后，对每个预设选项（含未选中的）用 `resolveTokens(tokens, 生效模式, 预设).accent` 设置 `--swatch`；`.swatch` 改为 `background:var(--swatch)`，标记去掉预设专属类名。脚本运行前色块是透明带边框的圆，不再出现过期的颜色。

状态色与数据色：`.data-a`、`.data-b`、`.data-c`、成功与警告提示、邮箱错误提示的计算色在 lyt 与 sage 之间完全一致，fork 前后与修复后的构建上都通过检查 `rendered status and data colors ignore the preset`。

回归验证：

- `tests/theme.test.mjs`：`demo markup and styles never hardcode accent tokens`（v0.1.0 因 `#205bc5`、`#286348` 不通过）；`a fork that edits only one preset accent drives the applied theme and every preset lookup`。
- harness：`preset swatches follow tokens in the current mode, selected or not`、`primary action follows the selected preset in the current mode`、`rendered status and data colors ignore the preset`。检查从当前服务的构建读取 `tokens.json` 与 `theme.mjs`，所以对着 fork 构建运行同一份 harness 就是 fork 场景的验证：v0.1.0 fork 有 6 行色块不符，修复后的 fork 46 项全部通过。

fork 复跑：

```sh
npm run build
cp -R dist /tmp/lyt-fork
# 只改 /tmp/lyt-fork/skill/assets/tokens.json：presets.sage.light.accent 改为 #594189
PORT=4175 node scripts/serve.mjs /tmp/lyt-fork
```

在浏览器打开 `http://127.0.0.1:4175/`，运行与 HANDOFF 相同的三次检查，并查看外观面板的 sage 色块与主按钮。

## 问题 2：设置搜索覆盖实际显示的字段

修复前：搜索只匹配手写的别名表，「关于」缺少 `designVersion`，「外观」缺少 `sage`、`blue` 等选项名。

- 真实按键：从控件面板输入界面上显示的「LYT UI／skill 版本」，结果为空，见 [search-zh-before.png](search-zh-before.png)。
- 全量枚举 4 种语言各 27 条展示中的字段名与选项名：每种语言有 13 条搜不到或只搜到别的分组，共 52／108。简体中文未命中的是：跟随系统（只搜到「语言」）、LYT 蓝、柔和鼠尾草绿、列表、网格、只读示例、关于这些示例、笔记、还没有笔记、示例连接不可用、构建与许可详情、通道、LYT UI／skill 版本。

修复：索引由分组标题、原有别名，以及分组内 `label`、`legend`、`dt`、`summary`、`option`、本地化标题 `h3[data-i18n]` 的当前文本组成，在 `localize()` 写入文案后重建。匹配复用语言搜索的 `normalize`，半角斜杠或不带音标的输入也能命中。点击结果时进入分组，展开命中字段所在的 `details` 并滚动到该字段。

修复后：

- 输入同一文字得到「关于」；Tab、Enter 后焦点在关于面板，详情已展开，字段在视口内，见 [search-zh-after.png](search-zh-after.png)。
- 108 条全部命中所属分组，未命中 0 条。
- 简体中文下从控件面板出发、工作空间有未保存草稿时，搜索并进入「关于」与「外观」：草稿原样保留，预览仍是已保存的名称，所选预设没有被改动。

回归验证：

- `tests/state.test.mjs`：`settings search finds displayed field labels and option names in every locale`；`settings search folds width and diacritics, and returns nothing for blank or unknown queries`。
- harness：`searching the displayed About field from another panel offers About`、`About result opens the group and reveals the field`、`settings search keeps the unsaved draft`、`searching the displayed preset option from another panel offers Appearance`、`Appearance result opens the group without selecting the preset or touching the draft`、`every displayed setting label and option finds its own group`。

## 问题 3：键盘重试成功后的焦点

修复前：触发后按钮立刻被禁用，Chromium 随后把焦点修正到 body；原先紧跟的 `focus()` 作用在已禁用的按钮上无效，成功后错误块又被隐藏，焦点留在 body。「刷新示例」走同一条路径，有同样的问题。

真实按键路径（详见 [keyboard.md](keyboard.md)）：

| 路径 | v0.1.0 | 修复后 |
| --- | --- | --- |
| Tab 到「重试示例」，Enter，等待「示例已恢复」 | `activeElement` 是 `BODY` | 焦点在「刷新示例」：已渲染、可用、显示焦点环、已滚入视口，见 [retry-focus-zh.png](retry-focus-zh.png) |
| 成功后再按 Tab | 回到文档顶部的「跳到内容」 | 到「固定示例」，在面板内继续向后 |
| 等待期间按 Tab、Shift+Tab 或鼠标点击「默认视图」 | 按 Tab 时焦点停在 `BODY`；Shift+Tab 与点击可以移走 | 三种方式都移到目标位置，成功后保持不变，不被抢回 |

修复：`loadSample()` 在禁用前记录焦点是否在「刷新示例」或「重试示例」上，等待期间监听 `focusin`。成功并恢复可用后，只有焦点原本在此且期间没有移到别处时，才聚焦可见、可用的「刷新示例」。激活来自键盘（`:focus-visible`）且目标不在视口内时把它滚动到视口中央；鼠标激活不产生滚动。

回归验证（harness）：`retry returns focus to a visible, enabled control`、`focus moved elsewhere during a pending load is kept`、`refresh returns focus to a visible, enabled control`。前者和后者在 v0.1.0 上读到 `BODY`。

## 汇总

| 运行 | 构建 | 宽度 | 检查 | 失败 | 布局 |
| --- | --- | --- | --- | --- | --- |
| 修复前 | `fe27022b7ac7` | 1280、390、320 | 每批 46 | 每批 8，均为新增检查 | 每批 80 组通过 |
| 修复前 fork | 同上，`sage.light.accent=#594189` | 1280 | 46 | 8 | 80 组通过 |
| 修复后 | `92ab04155c2e` | 1280、390、320 | 每批 46 | 0 | 每批 80 组通过 |
| 修复后 fork | 同上，`sage.light.accent=#594189` | 1280 | 46 | 0 | 80 组通过 |

修复后三宽度的完整结果见 [browser.json](browser.json)：138 项检查、240 组布局，没有 `error`，没有 `pass:false`。

## 限制

- 只在 Chromium 158 上运行，Safari 与 Firefox 未测。
- harness 通过 DOM 驱动交互；真实键盘路径只覆盖 [keyboard.md](keyboard.md) 列出的几条。
- 不是读屏测试，也不是原生平台验证。Web 与原生平台的支持范围以 [HANDOFF.md](../HANDOFF.md) 和仓库 README 为准。
