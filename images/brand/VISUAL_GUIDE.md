# PIPIXIA 视觉方案规范

本文件定义 README 与配套素材统一的视觉基调。所有素材均已生成并落地在 `images/brand/`，
文案、版式与图片风格保持一致，可直接应用于当前项目。

---

## 一、风格基调

**一句话定调**：深空紫夜 + 粉紫霓虹的玻璃拟态科技感，主体克制、发光有度。

| 维度 | 规范 |
|---|---|
| 气质 | 高级、沉稳、偏开发者审美；不卡通、不廉价、不花哨 |
| 材质 | 3D 玻璃拟态（glassmorphism）+ 细腻体积光 + 轻微胶片颗粒 |
| 光感 | 单一主光源 + 边缘轮廓光（rim light），避免多光源杂乱 |
| 密度 | 主体居中占画面 55–65%，四周留出暗场呼吸空间 |
| 禁忌 | 画面内出现任何文字 / 字母 / 数字 / 水印（文字由 HTML 或后期合成叠加） |
| 一致性锚点 | 所有素材共享同一组配色与同一套材质语言，跨图切换不跳戏 |

> **为什么不用浅色**：项目前端 UI 为浅色暖调（`--bg: #F7F7F5`、`--accent: #D4A07A`）。
> README 视觉采用深色是**刻意区分**——文档主视觉走品牌展示层，产品界面走实际使用层，
> 二者不冲突。截图外框模板内部即使用真实的浅色 UI 底色（`#F7F7F5`），保证截图贴进去不违和。

---

## 二、配色规范

### 品牌主色（渐变）

| 名称 | 色值 | 用途 |
|---|---|---|
| 霓虹粉 Pink | `#FF7EB6` | 渐变起点、强调短线、高亮 |
|  orchid 紫 | `#C86BFA` | 渐变中段 |
| 电光紫 Violet | `#8B5CF6` | 渐变终点、图标主色 |

标准渐变：`linear-gradient(135deg, #FF7EB6 0%, #C86BFA 55%, #8B5CF6 100%)`

### 背景色

| 名称 | 色值 | 用途 |
|---|---|---|
| 深空底 Base | `#0B0714` | 所有素材主背景 |
| 夜空次底 | `#1A1030` | 背景渐变终点、暗角提亮 |
| 卡片底 | `rgba(255,255,255,0.04)` | README 表格 / 卡片底色（配合 `1px` 描边） |

### 文字色

| 名称 | 色值 | 用途 |
|---|---|---|
| 主文字 | `#F4F0FD` | 标题、正文 |
| 次文字 | `#C8BAE6` | 副标题、说明 |
| 弱文字 | `#8E7FB0` | 注释、脚注 |

### 产品 UI 色（截图外框内部使用）

| 名称 | 色值 | 来源 |
|---|---|---|
| UI 底色 | `#F7F7F5` | `frontend/src/app/globals.css` → `--bg` |
| UI 强调 | `#D4A07A` | 同上 → `--accent` |
| 窗口标题栏 | `#EEEEEC` | 同上 → `--bg-inset` |

---

## 三、构图规范

| 素材类型 | 比例 | 构图规则 |
|---|---|---|
| 首页主视觉横幅 | 16:10（1536×936） | 主体居左 1/3，右侧 40% 留白给标题；标题块左对齐并加暗场遮罩 |
| 项目标识 / 吉祥物 | 1:1 | 主体居中，四周等距留白，透明背景 |
| 功能卡片插画 | 1:1 | 主体居中占 55–65%，四角暗角，中心留出视觉焦点 |
| 截图展示背景 | 16:10 | 极低对比，仅左下 / 右上角有柔光，中心大面积留空 |
| 图标 | 1:1（24×24 网格） | 统一 `1.8` 描边、圆头圆角、线性渐变描边 |

### 主视觉标题合成规则

- 标题字体：DIN Alternate Bold（`104px`），字间距紧凑，左对齐
- 标题填充：横向品牌渐变（粉 → 紫）
- 标题背后叠加 `20px` 高斯模糊的同色辉光（透明度约 110/255）
- 标题下方：`92×5px` 圆角强调短线，颜色 `#FF7EB6`
- 标题块区域压暗 78%（椭圆径向遮罩），确保文字与背景对比度
- 副标题：PingFang SC `32px`，主文字色；再次级 `24px`，次文字色

---

## 四、素材清单

所有素材位于 `images/brand/`，均为已生成、可直接使用的成品。

| 文件 | 尺寸 | 用途 | 状态 |
|---|---|---|---|
| `hero-cover.png` | 1536×936 | README 顶部主视觉（已合成标题） | ✅ 可直接用 |
| `hero-banner.png` | 1536×936 | 纯净版主视觉（无文字，可复用） | ✅ 可直接用 |
| `mascot-3d.png` | 1024×1024 | 3D 玻璃拟态吉祥物，透明底 | ✅ 可直接用 |
| `logo-mark.svg` | 120×120 | 扁平标识（吉祥物正面简化版） | ✅ 可直接用 |
| `logo-lockup.svg` | 420×120 | 标识 + 字标组合 | ✅ 可直接用 |
| `feature-memory.png` | 926×926 | 功能卡片：长期记忆 | ✅ 可直接用 |
| `feature-context.png` | 926×926 | 功能卡片：上下文管理 | ✅ 可直接用 |
| `feature-subagent.png` | 926×926 | 功能卡片：子 Agent 协作 | ✅ 可直接用 |
| `feature-skill.png` | 926×926 | 功能卡片：Skill 离线进化 | ✅ 可直接用 |
| `showcase-backdrop.png` | 1536×936 | 截图展示背景（纯净） | ✅ 可直接用 |
| `screenshot-frame.png` | 1536×936 | 浏览器窗口外框模板（合成素材的母版） | ✅ 内部使用 |
| `shot-chat.png` | 1600×1000 | 界面截图：对话主界面（工具轨迹 + 思考链） | ✅ 真实截图 |
| `shot-memory.png` | 1600×1000 | 界面截图：记忆看板 | ✅ 真实截图 |
| `shot-approval.png` | 1600×1000 | 界面截图：写覆盖审批流 | ✅ 真实截图 |
| `shot-subagent.png` | 1600×1000 | 界面截图：子 Agent 协作 | ✅ 真实截图 |
| `shot-timeline.png` | 1600×1000 | 界面截图：运行时事件流 | ✅ 真实截图 |
| `shot-skills.png` | 1600×1000 | 界面截图：技能管理 | ✅ 真实截图 |
| `shot-tools.png` | 1600×1000 | 界面截图：工具面板 | ✅ 真实截图 |
| `shot-config.png` | 1600×1000 | 界面截图：配置中心 | ✅ 真实截图 |
| `icons/*.svg` | 24×24 | 10 枚线性图标 | ✅ 可直接用 |

### 图标清单

`memory` · `context` · `subagent` · `skill` · `tool` · `sandbox` · `local` · `observe` · `queue` · `stream`

统一规格：`viewBox="0 0 24 24"`、描边 `1.8`、圆头圆角、渐变描边、无填充。

---

## 五、图片生成描述（Prompts）

以下描述可直接复用于图片生成工具，产出与现有素材同一风格的新图。
**通用后缀**（每条都要加）：

```
dark premium tech aesthetic, 3D glassmorphism, cinematic rim lighting,
soft volumetric light, subtle film grain, centered composition,
dark vignette edges, absolutely no text, no letters, no numbers, no watermark, 8k, highly detailed
```

### 5.1 首页主视觉横幅（纯净版）

```
Ultra-wide premium developer-tool hero banner, deep space violet-black background
(#0B0714 to #1A1030 gradient), a stylized cute mantis shrimp mascot character rendered in
glossy 3D glassmorphism floating in the left third, glowing pink-to-violet gradient body
(#FF7EB6 to #8B5CF6), surrounded by abstract neural network nodes, flowing translucent data
ribbons, floating memory crystal shards and orbiting translucent glass UI cards, soft
volumetric light beams, generous clean negative space on the right side for text overlay
```
- 尺寸：`1536x1024`（生成后裁掉底部 8.5% 水印区 → 1536×936）
- 质量：`high`

### 5.2 3D 吉祥物

```
Glossy 3D glassmorphism mascot of a cute confident mantis shrimp character, body in smooth
pink to violet gradient (#FF7EB6 to #8B5CF6), clean bold silhouette, large expressive friendly
eyes, two glowing antennae, segmented shell with soft inner glow, subtle violet rim lighting,
perfectly centered, full body, isolated on transparent background, no ground shadow
```
- 尺寸：`1024x1024`，`background: transparent`
- **注意**：生成结果的透明背景常被烘焙成灰白棋盘格，需用"中性浅色 + 边缘泛洪填充"抠图
  （本次已处理，产物为 `mascot-3d.png`）

### 5.3 功能卡片插画

统一模板：`Dark premium tech illustration for a feature card: {主题}. Deep violet-black background (#0B0714). {主体描述}, floating particles, soft volumetric glow, centered subject occupying the middle 60 percent, minimal, elegant`

| 主题 | 主体描述 |
|---|---|
| 长期记忆 | `A glowing translucent glass brain-like archive made of stacked crystalline memory blocks, connected by thin luminous pink and violet threads` |
| 上下文管理 | `A tall translucent glass container of glowing light particles being compressed and funneled downward through three narrowing luminous rings into a compact bright core, sense of flow and compression` |
| 子 Agent 协作 | `One larger glowing glass orb node at center connected by luminous pink-violet light threads to five smaller orbiting glass orb nodes, each small node with a tiny distinct geometric core, orbital rings` |
| Skill 离线进化 | `A vertical sequence of three ascending translucent glass stepping platforms, each holding a small glowing crystal that grows brighter and more refined from bottom to top, thin luminous pink-violet light path connecting them, a gate-like glowing arch at the top` |

- 尺寸：`1024x1024`，质量 `high`，生成后裁掉右下角水印区

### 5.4 截图展示背景

```
Wide dark premium backdrop for a product screenshot showcase. Deep violet-black background
(#0B0714 to #1A1030), very subtle large soft pink and violet aurora glow in the lower left
and upper right corners only, faint fine dot grid, faint flowing translucent data ribbons
along the bottom edge, extremely low contrast and uncluttered so a UI screenshot can sit on
top, large clean empty center, cinematic, no characters, no objects
```
- 尺寸：`1536x1024`，裁掉底部水印区

### 5.5 新增功能卡片

按 5.3 模板替换 `{主题}` 与 `{主体描述}` 即可，保持：
- 主体**单一**、居中、占 55–65%
- 配色只用品牌粉紫 + 深空底，不引入第三种色相
- 主体材质必须是"玻璃 / 晶体 / 光球"三者之一

---

## 六、README 版式建议

| 区块 | 版式规则 |
|---|---|
| 顶部主视觉 | 宽度 100%，不设固定宽度，适配各端 |
| 标题区 | 居中；H1 下方接一句话定位 + 三个关键词行 |
| 徽章 | 单行排列，每枚 6–8 个；用 `logoColor=white` 统一图标色 |
| 核心卖点 | 6 条，采用"三字短语 + 说明"结构，便于扫读 |
| 功能展示 | 2×2 表格布局，图片宽度 100%，标题与说明居中 |
| 核心设计 | H2 → H3 两级；每节"结论先行 + 机制展开 + 图示" |
| 界面预览 | 外框模板 + 明确替换说明，不放占位假图 |
| 结尾引导 | 居中；Star 徽章 + 标识组合 + License |
| 分隔 | 大区块之间用 `---`，区块内用空行 |

### 写作规则

- 结论先行：每节第一句给出结论，再展开机制
- 数字保留：200K / 20% / 80% / 5% / 95% / 120 字符等已核实数值不得改写
- 不夸大：不用"最强""完美""零配置"等无依据表述
- 截图未就绪时，明确标注"模板 / 待替换"，不放假截图

---

## 七、截图采集与合成方法

所有界面截图均为真实运行画面，采集与合成流程如下，便于后续更新：

1. **启动服务**：后端 `cd backend && python3 cli.py serve --port 8002`；前端 `cd frontend && npm run dev`（注意：如 WorkBuddy 沙箱拦截 Next.js 清理 `.next/dev/trace`，需脱离沙箱启动前端）。
2. **截屏**：Playwright（`channel: 'chrome'`）+ `deviceScaleFactor: 2`，视口 1600×950；`waitUntil: 'load'`（不要用 `networkidle`，SSE 长连接永远不会空闲）。
3. **触发各界面**：记忆看板/技能/工具/配置中心点击左侧 Rail 图标；审批弹窗需要"覆盖已有文件"（`writeApproval: on_overwrite` 时必然触发，exec 命令在 `security: full` 下不会触发）；子 Agent 用一句话引导 spawn；事件时间线在 Inspector 的"心跳"标签页底部。
4. **合成**：深空背景 `showcase-backdrop.png` 上叠加浏览器外框（红黄绿按钮 + 地址栏）或悬浮卡片，内容圆角 + 高斯阴影，底部品牌色说明文字（`#CD C0EC`）。
5. **敏感信息**：截图前确认画面中不出现 API Key、绝对路径中的用户名等敏感内容。

---

## 八、待确认事项

| 事项 | 当前处理 | 说明 |
|---|---|---|
| 真实界面截图 | 已完成采集 | 对话/记忆/审批/子Agent/事件流/技能/工具/配置 共 8 张，均来自真实运行画面 |
| README 徽章中的框架版本 | 使用通用色徽章 | 未写具体版本号，避免与 `package.json` / `requirements.txt` 漂移 |
| 事件类型数量 | 改为"由 `Events` 工厂类统一构建" | 原 README 写"23 种"，实测工厂方法为 24 个，故不再写死数字 |
| 记忆召回预算 | 改为"在总字符预算内" | 原 `README.en.md` 写 40,000 字符，实际 `config.py` 默认 `budget_chars: 20000` |
| Skill 自动生成开关 | 改为 `auto_install` 默认关闭 | 原 README 写 `auto_evaluate`，代码中不存在该键；实际为 `mem.skill_evolution.auto_install: False` |
| 单文件字符上限 | 已删除该表述 | 原 README 写"单个文件限制 20,000 字符"，未在代码中定位到对应实现 |
