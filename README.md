# 界面交互演示 · UI Interaction Showcase

一个零依赖的静态站点，把 **190 种常见界面交互与页面显示效果**做成可以直接上手操作的小例子：点、按、拖、滑、输入都可以，毛玻璃、深色模式、瀑布流这类「长相」也能亲手调。

A zero-dependency static site with **190 hands-on UI interaction and page-display demos**: click, press, drag, swipe and type your way through them — visual styles such as glassmorphism, dark mode and masonry layouts are adjustable live, too.

## 功能 / Features

- **190 个效果 / 190 demos**，分 9 大分类（见下表）/ across 9 categories (table below)
- **搜索 / Search**：按效果名或关键词过滤 / filter by name or keyword
- **分类筛选 / Category nav**：顶部胶囊导航跳转到各分类 / pill navigation jumps to each category
- **命令面板 / Command palette**：`⌘K`（Windows/Linux 为 `Ctrl+K`）打开，输入跳转到任意效果 / press `⌘K` (`Ctrl+K` on Windows/Linux) and jump to any demo
- **已体验标记 / Tried tracking**：点过任意效果卡片即记为「已体验」，计数显示在页首，刷新后保留（见下方 localStorage 说明）/ interacting with a card marks it as tried; the counter in the header persists across reloads (see localStorage note below)
- **零依赖、离线可用 / Zero dependencies, works offline**：单个 `index.html`，无 CDN、无构建步骤、无网络请求 / a single `index.html`, no CDN, no build step, no network requests
- 响应式布局与深色模式（跟随系统）/ Responsive layout and system dark mode

## 效果清单 / Demo catalog

| # | 分类 Category | 数量 Count |
|---|---|---:|
| 1 | 基础触发 Basic triggers | 21 |
| 2 | 导航与页面切换 Navigation & page transitions | 22 |
| 3 | 浮层与弹窗 Overlays & dialogs | 16 |
| 4 | 选择与输入 Selection & input | 21 |
| 5 | 列表与数据 Lists & data | 18 |
| 6 | 反馈与状态 Feedback & status | 20 |
| 7 | 动效与滚动效果 Motion & scroll effects | 30 |
| 8 | 高级操作 Advanced interactions | 15 |
| 9 | 页面显示效果 Page display effects | 27 |
| | **总计 Total** | **190** |

## 本地打开 / Run locally

直接用浏览器打开 `index.html` 即可（双击文件，或拖进浏览器窗口）。

Just open `index.html` in a browser (double-click it, or drag it into a browser window).

也可以起一个本地静态服务（可选）/ Or serve it locally (optional):

```sh
python3 -m http.server 8000
# then visit http://localhost:8000/
```

## localStorage 说明 / localStorage note

「已体验」记录保存在浏览器 `localStorage` 中，键名为 `ui-interaction-showcase:tried:v1`，值是已体验效果编号的 JSON 数组。它只存在于你自己的浏览器里，不会上传到任何服务器。清除浏览器站点数据、或在控制台执行 `localStorage.removeItem("ui-interaction-showcase:tried:v1")` 即可重置。

Tried-demo records are stored in your browser's `localStorage` under the key `ui-interaction-showcase:tried:v1`, as a JSON array of demo indices. Nothing is uploaded anywhere. Clear the site data, or run `localStorage.removeItem("ui-interaction-showcase:tried:v1")` in the console, to reset.

## 截图 / Screenshots

> 截图占位：发布前把桌面与移动端截图放进 `docs/screenshots/`，并在此处引用，例如
> `![Desktop](docs/screenshots/desktop.png)`。
>
> Screenshot placeholder: before publishing, add desktop and mobile screenshots under
> `docs/screenshots/` and reference them here, e.g.
> `![Desktop](docs/screenshots/desktop.png)`.

## 说明 / Notes

- 页面中的人名、地名、金额、日期等均为虚构示例。/ All names, places, amounts and dates in the demos are fictional examples.
- 语音输入演示使用浏览器自带的 Web Speech API（若浏览器支持）；不支持时会给出提示，其余效果不受影响。/ The voice-input demo uses the browser's built-in Web Speech API when available and degrades gracefully otherwise.


## 致谢 / Credits

其中 36 种效果（边框描边、液体填充、弹性 Dock、文字解码、撕票根、极光背景等）的灵感来自以下 MIT 许可的开源仓库，效果均以原生 HTML/CSS/JS 重新实现，每张对应卡片底部都标注了来源链接：

36 of the demos (Border Trace, Liquid Fill, Magnetic Dock, Scramble Text, Tear Ticket, Aurora Mesh, …) were inspired by the following MIT-licensed open-source repositories. Each effect was reimplemented in vanilla HTML/CSS/JS, and every corresponding card credits its source:

- [dxstudiobiz-oss/awesome-ui-motion](https://github.com/dxstudiobiz-oss/awesome-ui-motion) — 100 zero-dependency CSS UI motion presets (MIT)
- [raqibnur/hoverui](https://github.com/raqibnur/hoverui) — hover effects for React and Tailwind (MIT)
- [Ralpberry-Labs/RanjUI](https://github.com/Ralpberry-Labs/RanjUI) — zero-dependency HTML/CSS/JS component library (MIT)

## 许可证 / License

[MIT](LICENSE)
