# Paper & Ink — Warm Editorial Workspace Pack

> **先说一句**：这份 README 都是我让 AI 写的，我一眼都没看，直接把整个仓库丢给你自己的 AI 让它帮你配就行。个人建议用 **6.3 Astra**（思考程度随便，反正别用 Sol不然你到时候就老实了）。

一套面向 **Obsidian**、**T3 Code**、**Antigravity** 与**桌面壁纸**的暖纸深墨（Warm Editorial / Paper & Ink）主题、首页样式与手绘轮廓填充 SVG 资源包，支持浅色纸面与午夜深色双模式。

> **开源说明**：本仓库中的所有个人笔记链接、本地私有路径与个人模型脚本均已移除；`obsidian/themes/Claude Warm` 保留原作者署名（`author: "Amo"`），其余首页布局 CSS、手绘 SVG、T3 Code / Antigravity 主题配置与壁纸均整理自本人的日常使用版本。

## 效果预览

| Obsidian — Study | Obsidian — Reading Room |
| :---: | :---: |
| ![Obsidian Study](previews/obsidian-study.png) | ![Obsidian Reading Room](previews/obsidian-reading-room.png) |

| Antigravity — Paper & Ink | T3 Code — Paper & Ink |
| :---: | :---: |
| ![Antigravity Paper & Ink](previews/antigravity-paper-and-ink.png) | ![T3 Code Paper & Ink](previews/t3-code-paper-and-ink.png) |

| Paper Garden — Daylight | Paper Garden — Midnight |
| :---: | :---: |
| ![Paper Garden Light](wallpapers/Paper-Garden-light.png) | ![Paper Garden Dark](wallpapers/Paper-Garden-dark.png) |

## 目录结构

```text
.
├── obsidian/
│   ├── themes/Claude Warm/       # Obsidian 暖色基础主题（浅色 / 深色）
│   ├── snippets/study-desk.css   # Study 与 Reading Room 两套首页 CSS 布局
│   ├── templates/                # 通用脱敏版 Study.md 与 Reading Room.md 示例
│   └── assets/
│       ├── Study/                # Study 首页铅笔回环主图 + 5 张书架封面 SVG
│       └── ReadingRoom/          # Reading Room 书与清茶主图 + 3 张学科插画 SVG
├── t3-code/
│   ├── paper-and-ink.json        # T3 Code 浅色 / 深色主题配置与自定义 CSS
│   └── paper-and-ink.png         # 配套浅 / 深双模式首屏插画底图
├── antigravity/
│   └── paper-and-ink/            # Antigravity 插件包（浅色 / 深色主题 + 7 个 SVG）
├── previews/                     # README 展示用实机示意图
└── wallpapers/
    ├── Paper-Garden-light.png    # 浅色桌面壁纸（2000 × 1300）
    └── Paper-Garden-dark.png     # 午夜深色桌面壁纸（2000 × 1300）
```

## 配色与字体速查

| 用途 | 浅色模式 | 深色模式 |
| --- | --- | --- |
| 主画布背景 | `#F7F1E5` | `#2A1E16` |
| 侧栏与次级背景 | `#EFE6D6` | `#21170F` |
| 卡片与浮层表面 | `#FFFDF8` | `#37291F` |
| 主文字（深墨 / 暖白） | `#3E2A1E` / `#141413` | `#F7F1E5` / `#FAF9F5` |
| 次级文字 | `#695949` / `#5E5D59` | `#C6B49B` |
| 分割线 | `#DBCCB8` / `#C9BCA6` | `#534031` / `#61493A` |
| 强调色 / 链接 | `#AD4929` / `#804222` | `#D97757` / `#E8B4A0` |

- **字体回退**：`study-desk.css` 优先匹配 `Anthropic Serif` / `Anthropic Sans`，本机未安装时自动回退至 `Georgia` / `Songti SC` 与 `-apple-system` / `PingFang SC`。如需指定其他开源衬线字体，直接修改 `study-desk.css` 中的 `--serif`、`--sans` 和 `--book` 变量即可（常见替代：`Source Serif 4`、`Newsreader`、`Inter`）。

---

## 安装与使用

### 1. T3 Code（开箱即用）

1. 将 `t3-code/paper-and-ink.json` 与 `t3-code/paper-and-ink.png` 一起复制到 T3 Code 主题目录（macOS 默认路径：`~/.t3/userdata/themes/`）。
2. 在 T3 Code 外观设置中选择 **Paper & Ink**；同时包含 `light` 与 `dark` 变体，新对话顶部 5 枚插画会随浅/深色自动切换。

### 2. Antigravity（开箱即用）

1. 将 `antigravity/paper-and-ink/` 整个目录复制到 Antigravity 插件目录（macOS 默认路径：`~/.gemini/config/plugins/paper-and-ink/`）。
2. 在设置中启用该插件，并在外观里选择 **Paper & Ink**（浅色）或 **Paper & Ink — Midnight**（深色）。

### 3. 桌面壁纸（Paper Garden）

直接使用 `wallpapers/Paper-Garden-light.png` 与 `wallpapers/Paper-Garden-dark.png`（`2000 × 1300`）作为浅色/深色系统壁纸即可。

### 4. Obsidian（主题开箱即用，首页建议交给你的 AI 助手按自己的 Vault 适配）

`Claude Warm` 主题和 `study-desk.css` 样式可以直接复制使用，但 **`Study.md` 与 `Reading Room.md` 两套首页原本是按我个人笔记库的目录、学科和书单定制的**——每个人的 Obsidian Vault 结构都不一样，直接照搬里面的双向链接会出现空链或与自己的分类不符。

#### 推荐做法：让你的 AI 编程助手（Codex / Claude Code / Antigravity / Cursor 等）自动适配

把本仓库下载到本地后，直接把下面这段提示词发给能访问你 Obsidian Vault 的 AI 助手（替换其中的两个本地路径即可）：

```text
请帮我把 Paper & Ink 主题和首页适配安装到我的 Obsidian Vault。

- 资源包路径：<填你下载的本仓库路径>/obsidian
- 我的 Obsidian Vault 路径：<填你的 Vault 路径>

请按以下步骤执行（严禁修改或删除我原有的任何笔记内容）：
1. 先只读扫描我的 Vault 目录结构、主要分类文件夹、常用笔记和书单/项目笔记。
2. 将资源包里的 themes/Claude Warm/ 复制到 <Vault>/.obsidian/themes/，将 snippets/study-desk.css 复制到 <Vault>/.obsidian/snippets/，将 assets/Study/ 与 assets/ReadingRoom/ 复制到 <Vault>/assets/（保持相对路径不变，确保暗色模式 SVG 反色生效）。
3. 参考 templates/Study.md 和 templates/Reading Room.md 的 frontmatter、callout 类型（study / subjects / shelf / opening / epigraph / catalogue）与排版约定，根据我自己的真实笔记目录和书单，为我在 Vault 根目录生成适配我个人结构的 Study.md 和 Reading Room.md（如果根目录已有同名文件，请先征求我同意或另存新名）。
4. 保留底部 Recent edits 的 Obsidian Bases 代码块，并过滤掉首页自身；如果我的 Obsidian 版本不支持 Bases，提醒我替换为 Dataview 或删去。
5. 完成后告诉我需要在 Obsidian「设置 -> 外观」里开启哪些主题与 CSS 片段。
```

#### 手动安装步骤（如偏好自行修改）

1. **安装主题**：将 `obsidian/themes/Claude Warm/` 复制到 `<Vault>/.obsidian/themes/`，在 `设置 -> 外观 -> 主题` 中启用 **Claude Warm**。
2. **启用 CSS 片段**：将 `obsidian/snippets/study-desk.css` 复制到 `<Vault>/.obsidian/snippets/`，在 `设置 -> 外观 -> CSS 代码片段` 中打开 `study-desk`。
3. **复制插画**：将 `obsidian/assets/Study/` 与 `obsidian/assets/ReadingRoom/` 复制到 `<Vault>/assets/`（暗色模式自动反色规则依赖 `Study/*.svg` 与 `ReadingRoom/*.svg` 路径）。
4. **改写模板**：将 `obsidian/templates/Study.md` 与 `Reading Room.md` 复制到 Vault 根目录，把其中的 `[[Topics/...]]` 与 `[[Books/...]]` 替换为你自己的真实笔记链接，并切换至**阅读视图（Reading View）**查看排版效果。
5. **前置说明**：
   - 底部 `Recent edits` 依赖 Obsidian 核心插件 **Bases**（需 Obsidian 1.9+ 并在 `设置 -> 核心插件` 中开启）；旧版本可替换为 Dataview 查询或删去。
   - `Reading Room.md` 中的 `[!epigraph]` 为可选导语栏，支持直接写句子或嵌入单篇笔记，不需要可直接删除。
   - 如想给书架或主题替换自己的原创手绘插画，推荐配合同系列插画 Skill 仓库 **`claude-editorial-illustration`**（`https://github.com/linyushuo0818/claude-editorial-illustration`），直接让你的 AI 助手按同一套零描边轮廓填充语法为你的个人书单生成新 SVG；书架背景色由 `study-desk.css` 中的 `--cover` 变量控制。
