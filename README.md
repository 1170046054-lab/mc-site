# 方块世界 · 游戏官网风格静态页面

> 前端期末项目 · 单文件 HTML 实现
> 参照 mc.163.com 的版式结构，独立完成的静态站点页面（非官方网站）

---

## 一、项目概述

本项目是一个"游戏官网"类型的静态单页，用于练习 **HTML 语义结构 + CSS 布局体系 + 原生 JavaScript 交互**。

- 技术栈：HTML5 + CSS3 + 原生 JavaScript（ES5 语法，无框架、无构建工具、无外部依赖）
- 文件形态：所有 CSS 写在 `<style>`、所有 JS 写在 `<script>` 内联，双击即可打开
- 图片素材：本地 `assets/` 目录，AI 生成的方块风格示意图
- 设计方向：深色底 + 硬边框 + 无模糊硬投影（像素 / 方块游戏 UI 的视觉语言）

### 声明

页面文案为示例内容，资讯为占位条目，图片为 AI 生成示意图。页面与网易、Mojang 无关，不是官方网站；真实下载、账号与公告请以官网为准。此声明同时写在页面页脚。

---

## 二、运行方式

方式一：双击 `index.html`，用浏览器打开。

方式二（推荐，VS Code）：

1. 用 VS Code 打开 `mc-site-demo` 文件夹
2. 安装扩展 **Live Server**
3. 右键 HTML 文件 → `Open with Live Server`
4. 浏览器访问 `http://127.0.0.1:5500/index.html`

> 注意：`assets/` 目录必须与 HTML 文件保持同级，否则图片全部裂图。

---

## 三、目录结构

```
mc-site-demo/
├── index.html   # 页面本体（结构 + 样式 + 脚本）
├── README.md                    # 本文档
└── assets/                      # 本地图片素材
    ├── hero-castle.jpg          # 首屏轮播第 1 张：黄昏城堡
    ├── cherry.jpg               # 首屏轮播第 2 张 / 模组中心卡片
    ├── night.jpg                # 首屏轮播第 3 张 / 光影卡片
    ├── lakeside.jpg             # 我的山头卡片
    └── mine.jpg                 # 联机玩法卡片
```

---

## 四、页面板块清单

下表共 **15 项**，由 11 个可见内容板块 + 2 个弹窗 + 1 个全局提示 + 1 个装饰背景层组成：

| 序号 | 板块 | 对应选择器 / ID | 主要作用 | 核心实现 |
| :--: | --- | --- | --- | --- |
| 1 | 顶部导航栏 | `.topbar` (`#topbar`) | 品牌标识、导航、登录、下载入口 | `position: fixed` + Flex |
| 2 | 移动端抽屉菜单 | `.nav-mobile` (`#navMobile`) | 窄屏下的导航替代方案 | `position: fixed` + `display: none/flex` |
| 3 | 首屏轮播图 | `.hero` / `.hero-slides` (`#top`) | 3 张场景图淡入淡出轮播 | `position: absolute` 叠层 + `opacity` 过渡 |
| 4 | 首屏文案区 | `.hero-inner` | 主标题、副文案、双按钮 | Flex 纵向 + `clamp()` 流式字号 |
| 5 | 平台下载列表 | `.dl-bar` / `.dl-grid` | 6 个平台下载入口 | CSS Grid，2/3 列切换 |
| 6 | 玩法卡片列表 | `.cards` / `.card` | 4 个功能卡片（图 + 文 + 入口） | Grid + `aspect-ratio` 固定图框 |
| 7 | 特性小格 | `.traits` / `.trait` | 4 条卖点，图标 + 文字 | Flex 行内布局 + Grid 换列 |
| 8 | 三步引导流程 | `.steps` / `.step` | 01 / 02 / 03 有序流程 | `grid-template-columns: repeat(3, 1fr)` |
| 9 | 资讯列表 | `.notice-list` / `.notice` | 标签 + 标题 + 日期三栏行 | Flex + `<time>` 语义标签 |
| 10 | 家长关爱提示 | `.care` | 合规说明 + 外链 | 单边粗边框强调 |
| 11 | 页脚 | `.site-foot` | 品牌、导航、免责声明 | Flex + `flex-wrap` |
| 12 | 登录 / 注册弹窗 | `.modal` (`#authModal`) | Tab 切换的双表单 + 前端校验 | 模态层 + 表单校验 + 焦点管理 |
| 13 | 资讯详情弹窗 | `.modal` (`#detailModal`) | 列表点击后展示标题/日期/正文 | 数据驱动渲染 + `textContent` |
| 14 | 全局提示条 | `.toast` (`#toast`) | 未接入功能的统一反馈 | 固定定位 + `aria-live` |
| 15 | 装饰背景 | `body` | 28px 网格底纹 | 双层 `repeating-linear-gradient` |

---

## 五、各板块说明

### 1. 顶部导航栏 `.topbar`

- **结构**：`<header>` 内是 logo（`.brand` + `.brand-mark`）、桌面导航（`.nav-desktop`）、登录按钮（`.top-login`）、下载按钮（`.top-cta`）、汉堡按钮（`.menu-btn`）。
- **布局**：`display: flex` + `justify-content: space-between`，三者分居左中右。
- **定位**：`position: fixed; top: 0` 常驻顶部，`z-index: 60` 高于所有内容。
- **滚动反馈**：`window.scrollY > 40` 时给 `<header>` 加 `.is-scrolled`，底边线由透明变亮。
- **导航下划线**：`.nav-desktop a::after` 用伪元素做 3px 色条，默认 `transform: scaleX(0)`，hover 时放大到 1，`transform-origin: left` 让线条从左向右展开。
- **无障碍**：`<nav aria-label="主导航">`；汉堡按钮带 `aria-expanded` 与 `aria-controls`。

### 2. 移动端抽屉菜单 `.nav-mobile`

- 默认 `display: none`，点击汉堡后 JS 切换 `.is-open` 变为 `display: flex`。
- `position: fixed; top: 64px` 紧贴顶栏下方，`z-index: 55`（低于顶栏 60，避免盖住汉堡）。
- 汉堡图标三根 `<span>` 用**绝对定位**叠在同一中心（`left/top: 50%` + `translate(-50%,-50%)`），收起态靠 `translateY(±7px)` 排成三横；展开态回到中心，上下两根各转 `±45deg` 拼成叉号，中间那根 `opacity: 0`。用绝对定位而不是 `display: grid` 排列，是因为 grid 的行高受内容与外边距影响、位移量不可控，绝对定位能保证三根线精确共点。
- 点击任意链接或按钮后自动收起，状态与 `aria-expanded` 同步。

### 3. 首屏轮播图 `.hero-slides`

- **结构**：3 个 `<img class="hero-img">` 叠在同一位置，只给当前张加 `.is-active`。
- **技术**：三层叠放（图片层 `z-index: 0` → 渐变遮罩 `.hero-veil` → 文案层 `.hero-inner` `z-index: 2`）。
- **切换**：`opacity: 0 → 1`，过渡 `.9s ease`；不用 `display` 切换，因为 `display` 无法参与过渡且会引起重排。
- **自动播放**：`setInterval` 每 **6000ms** 前进一张；用户点箭头或圆点后重置计时器。
- **循环逻辑**：`cur = (n + 总数) % 总数`，从第一张往前点会回到最后一张。
- **无障碍 / 降级**：容器 `role="group"` + `aria-roledescription="轮播图"`；圆点用 `aria-current` 标记当前张；当系统开启"减少动态效果"（`prefers-reduced-motion: reduce`）时**不自动播放**。
- **响应式**：左右箭头 ≥900px 才显示；圆点热区 44×44px，位于底部居中，与箭头同一行，避免遮挡文案。

### 4. 平台下载列表 `.dl-grid`

- `display: grid`，默认 `repeat(2, 1fr)`，≥768px 变 `repeat(3, 1fr)`，6 项正好铺满两行。
- 每个入口是 `<button>`（不是 `<a>`），因为它只触发页面内提示，不跳转；图标用内联 SVG，`stroke="currentColor"` 继承文字色。
- 每项内部用 Flex：`align-items: center` 让图标与两行文字垂直居中。

### 5. 玩法卡片 `.card`

- Grid 列数：1 列（手机）→ 2 列（768px）→ 4 列（1100px），**避开 3 列**，因为 4 张卡在 3 列下会剩 1 张单挂。
- 图片容器 `.card-media` 用 `aspect-ratio: 3 / 2` 锁定比例 + `overflow: hidden`；图片 `object-fit: cover` 裁切填满，不拉伸。
- 悬停效果：卡片 `translateY(-3px)` + 硬投影；图片 `scale(1.04)`，两者过渡时间不同（卡片 .2s，图片 .5s），形成层次。
- `.card-body` 用 Flex 纵向 + `flex: 1`，"查看"按钮 `margin-top: auto` 顶到卡片底部，多张卡片文字不一样长也能对齐。

### 6. 三步引导 `.steps`

- 因为内容确实是"01→02→03"的序列，才使用编号；编号用 `-webkit-text-stroke` 描边空心字，不用图片。
- `grid-template-columns: repeat(3, 1fr)`，窄屏回到 1 列。
- 区块外层 `.steps-wrap` 换底色 + 上下 2px 边框，与相邻白色区块做视觉分隔。

### 7. 资讯列表 `.notice` → 详情弹窗

- 每行是 `<button class="notice">`，内部三段：`.notice-tag`（固定宽）、`.notice-title`（`flex: 1`）、`<time class="notice-meta">`（固定宽）。
- `.notice-title` 加 `min-width: 0`，防止长单词把弹性行撑破。
- 标签用背景色区分：普通条目石灰色 `--stone`，公告类加 `.notice-tag--alt` 用余烬橙 `--ember`。
- 点击 → `openDetail(index)` → 从 `DETAILS` 数组取数据 → 填充 `#detailTitle` / `#detailMeta` / `#detailBody` → 打开详情弹窗。

### 8. 登录 / 注册弹窗 `#authModal`

- **唤起**：顶栏"登录 / 注册"、移动菜单同名按钮，都带 `data-auth="login"`。
- **Tab 切换**：两个 `role="tab"` 按钮 + 两块 `role="tabpanel"` 表单，用 `aria-selected` 与 `hidden` 同步显隐。
- **校验**：表单加 `novalidate` 关闭浏览器默认提示，改由 JS 校验，错误文案写在每个字段下方的 `.err`。
- **校验规则**：账号为 3–20 位字母/数字/下划线，或合法邮箱；密码 6–16 位且不含空格；注册时两次密码必须一致。
- **布局稳定**：`.err` 设 `min-height: 20px`，错误出现时不会把下方按钮顶下去。
- **提交**：校验通过 → 关闭弹窗 + 顶部提示"校验通过，本页未接入后端"。**不存储、不上传任何数据。**

### 9. 家长关爱 `.care`

- 单边强调：`border-left: 8px solid`，其余三边 2px 淡边框，用粗细对比替代整块高饱和底色。
- 文案明确"仅供参考，具体以官方为准"，链接指向官网，`target="_blank"` + `rel="noopener noreferrer"`。

### 10. 页脚 `.site-foot`

- 上排 `.foot-top` 用 `display: flex` + `flex-wrap: wrap` + `space-between`，窄屏自动换行成上下两段。
- 免责声明 `.foot-note` 限制 `max-width: 74ch`，避免行长过长难读。

### 11. 全局提示 `.toast`

- `position: fixed; left: 50%; bottom: 28px; transform: translateX(-50%)` 居中。
- 显隐靠 `.is-on` 切换 `opacity` 与 `translate`，配合 `pointer-events: none` 不挡点击。
- `role="status"` + `aria-live="polite"`，读屏软件会播报提示内容。
- 所有"未接入真实链路"的入口（下载、卡片、模组中心等）统一走这一条反馈，页面上不存在点了没反应的按钮。

---

## 六、技术点详解

### 6.1 盒子模型

- 全局重置：`* { margin: 0; padding: 0; box-sizing: border-box; }`
- 用 `border-box` 的原因：`width` 直接等于元素的最终占位宽度，`padding` 和 `border` 向内挤，栅格按百分比分配时不会溢出。若用默认的 `content-box`，`width: 33.33%` 再加左右 padding 就会超过 100%，出现横向滚动条。
- 典型例子：`.card` 有 2px 边框 + 内部 padding，仍然严格等于 Grid 单元格宽度。

### 6.2 弹性布局 Flex（一维排列）

| 位置 | 用法 |
| --- | --- |
| `.topbar` | 横向排列 logo / 导航 / 按钮，`space-between` |
| `.brand` | 图标与文字垂直居中，`gap: 10px` |
| `.hero` | `align-items: flex-end`，让文案贴底对齐 |
| `.hero-actions` | 按钮组横排，`flex-wrap: wrap` 窄屏自动换行 |
| `.btn` | `inline-flex` + `align-items: center` + `justify-content: center` 实现文字居中 |
| `.card` / `.card-body` | 纵向排列，`flex: 1` 撑满等高 |
| `.dl-item`、`.trait` | 图标与文字行内对齐 |
| `.notice` | 标签 / 标题 / 日期三段，中间段 `flex: 1` 占据剩余空间 |
| `.foot-top` | `flex-wrap: wrap` 实现窄屏折行 |
| `.auth-tabs` | 两个 Tab 等分宽度 |
| `.field` | `flex-direction: column`，标签、输入框、错误提示纵向堆叠 |

关键点：Flex 子项默认 `min-width: auto`，遇到长内容会把容器撑破，所以 `.notice-title` 显式写了 `min-width: 0`。

### 6.3 网格布局 Grid（二维栅格）

| 位置 | 列数变化 |
| --- | --- |
| `.dl-grid` | 2 列 → 768px 起 3 列 |
| `.cards` | 1 列 → 768px 2 列 → 1100px 4 列 |
| `.steps` | 1 列 → 768px 3 列 |
| `.traits` | 1 列 → 500px 2 列 → 1100px 4 列 |
| `.hero-arrow`、`.hero-dot`、`.modal`、`.modal-close` | `display: grid` + `place-items: center` 做单元素双轴居中 |
| `.menu-btn` | `position: relative`，三根 span `left/top: 50%` + `translate(-50%,-50%)` 精确共点（图标要三线合一，grid 行高不可控） |

**为什么不用 `auto-fit` / `auto-fill`**：它们按容器宽度自动推算列数，在 375px 手机屏上容易多算出一列，把卡片挤成"一字一行"。本项目所有栅格都显式写 `repeat(N, 1fr)`，列数完全由断点控制。

**避免末行孤卡**：卡片数 4，列数只走 4 → 2 → 1，跳过 3 列（4 % 3 = 1，会出现 3 + 1 的尴尬排布）。

### 6.4 定位与层叠

| 定位方式 | 元素 | 说明 |
| --- | --- | --- |
| `fixed` | `.topbar`、`.nav-mobile`、`.toast`、`.modal` | 相对视口固定，滚动不动 |
| `absolute` | `.hero-slides`、`.hero-img`、`.hero-veil`、`.hero-arrow`、`.hero-nav`、`.modal-close` | 相对最近的定位祖先定位 |
| `relative` | `.hero`、`.dl-bar`、`.hero-inner`、`.card-media`、`.step`、`.modal-card` | 作为 absolute 子元素的定位参照，自身不偏移 |
| `sticky` | 未使用 | 顶栏用 fixed 即可，无需 sticky |

`inset: 0` 是 `top/right/bottom/left: 0` 的简写，用来让遮罩层和图片铺满父容器。

**z-index 层级表**（只在定位元素上生效）：

| z-index | 元素 |
| :--: | --- |
| 0 | `.hero-slides`（轮播图片层） |
| auto | `.hero-veil`（渐变遮罩，靠 DOM 顺序压在图片上） |
| 2 | `.hero-inner`（文案层） |
| 3 | `.dl-bar` |
| 4 | `.hero-arrow`、`.hero-nav` |
| 55 | `.nav-mobile` |
| 60 | `.topbar` |
| 90 | `.toast` |
| 120 | `.modal` |

### 6.5 颜色系统（CSS 自定义属性）

全部颜色定义在 `:root`，共 12 个颜色变量（另有 `--shadow` 阴影与 `--maxw` 容器宽度两个非颜色变量）：

| 变量 | 色值 | 用途 |
| --- | --- | --- |
| `--ink` | `#0d131b` | 页面主背景（近黑蓝） |
| `--ink-2` | `#121a24` | 次级区块背景（下载条、三步区） |
| `--panel` | `#161f2a` | 卡片、面板底色 |
| `--panel-2` | `#1b2531` | 悬停时的面板色 |
| `--line` | `rgba(255,255,255,.10)` | 常规分割线、边框 |
| `--line-strong` | `rgba(255,255,255,.22)` | 强调边框、悬停边框 |
| `--stone` | `#8d939b` | 石灰色，普通标签底 |
| `--grass` | `#5c9b3c` | 主色（草绿），主按钮、logo |
| `--grass-bright` | `#9ad35f` | 强调色，悬停、描边、当前状态 |
| `--ember` | `#efa347` | 辅助强调色（余烬橙），公告标签 |
| `--cloud` | `#eef2f4` | 正文文字色（非纯白） |
| `--muted` | `#a3afba` | 次要文字、说明文字 |

配色逻辑：深色底 + 一个主色（草绿）+ 一个辅助色（余烬橙），不超过三色体系；正文用 `--cloud` 而非纯白，减少长时间阅读的刺眼感。

### 6.6 字体与排版

- **字体栈**：`"PingFang SC", "HarmonyOS Sans SC", "Microsoft YaHei", "Noto Sans SC", system-ui, sans-serif`
  不引入外部 webfont，原因：避免字体请求失败导致的文字闪烁（FOUT）和首屏变慢，同时保证离线可用。
- **基准**：`font-size: 16px`，`line-height: 1.75`（无衬线中文正文的行高比英文略大，1.7–1.8 阅读更舒适）。
- **字号体系**（层级靠字号 + 字重 + 行高建立，不靠字体种类堆叠）：

| 层级 | 字号 | 字重 | 行高 |
| --- | --- | --- | --- |
| 首屏主标题 | `clamp(40px, 9vw, 86px)` | 900 | 1.06 |
| 区块标题 | `clamp(26px, 5.4vw, 36px)` | 900 | 1.25 |
| 卡片标题 | 19px | 800 | 1.35 |
| 正文 | 15–16px | 400 | 1.75 |
| 辅助说明 | 13–14px | 400 | 1.5–1.6 |

- **流式字号**：`clamp(最小值, 视口比例, 最大值)` 让标题随屏幕宽度连续缩放，不必为每个断点写一遍字号。
- **行长控制**：用 `ch` 单位限制段落宽度（1ch ≈ 一个数字"0"的宽度），如 `.hero p.lead { max-width: 34ch }`、`.section-head p { max-width: 46ch }`、`.foot-note { max-width: 74ch }`，避免宽屏上一行文字过长、眼睛回行困难。
- **字距**：标题与英文品牌名加 `letter-spacing: .02em`，小标签加 `.05em`–`.06em`。

### 6.7 边框、阴影与圆角

- **圆角为 0**：`border-radius` 全程未使用，边框全部为直角，配合方块游戏的视觉语言。这是有意的风格选择，不是遗漏。
- **硬投影**：`box-shadow: 6px 6px 0 rgba(0,0,0,.32)`——第二个值之后没有模糊半径，直接是一块实色偏移，形成"像素块"的立体感。用到的位置：`.btn`、`.card:hover`、`.top-cta`、`.modal-card`、`.toast`。
- **按压反馈**：`:active` 时把元素平移 3px、投影缩到 2px，模拟"按下去"的物理感。
- **内阴影**：`.brand-mark` 用 `inset 0 -9px 0 #8a5a37` 做出"草方块"下半部分的泥土层。

### 6.8 背景与伪元素

- **网格底纹**：`body` 叠两层 `repeating-linear-gradient`，一层画横线、一层画竖线，间距 28px，透明度 `.028`，形成极淡的方格纸质感，呼应方块主题。
- **伪元素**：`.nav-desktop a::after`（下划线动画）、`.card-more::before`（文字前的小方块），都通过 `content: ""` 生成了无意义内容的纯装饰元素，不额外增加 HTML 标签。
- **遮罩**：`.hero-veil` 用两层 `linear-gradient` 叠加——纵向从深到透明再回到深，保证首屏顶部和底部文字都清晰；横向从左侧较深到右侧较浅，让左侧文案区有对比度。

### 6.9 过渡与动画

- **过渡（transition）**：只给需要变化的属性写，避免 `transition: all` 造成意外动画。
  - 按钮：`transform / box-shadow / background-color`，`.15s`
  - 卡片：`.2s`；卡片内图片：`transform .5s cubic-bezier(.2,.7,.2,1)`
  - 导航下划线：`transform .22s`
  - 轮播图：`opacity .9s`
  - 提示条：`opacity / transform .2s`
- **关键帧（@keyframes）**：`rise` 从 `translateY(20px) + opacity: 0` 到原位，`.62s`，用 `cubic-bezier(.22,.7,.2,1)` 做轻微回弹；首屏四个元素依次延迟 `0 / .06 / .13 / .19s`，形成一次编排好的入场，而不是全页每个区块都挂一个动画。
- **动效降级**：`@media (prefers-reduced-motion: reduce)` 时关闭 `scroll-behavior: smooth`；`prefers-reduced-motion: no-preference` 时才播放入场动画；轮播在 reduce 下不自动切换。对晕动症用户友好。

### 6.10 响应式（移动优先）

- 基础样式按 **375px** 宽度编写，再用 `min-width` 逐级增强，这是移动优先的标准写法（不是先写桌面再往回压）。
- 断点与变化：

| 断点 | 主要变化 |
| --- | --- |
| 默认（<500px） | 全部单列；显示汉堡菜单；导航与下载按钮隐藏 |
| `min-width: 500px` | 特性小格 2 列 |
| `min-width: 768px` | 下载列表 3 列；卡片 2 列；三步 3 列；首屏加高 |
| `min-width: 900px` | 显示桌面导航、登录按钮、下载按钮、轮播箭头；隐藏汉堡 |
| `min-width: 1100px` | 卡片 4 列；特性 4 列；关爱面板加大内边距 |
| `min-width: 1280px` | 容器左右内边距 18px → 24px |

- **容器**：`.wrap { max-width: 1200px; margin: 0 auto; padding: 0 18px }`，内容居中且两侧留白，超宽屏不会无限拉伸。
- **锚点偏移**：`section[id] { scroll-margin-top: 86px }`，解决 `fixed` 顶栏遮挡锚点标题的问题。
- **触控热区**：`.menu-btn`、`.hero-arrow`、`.hero-dot` 均为 44×44px；输入框 `min-height: 46px`、字号 `16px`（低于 16px 时 iOS 会自动放大页面）；`.top-login` 是桌面端文字入口，高度 40px。

### 6.11 图片处理

- `img { display: block; max-width: 100% }`：消除行内图片底部的基线间隙，且不撑破容器。
- **首屏图**：`object-fit: cover` + `object-position: center 42%`，把画面重心（城堡塔楼）留在可视区，避免裁掉主体。
- **卡片图**：容器 `aspect-ratio: 3 / 2` 固定比例，图片 `width: 100%; height: 100%; object-fit: cover`，不同尺寸的原图都能铺满不变形。
- **加载策略**：首屏第一张图 `fetchpriority="high"` 优先加载；卡片图加 `loading="lazy"` 延迟加载，减少首屏请求。

### 6.12 表单与校验

- 结构：每个字段是 `.field` → `<label for>` + `<input id>` + `<span class="err">`，`label` 与 `input` 通过 `for/id` 绑定，点标签也能聚焦输入框。
- `novalidate`：关闭浏览器默认气泡，统一由 JS 输出中文提示。
- 校验函数 `checkAccount(inputId)` 同时处理"空值"和"格式"两种情况；`setErr(inputId, msg)` 负责写入错误文案并给父容器加 `.has-error`（红色边框）。
- 正则：

```js
var EMAIL_RE = /^[^\s@]+@[^\s@]+\.[^\s@]{2,}$/;   // 基本邮箱格式
var ACC_RE   = /^[A-Za-z0-9_-]{3,20}$/;           // 3–20 位字母、数字、下划线、连字符
```

- 校验项：账号非空且格式合法；登录密码 ≥6 位；注册密码 6–16 位且不含空格；两次输入一致。
- 通过后关闭弹窗并用提示条反馈，**不存储、不发送**——这是静态页面的边界，页面内已注明。

### 6.13 JavaScript 交互

代码组织：全部包在一个 IIFE `(function(){ ... })()` 中，变量不外泄到全局，避免污染。

| 功能 | 实现要点 |
| --- | --- |
| 顶栏滚动状态 | `scroll` 事件 + `{ passive: true }`（不阻塞滚动），比较 `window.scrollY > 40` |
| 汉堡菜单 | `classList.toggle('is-open')`，同步 `aria-expanded` 与 `aria-label` |
| 轮播 | `setInterval` 6 秒；`goTo(n)` 用取模实现循环；点击后重置计时 |
| 模态框 | `openModal/closeModal` 切 `hidden` 属性；打开时锁 `body.overflow`；记录并还原焦点 |
| 关闭方式 | 关闭按钮、点击遮罩（`e.target === m`）、`Esc` 键三种 |
| 详情渲染 | `DETAILS` 数组模拟接口数据；`createElement('p')` + `textContent` 逐段插入 |
| 表单校验 | 提交时 `preventDefault()`，逐字段校验后决定是否放行 |
| 统一反馈 | `showToast(msg)` + `setTimeout` 2.4 秒后移除 `.is-on`，重复调用先 `clearTimeout` |
| 事件委托 | 在 `document` 上监听一次点击，用 `e.target.closest('[data-xxx]')` 判断意图 |

**为什么用事件委托**：页面里带 `data-demo` 的入口有十几个，如果每个都单独绑 `addEventListener`，代码量大且新增元素还要重新绑定。委托到 `document` 后，任何新元素只要带对应 `data-*` 属性就自动生效。

**为什么用 `textContent` 而不是 `innerHTML`**：详情正文来自变量，用 `innerHTML` 拼接会让其中的 HTML 标签被解析，存在 XSS 风险；`textContent` 把所有内容当纯文本，安全且性能更好。

### 6.14 无障碍（Accessibility）

- **语义结构**：`<header>` → `<main>` → `<section>` → `<footer>`，每个区块有 `aria-label` 或可见标题。
- **键盘可达**：`:focus-visible` 给所有可聚焦元素 3px 绿色描边 + 3px 偏移，键盘 Tab 时清晰可见。
- **状态同步**：汉堡按钮 `aria-expanded`、Tab 按钮 `aria-selected`、轮播圆点 `aria-current`、提示条 `aria-live="polite"`。
- **装饰隐藏**：纯装饰的 SVG 与图标容器加 `aria-hidden="true"`，避免读屏软件念出无意义内容。
- **图片替代文本**：所有 `<img>` 都有具体描述性的 `alt`，不是"图片 1"。
- **动效尊重**：`prefers-reduced-motion` 下关闭平滑滚动、入场动画和轮播自动播放。

---

## 七、关键数值速查

| 项目 | 数值 |
| --- | --- |
| 内容最大宽度 | 1200px（`--maxw`） |
| 容器左右内边距 | 18px（≥1280px 时 24px） |
| 基准字号 / 行高 | 16px / 1.75 |
| 断点 | 500 / 768 / 900 / 1100 / 1280（均为 min-width） |
| 首屏最小高度 | 620px（≥768px 时 660px） |
| 首屏内边距 | 上 112px / 下 84px（≥768px：140 / 96） |
| 轮播间隔 | 6000ms，切换过渡 0.9s |
| 顶栏滚动阈值 | 40px |
| 提示条显示时长 | 2400ms |
| 最小触控热区 | 44×44px（汉堡、轮播箭头、圆点）；输入框高 46px |
| 硬投影 | `6px 6px 0 rgba(0,0,0,.32)` |
| 网格底纹间距 | 28px |
| 卡片图比例 | 3 : 2 |
| 主色 / 强调色 | `#5c9b3c` / `#9ad35f` |

---

## 八、评分点对照表

| 考核维度 | 本项目对应内容 | 位置 |
| --- | --- | --- |
| 页面结构 | header / main / section / footer 语义分区，15 个功能单元 | 全文 |
| 导航栏 | 固定顶栏 + 桌面导航 + 汉堡抽屉菜单 + 锚点滚动 | `.topbar`、`.nav-mobile` |
| 轮播图 | 3 图淡入淡出、自动播放、手动切换、圆点指示、动效降级 | `.hero-slides` |
| 列表 | 下载入口列表、卡片列表、步骤列表、资讯列表 | `.dl-grid`、`.cards`、`.steps`、`.notice-list` |
| 详情 | 资讯点击 → 详情弹窗（标题 / 标签 / 日期 / 正文） | `#detailModal` |
| 登录注册 | Tab 切换双表单 + 前端校验 + 错误提示 | `#authModal` |
| 表单 | label 关联、占位提示、逐字段校验、错误态样式 | `.field`、`.err` |
| 页脚 | 品牌、导航、免责声明 | `.site-foot` |
| 盒模型 | 全局 `border-box` | `*` 选择器 |
| 弹性布局 | 顶栏、按钮、卡片、资讯行等 10+ 处 | 见 6.2 |
| 网格布局 | 4 组栅格 + 3 处单元素居中 | 见 6.3 |
| 定位布局 | fixed / absolute / relative 全覆盖 + 层级表 | 见 6.4 |
| 字体排版 | 字体栈、字号体系、clamp 流式、ch 行长 | 见 6.6 |
| 颜色体系 | 12 个 CSS 变量，主色 + 辅助色 | 见 6.5 |
| 响应式 | 移动优先 + 5 个断点 | 见 6.10 |
| 动画效果 | 过渡、关键帧入场、动效降级 | 见 6.9 |
| JavaScript | 轮播、模态框、校验、事件委托、数据渲染 | 见 6.13 |
| 无障碍 | 语义标签、aria、焦点管理、替代文本 | 见 6.14 |

---

## 九、常见提问与回答要点

**Q1：为什么所有元素都设 `box-sizing: border-box`？**
因为想让 `width` 等于元素最终占位宽度。栅格里写 `repeat(4, 1fr)` 时，如果卡片还有 padding 和 2px 边框，`content-box` 会让每张卡总宽超出 1fr，四张卡挤爆一行。`border-box` 让 padding 和 border 向内挤，宽度严格可控。

**Q2：Flex 和 Grid 怎么区分使用？**
一维排列用 Flex（导航一行、按钮一行、卡片的图文纵向堆叠）；二维栅格用 Grid（下载入口、卡片墙、三列流程）。换列数时 Grid 只改 `grid-template-columns` 一行，Flex 要改 `flex-basis` 和换行逻辑，所以栅格场景用 Grid 更省事。

**Q3：`position: fixed` 的导航会不会遮挡锚点跳转？**
会。所以加了 `section[id] { scroll-margin-top: 86px }`，浏览器滚动到锚点时自动多留出顶栏高度。这是 `scroll-margin` 的典型用法。

**Q4：为什么有的元素设了 `z-index` 却不生效？**
`z-index` 只对**已定位**元素（`relative` / `absolute` / `fixed` / `sticky`）或 flex/grid 子项生效。本项目所有 `z-index` 都写在定位元素上。另外父元素如果形成新的层叠上下文，子元素的 `z-index` 只在该上下文内比较。

**Q5：首屏三张图是怎么叠在一起的？**
`.hero-slides` 用 `position: absolute; inset: 0` 铺满首屏，里面三个 `<img>` 同样 `absolute + inset: 0`，全部重合。只给当前那张加 `.is-active`（`opacity: 1`），其余 `opacity: 0`。渐变遮罩 `.hero-veil` 在 DOM 中排在图片之后，盖在图片上方；文案层 `.hero-inner` 用 `z-index: 2` 压在最上层。

**Q6：轮播为什么用 `opacity` 而不是 `display`？**
`display: none → block` 无法参与过渡，图片会"啪"地跳变，而且会引起重排。`opacity` 变化只触发合成，性能更好，还能做淡入淡出。

**Q7：轮播怎么实现循环？**
`cur = (n + 总数) % 总数`。索引为 0 时点"上一张"，`(0 - 1 + 3) % 3 = 2`，自然跳到第三张，不用写 if 判断。

**Q8：自动轮播会不会干扰用户？**
三个处理：用户点击箭头或圆点后重置计时器；系统开启"减少动态效果"时不自动播放；圆点和箭头都是真实可聚焦按钮，键盘也能操作。

**Q9：卡片 hover 上浮为什么用 `transform` 而不是 `margin`？**
`transform` 不改变文档流，不会引起周围元素重排，动画由 GPU 合成，更流畅；改 `margin` 会触发重排，还可能让相邻卡片跟着抖动。

**Q10：卡片图片比例不一致怎么办？**
容器用 `aspect-ratio: 3 / 2` 锁定比例，图片 `object-fit: cover` 裁切填满。`cover` 保证不留黑边，代价是裁掉边缘，所以用 `object-position` 控制保留哪一部分（首屏图设为 `center 42%`，保住城堡塔楼）。

**Q11：移动优先具体是怎么写的？**
基础样式全部按手机宽度写，`@media (min-width: ...)` 里只做增强。CSS 里没有一条 `max-width` 媒体查询，这就是移动优先的判定标准。

**Q12：为什么栅格不用 `auto-fit`？**
`auto-fit` / `auto-fill` 按容器宽度自动算列数，375px 屏上容易算出比预期多一列甚至把卡片压成一字宽。显式 `repeat(N, 1fr)` 让列数完全由断点决定，可控。

**Q13：四张卡片为什么不排三列？**
4 张卡排 3 列会剩 1 张单独挂在第二行，视觉上不平衡。所以列数走 4 → 2 → 1，任何断点都不会出现孤卡。

**Q14：`clamp()` 是什么？**
`clamp(最小值, 理想值, 最大值)`。`clamp(40px, 9vw, 86px)` 表示标题在 40–86px 之间随视口等比变化：小屏不小于 40px 保证可读，大屏不超过 86px 避免过大。比给每个断点单独写字号更连续。

**Q15：`ch` 单位是什么？为什么要用它控制段落宽度？**
`ch` 是当前字体中"0"字符的宽度。中文正文一行 30–40 个全角字最舒服，用 `ch` 限制 `max-width` 就能稳定控制行长。宽屏下如果不限制，一行可能排到 100 多字，眼睛回行容易串行。

**Q16：表单为什么不用 `required` 属性，要自己写校验？**
浏览器原生校验的气泡样式不可控、提示是浏览器默认语言，且不同浏览器表现不一致。所以用 `novalidate` 关闭原生校验，改由 JS 统一输出中文提示，也方便做"账号或邮箱"这种复合规则。

**Q17：错误提示出现时页面会跳动吗？**
不会。每个 `.err` 都设了 `min-height: 20px`，无论有没有文字都占住这 20px，所以错误文案出现时下方元素位置不动。

**Q18：两个正则分别是什么意思？**
`/^[^\s@]+@[^\s@]+\.[^\s@]{2,}$/`：开头到 `@` 之间不能有空格和 `@`，`@` 后同样不能有空格和 `@`，然后必须有一个点，点后面至少 2 个字符。`/^[A-Za-z0-9_-]{3,20}$/`：3 到 20 位的字母、数字、下划线或连字符。前者校验邮箱，后者校验账号。

**Q19：详情数据从哪来？为什么不用 `innerHTML`？**
`DETAILS` 数组模拟后端返回的 JSON，`openDetail(index)` 取对应项渲染。用 `createElement` + `textContent` 而不是 `innerHTML`，因为内容一旦包含 `<script>` 之类的字符串，`innerHTML` 会把它当标签解析，存在 XSS 风险。

**Q20：模态框怎么防止背景滚动？关闭后焦点去哪？**
打开时设 `document.body.style.overflow = 'hidden'` 锁住滚动，关闭时恢复为空字符串。打开前用 `lastFocus` 记住当前焦点元素，关闭时 `.focus()` 还原，键盘用户的 Tab 位置不会丢失。

**Q21：事件委托是什么？为什么用它？**
把监听器绑在父级（这里是 `document`）而不是每个子元素上，点击时通过 `e.target.closest('[data-demo]')` 找到真正被点的元素。好处是：只绑一次、性能更好、后加的元素自动生效、不用为每个按钮写一遍代码。

**Q22：`passive: true` 是什么意思？**
告诉浏览器这个滚动监听不会调用 `preventDefault()`，浏览器可以立即滚动而不必等待 JS 执行完，移动端滚动更跟手。

**Q23：为什么不做圆角和渐变按钮？**
这是有意的设计决策，不是漏写。视觉方向参照方块游戏的像素界面：直角、粗边框、无模糊硬投影。整个页面 `border-radius` 为 0，`box-shadow` 全是不带模糊的实色偏移，保持风格统一。

**Q24：页面上不能真下载、不能真登录，怎么解释？**
这是纯静态项目，没有后端与数据库。因此所有外部动作（下载、进入模组中心、登录注册、资讯正文）都做了**明确的前端反馈**：入口点击弹提示，表单完成格式校验后提示"未接入后端"。页面页脚也注明了这一点。既保证没有"点了没反应"的死按钮，也不假装实现了不存在的功能。

---

## 十、已知边界

1. **无后端**：登录/注册只做前端格式校验，不存储、不发送；刷新后状态清空。
2. **资讯为占位内容**：3 条示例数据，标注"示例"，不包含任何真实公告或活动规则。
3. **图片为 AI 生成**：方块风格示意图，非官方素材，仅用于排版演示。
4. **浏览器兼容**：使用 `aspect-ratio`、`clamp()`、`:focus-visible`、`inset`、`gap`，需 Chrome 88+ / Edge 88+ / Firefox 89+ / Safari 15+。不支持 IE。
5. **未实现**：真实搜索、多语言、深色/浅色主题切换、分页加载。

---

## 十一、与参考官网的差异及可继续扩展的方向

本页是**参照 mc.163.com 的版式逻辑原创重写**的静态练习，不是其源码副本。两者主要差异与改造思路：

| 位置 | 参考官网 mc.163.com | 本项目 | 差异原因与改进 |
| --- | --- | --- | --- |
| 首屏 | 全屏主视觉 + 醒目下载按钮 + 平台角标 | 轮播 3 张场景图 + 主副标题 + 双按钮 | 用轮播同时演示"叠层定位 + 定时器 + 状态类"，教学信息量更高；若要更贴近，可改为单张大图配视频背景 |
| 平台入口 | 首屏即铺 7 个平台入口 + 资产同步专区 | 顶栏 1 个下载按钮 + 独立 `.dl-bar` 6 个平台格 | 官网要一屏解决"我在哪玩"，本项目把入口下移避免首屏过挤；改进可把 6 格提回首屏右侧 |
| 功能呈现 | "平台 × 功能" 11 行矩阵（跨平台兼容、模组中心、畅玩计划、网络游戏、我的山头、联机、成就、局域网、光追、家长关爱、方块守护） | 4 张图文卡片 + 4 条卖点小格 | 矩阵信息密度高但排版复杂；本项目用 Grid 卡片替代，答辩时可按需扩展为 11 行两列表格 |
| 资讯 | 10+ 条，带"新闻/公告"标签、MM/DD 日期、"查看所有新闻" | 3 条示例，标签 + 标题 + 日期三栏，点击开详情弹窗 | 数量为演示；改进是接 JSON + "加载更多"，并为标签加筛选 |
| 账号 | 真实登录体系 | 前端校验的登录/注册弹窗，提交仅提示 | 无后端，按"明确反馈"处理，不假装成功 |
| 动效 | 视频背景、滚动视差、逐块入场 | 仅首屏编排入场 + hover 反馈 | 静态项目控制体积与性能；改进可用 IntersectionObserver 做滚动渐显 |

**可继续扩展的方向**：

- 资讯列表接入真实 JSON，增加"加载更多"与分类筛选
- 轮播支持触摸滑动（`touchstart` / `touchend` 计算位移）
- 表单改为真实接口对接，加入 loading 态与请求失败提示
- 引入 `localStorage` 记住登录态（仅演示，需说明不安全）
