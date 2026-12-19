# Apple Liquid Glass — 面向 AI 编码智能体的苹果风设计技能（v3 · 反卡片版）

[English](./README.md) · [中文](./README.zh-CN.md)

> **纯白开放画布 + 全宽交替色带（`#ffffff` ↔ `#f5f5f7` ↔ `#1d1d1f`）+ 发丝线秩序 + 唯一不可错认的 L1 视觉主角。容器必须靠内容赢取，液态玻璃只在图层真正重叠处点到为止。**

一个可移植的、纯 Markdown 形式的 **skill**，教 AI 编码智能体（Claude Code、Antigravity、Codex 及任何能读 skill 文件的 agent）做出**真正像 `apple.com` / Apple Newsroom / Apple Compare / macOS 的网页与 iOS 界面**。它不是供 import 的组件库，而是一套**视觉架构 + 主次决策纪律**——专治 AI 默认产出“满屏圆角信息卡片堆叠、扁平无主次”的通病。

<p align="center">
  <img src="examples/screenshots/v3-06-bilingual-zh-showcase.png" width="880" alt="Apple Liquid Glass v3 中文实测 — 开放白底 L1 主视觉、无框指标条、非对称实拍与发丝快讯">
</p>

---

## v3 解决什么核心问题

让任何大模型做一个“干净的苹果风页面”，通常会掉进两个 AI 味陷阱：

1. **碎片化花哨卡片**：满屏描边卡片、彩色底色、彩色左边条、到处糊 `backdrop-filter`、Inter 字体。
2. **更隐蔽的“平庸白盒堆叠”**：就算告诉模型“极简、留白、统一白面板”，模型依然习惯在灰底上把**每一个板块、指标、指南、列表**都套进圆角白底投影盒里——整页重量级完全一致，看起来极其扁平。

**v3（Anti-Card Edition）** 把“克制与主次”升级为**机械可执行的构图规则 + 无框原语库**：

- **画布默认法则反转（开放白底 + 全宽色带交替）**：Web 默认纯白开放画布 `#ffffff`，通过全宽交替色带（`#ffffff` ↔ `#f5f5f7` ↔ `#1d1d1f`）+ 大呼吸留白（`56–96px`）+ `1px` 发丝线建立秩序，而不是万物装白盒。
- **容器配额硬上限（`< 30%`）**：纯文字条目、KPI 指标、FAQ、参数表、新闻快讯**严禁**放进独立卡片。*(在同一份多板块真实数据的盲测对比中，浮起圆角盒面积占比从 v2 的 **45–46%** 降至 v3 的 **< 4%**。)*
- **写代码前强制 3 行主次契约（Hierarchy Contract）**：先锁定全页唯一 **L1** 视觉主角（`H1 / 正文 ≥ 2.5×`）、非对称 **L2** 承接（`1.35fr 1fr` 或 `4fr 7fr`）与无框高密度 **L3** 发丝列表，并强制**相邻区块节奏交替**（禁止面板叠面板、卡片网格叠卡片网格）。
- **玻璃是调味，不是主菜**：带顶边高光（`inset 0 1px 0 rgba(255,255,255,0.65)`）的 `backdrop-filter: saturate(180%) blur(20px)` **只出现在图层真正重叠处**——吸顶导航、召唤式浮层、暗色带内带折射光球的彩色 CTA。
- **双语光学排版与温和流式动效**：系统 SF / 苹方栈 + `font-optical-sizing: auto`，严格 `400 / 500 / 600 / 700` 四档字重（彻底杜绝中文字体 `550`/`650` 跳重），`:lang(en)`（`1.65`）/ `:lang(zh)`（`1.85`）自动分流行高字距，同心圆角公式（$R_{\text{inner}} = \max(6\text{px}, R_{\text{outer}} - \text{padding})$），零延迟 `:active { scale(0.97) }` 按压反馈、可打断 CSS 过渡、零 LCP 阻断淡入动画与温和三信号无障碍降级。

---

## 效果实测 — 用 v3 生成的真实多板块页面

以下截图均取自用 v3 规范直接落版的真实双语内容页，重点展示每个核心特征点：

### 1. 纯白开放画布 + 强尺度反差 L1 主角
无图头条不硬塞假渐变占位块，也不套卡片外框——直接靠纯白画布、`3.6×` 标题正文反差、精准动作按钮与发丝双栏导读立住首屏，底部自然过渡到 `#f5f5f7` 全宽浅灰带。

<p align="center">
  <img src="examples/screenshots/v3-01-open-canvas-hero.png" width="880" alt="纯白开放画布与 L1 大字号主视觉">
</p>

### 2. 无框大数字条（Naked Stat Strip）+ 非对称 `1.35fr 1fr` 主推区
用 `tabular-nums` 裸数字 + `1px` 发丝竖线替代“4 个等宽 KPI 小白卡”；下方用左大实拍图 + 右侧高密度发丝快讯打破均分卡片墙的平庸感。

<p align="center">
  <img src="examples/screenshots/v3-02-stat-strip-asymmetric.png" width="880" alt="无框大数字条与非对称实拍聚焦和发丝快讯">
</p>

### 3. `720px + 300px` 出版级双栏发丝列表
正文直接落在开放白底上：顶部单行可滑分段胶囊（`.seg`），有实拍图的条目右侧锁定 `16:10` 比例防抖动，无图条目保持干净纯文字行（零假占位图）；右栏配无框赛道目录与 `CLS = 0` 预留位。

<p align="center">
  <img src="examples/screenshots/v3-03-editorial-open-list.png" width="880" alt="720px + 300px 开放式发丝列表与右栏索引">
</p>

### 4. `#1d1d1f` 全宽暗色硬件陈列带 + 点睛 Liquid Glass CTA
借鉴 `apple.com` 的明暗节奏切换：全宽深色画布陈列真实硬件摄影，拉出整页视觉起伏，底部仅用一处带模糊光球折射的液态玻璃彩色 CTA 收尾。

<p align="center">
  <img src="examples/screenshots/v3-04-dark-showcase-cta.png" width="880" alt="全宽深色硬件陈列带与液态玻璃 CTA">
</p>

### 5. Liquid Glass 正确落点：可召唤、可打断的材质化搜索浮层
按搜索按钮或 `/` 键召唤 `.glass-sheet`，模糊 + 缩放 + 透明度同步材质化展开（纯 CSS `transition` 中途可无缝打断），可清晰看到底层内容透过 `saturate(180%) blur(20px)` 产生的真实折射与顶部迎光边。

<p align="center">
  <img src="examples/screenshots/v3-05-liquid-glass-sheet.png" width="880" alt="液态玻璃材质化搜索浮层">
</p>

### 6. App / iOS 移动端外壳（`app.md`）
做手机端界面时，`app.md` 补齐精确规格 iPhone 设备框、滚动折叠大标题导航、玻璃 Tab Bar（搭配 `icons.md` 精选线性图标）与底边升起 Sheet。详见 `examples/wallet.html`。

<p align="center">
  <img src="examples/screenshots/05-app-wallet.png" width="300" alt="iOS 钱包屏 — 设备框、余额头图、统一交易列表">
  &nbsp;&nbsp;
  <img src="examples/screenshots/06-app-sheet.png" width="300" alt="从底边升起的 Sheet">
</p>

---

## 安装

克隆到你的智能体 skills 目录即可生效：

**Claude Code：**
```bash
git clone https://github.com/naplesblue/apple-design-skill.git \
  ~/.claude/skills/apple-liquid-glass
```

**通用智能体目录（Antigravity / `~/.agents/skills`）：**
```bash
git clone https://github.com/naplesblue/apple-design-skill.git \
  ~/.agents/skills/apple-liquid-glass
```

**已安装旧版？直接拉取升级到 v3：**
```bash
git -C ~/.claude/skills/apple-liquid-glass pull
```

全部是纯 Markdown + CSS + 单文件 `reference.html`，无构建步骤、无外部依赖。

**触发词：** 「Apple style」「liquid glass」「做成 apple.com 那样」「干净 / 高级 / 极简 UI」「苹果风」「液态玻璃」。

---

## 工作方式

两种模式：

- **Build（构建）**：先输出 **3 行主次契约（L1 / L2 / L3）** → 读 `design-system.md` → 引入 `tokens.css` → 从 `patterns.md` 选交替节奏配方 → 优先使用 `components.md` 的 5 个无框原语（按需搭配 `editorial.md` / `app.md` / `icons.md` / `motion.md`）→ 对照 `reference.html` → 跑完 `checklist.md` P0/P1 门禁。
- **Review（评审）**：`review.md` 先对现有页面做 3 秒**眯眼测试**与**剥壳测试**，定位真正的渲染样式层，按 P0/P1/P2 输出带 `file:line` 定位的整改清单并映射回 v3 token。

**与框架无关**：纯 HTML/CSS 片段可直接翻译到 React / Vue / Svelte / Astro / Tailwind，只需保持精确 token、开放画布交替色带与克制玻璃边界。

---

## 文件清单

| 文件 | 作用 |
|---|---|
| `SKILL.md` | 入口——v3 反卡片哲学、强制 3 行主次契约、工作流、反 AI slop 清单与自检。 |
| `design-system.md` | 完整规格：开放画布与交替色带、`< 30%` 容器配额、双语 `:lang()` 光学排版、同心圆角、投影与玻璃高光/Vibrancy 规则。 |
| `tokens.css` | `:root` 变量（`--canvas`、`--band-alt`、`--band-dark`、`--space-section`、`:lang()` 规则）、5 个无框原语基础样式、`.glass-*`、`:active` 按压与三信号温和无障碍降级。 |
| `components.md` | 可复制代码库：置顶 5 个反卡片/非对称原语（`.band`、`.stat-strip`、`.lead-grid`、`.open-list`、`.ed-split`）+ 吸顶玻璃导航、单行可滑分段胶囊、彩色玻璃 CTA；旧 `.panel`/`.card` 降级并写明严格边界。 |
| `editorial.md` | 长文/评测/对比扩展：`720px + 300px` 开放双栏、无框发丝规格对比矩阵、`CLS = 0` `.ad-slot`、报头与纯文字快讯行。 |
| `patterns.md` | 主次契约模板、相邻区块节奏交替配方、容器宽度（`720` / `1080` / `1120`）与反卡片决策树。 |
| `motion.md` | 交互层流体动效：`pointer-down` 零延迟反馈、临界阻尼、纯 CSS 可打断过渡、触发锚点同路径进出、materialize、温和 reduced-motion。 |
| `app.md` | **App / iOS 外壳层**：精确规格 iPhone 设备框、状态栏、大标题折叠导航、玻璃 Tab Bar、底边升起 Sheet、安全区。 |
| `icons.md` | **线性图标层**：精选 [Lucide](https://lucide.dev) 24 格内联 SVG，默认 `currentColor` 灰阶、仅在动作/激活态上主色。 |
| `checklist.md` | 独立 P0/P1 完成门禁：眯眼测试、剥壳测试、零纯文字卡片、相邻节奏交替、尺度反差、CWV 与无障碍。 |
| `review.md` | 评审模式审计流程，将卡片墙/无 L1 焦点/纯文字卡片列为 P0 红线。 |
| `reference.html` | 零依赖单文件活体样式真值页（内置中英切换），浏览器直接打开对标视觉效果。 |

---

## 核心自检门禁（P0 / P1 节选）

- **眯眼测试（P0）**：页面缩至 25% 看轮廓，能否 1 秒指出唯一 **L1** 视觉中心？满屏均匀圆角块直接判返工。
- **剥壳测试（P0）**：去掉所有卡片背景和投影后，仅靠字号、字重、对齐与留白，信息层级是否依然成立？
- **零纯文字卡片与 `< 30%` 配额（P0）**：纯文字、KPI 指标、FAQ、参数表、快讯严禁装进独立卡片；浮起圆角盒总占比 `< 30%`。
- **相邻节奏交替与尺度反差（P1）**：相邻两个区块禁止使用同一种容器结构；`H1 / 正文 ≥ 2.5×`；区块间距 `≥ 2×` 区块内元素间距。
- **克制玻璃与零 LCP 伤害（P0/P1）**：`backdrop-filter` 仅用于导航 / 浮层 / 彩色 CTA（带顶边高光）；静态正文与异步列表零 `opacity: 0 → 1` 淡入；温和 `prefers-reduced-motion`（禁用 `0.01ms` 一刀切）。

---

## 致谢与许可

- **动效层**（`motion.md`）改编自 [emilkowalski/skills](https://github.com/emilkowalski/skills) 的 `apple-design`（MIT © Emil Kowalski），蒸馏自 Apple WWDC 流体界面与排印演讲。
- **图标路径**（`icons.md`）取自 [Lucide](https://lucide.dev)（ISC 许可 © Lucide Contributors）。
- 其余 © 2026 naplesblue。
- **[MIT 许可证](./LICENSE)**——自由使用、修改、分发；保留声明即可。

与 Apple Inc. 无隶属或背书关系。「Apple」「macOS」及相关商标归 Apple Inc. 所有。本 skill 教的是一套*视觉语言*，不含任何 Apple 素材。
