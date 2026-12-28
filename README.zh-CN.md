<p align="center">
  <img src="./assets/banner.svg" alt="awesome-design-skill — 134 种设计语言，一个 skill" width="1440">
</p>

<h1 align="center">Awesome-Design-Skill</h1>

<p align="center"><strong>134 套真实设计系统，一个 Agent Skill。告别人手一份的圆角卡片加紫色渐变。</strong></p>

<p align="center">
  <a href="./README.md">English</a> | <strong>简体中文</strong>
</p>

<p align="center">
  <a href="https://github.com/ZeiKis/awesome-design-skill"><img alt="stars" src="https://img.shields.io/github/stars/ZeiKis/awesome-design-skill?style=flat-square&color=3F46FF"></a>
  <a href="./LICENSE"><img alt="MIT 许可证" src="https://img.shields.io/badge/license-MIT-101310?style=flat-square"></a>
  <img alt="134 种设计语言" src="https://img.shields.io/badge/design%20languages-134-3F46FF?style=flat-square">
  <img alt="支持 Cursor、Claude Code、Codex、WorkBuddy" src="https://img.shields.io/badge/works%20with-Cursor%20%C2%B7%20Claude%20Code%20%C2%B7%20Codex%20%C2%B7%20WorkBuddy-101310?style=flat-square">
</p>

<p align="center"><sub>基于 <a href="https://github.com/VoltAgent/awesome-design-md">VoltAgent/awesome-design-md</a> 构建 · MIT License，Copyright (c) 2026 VoltAgent · 非官方项目，与 VoltAgent 及所引用品牌无关联或背书关系</sub></p>

你的编程 agent 已经能写任何页面了，只是它不知道该长什么样——于是每次都端出同一套圆角卡片、同一层柔和阴影、同一条最安全的渐变。这个 skill 给它一座「品味库」：**134 份从人们真心欣赏的网站里逆向拆解出的设计系统**——Stripe、Linear、Vercel、Anthropic、Apple、Figma、Raycast、Supabase——用的还是 agent 最吃得透的格式：一份叫 `DESIGN.md` 的纯 Markdown。

说一句「按 Stripe 的风格做一个定价页」，agent 就会打开 `design-md/stripe/DESIGN.md`，照着这个品牌真实的色板、字阶、间距节奏、组件规则和「不要做」清单来搭页面。不需要 Figma 插件，不需要 JSON schema，不需要 API key。

## 展示

<p align="center">
  <img src="./assets/showcase.svg" alt="24 张由真实 DESIGN.md token 生成的设计语言样本卡" width="1440">
</p>

<p align="center"><sub>134 里的 24 个。每张卡片的底色、文字色、强调色和色块都直接从对应品牌的 <code>DESIGN.md</code> 里读出来——没有一处是为了这张截图手调的。</sub></p>

## 工作方式

1. **你说出想要的调性**——一个品牌、一个网站，或者「像 X 但再暖一点」。
2. **Agent 定位品牌，只读一个文件**——`design-md/<brand>/DESIGN.md`，大约 30 KB 的 token 和规则，其他什么都不预加载。
3. **它照着这份规范搭**——色彩、字体层级、组件状态、间距网格、阴影层级、响应式断点。规范里写了「别」，它就不做。

这个 skill 刻意做得很「懒」：常驻上下文的只有一小段描述，直到任务真的需要某种设计语言；而且一次只读一个品牌。你的上下文窗口还是你的。

## 安装

目录名（`awesome-design-skill`）下必须直接放着 `SKILL.md`。下面四种方式挑一种顺手的即可。

### 方式一：一段提示词，让 agent 自己 clone

把下面这段话发给 Cursor、Claude Code、Codex、WorkBuddy，或任何能执行 shell 命令且有 git 的 agent：

```text
把 https://github.com/ZeiKis/awesome-design-skill 这个 Agent Skill 安装到你（当前运行的 agent）对应的 skills 目录里。用 git 把仓库 clone 进该目录（如果目录已存在，就拉取最新的 main），确保安装好的 awesome-design-skill 文件夹根部有 SKILL.md 和 design-md/。完成后告诉我怎么触发 awesome-design-skill，以及是否需要重启会话。
```

### 方式二：一段提示词，让 agent 下载（不需要 git）

如果 agent 能访问 URL 但环境里没有 git：

```text
把 https://github.com/ZeiKis/awesome-design-skill 这个 Agent Skill 安装到你（当前运行的 agent）对应的 skills 目录里。从 https://github.com/ZeiKis/awesome-design-skill/archive/refs/heads/main.zip 下载仓库的 zip，解压后把文件放到正确位置，确保安装好的 awesome-design-skill 文件夹根部有 SKILL.md 和 design-md/。完成后告诉我怎么触发 awesome-design-skill，以及是否需要重启会话。
```

### 方式三：一行命令

用的是开源的 [skills CLI](https://github.com/vercel-labs/skills)，它会自动识别你机器上的 agent 并把 skill 链接到对应目录。需要 Node.js 22.20+。已实测：它能解析本仓库、发现根目录下的单个 skill、安装到 `.agents/skills/awesome-design-skill`，并为 Claude Code、Cursor、Codex 等 agent 建立软链。

```bash
# 用户级（所有项目可用）
npx skills add ZeiKis/awesome-design-skill -g -y

# 仅当前项目
npx skills add ZeiKis/awesome-design-skill -y
```

### 方式四：手动 git clone

把仓库 clone 进 agent 会扫描的 skills 目录：

```bash
# Cursor（用户级）
git clone https://github.com/ZeiKis/awesome-design-skill.git ~/.cursor/skills/awesome-design-skill

# Claude Code（用户级）
git clone https://github.com/ZeiKis/awesome-design-skill.git ~/.claude/skills/awesome-design-skill

# Codex（用户级）
git clone https://github.com/ZeiKis/awesome-design-skill.git ~/.codex/skills/awesome-design-skill

# WorkBuddy（用户级）
git clone https://github.com/ZeiKis/awesome-design-skill.git ~/.workbuddy/skills/awesome-design-skill
```

想装在项目级？把同一个文件夹放到仓库里的 `.cursor/skills/`、`.claude/skills/`、`.codex/skills/`、`.workbuddy/skills/`，或通用的 `.agents/skills/` 下面即可。

| Agent | 项目级 | 用户级 |
|---|---|---|
| Cursor | `.cursor/skills/awesome-design-skill/` 或 `.agents/skills/awesome-design-skill/` | `~/.cursor/skills/awesome-design-skill/` 或 `~/.agents/skills/awesome-design-skill/` |
| Claude Code | `.claude/skills/awesome-design-skill/` | `~/.claude/skills/awesome-design-skill/` |
| Codex | `.codex/skills/awesome-design-skill/` | `~/.codex/skills/awesome-design-skill/` |
| WorkBuddy | `.workbuddy/skills/awesome-design-skill/` | `~/.workbuddy/skills/awesome-design-skill/` |

> Windows PowerShell 请把 `~` 换成 `$HOME`。装完后新开一个 agent 会话，skill 才会被加载。

用的 agent 不支持 skill 也没关系——直接把文件指给它：*「读一下 `design-md/stripe/DESIGN.md`，把它当作视觉规范来写页面。」*

## 使用

直接按名称调用 skill，或者只描述风格——大多数 agent 会依据描述自动触发：

```text
/awesome-design-skill 按 Stripe 的风格做一个定价页
```

```text
重新设计我们的仪表盘，做出 Linear 的感觉——暗色、信息密度高、低调但精致。
```

```text
给开发者工具做个落地页，用 Vercel 的设计语言。
```

```text
把这个文档站做得像 Anthropic：暖象牙纸底，衬线和无衬线混排。
```

```text
做一个 Spotify 暗色主题的移动端音乐 App UI，但品牌色只用在播放按钮上。
```

也可以明确混搭两份规范——「Stripe 的布局和字阶，Linear 的暗色表面」——agent 会同时读两个文件。

**当作人类可读的参考同样好用。** 把 `design-md/` 当灵感库来翻：每个文件开头都是 YAML 的色彩与字体 token，接着讲这套系统「为什么成立」。

## 一份 DESIGN.md 里有什么

```yaml
---
version: alpha
colors:
  primary: "#533afd"
  primary-deep: "#4434d4"
  ink: "#0d253d"
  canvas: "#ffffff"
  canvas-cream: "#f5e9d4"
  hairline: "#e3e8ee"
  ...
typography:
  display-xxl:
    fontFamily: "sohne-var, 'SF Pro Display', system-ui, -apple-system, sans-serif"
    ...
```

<p align="center"><sub><code>design-md/stripe/DESIGN.md</code> 的开头。每份规范都遵循同样的九段结构。</sub></p>

| # | 章节 | Agent 能学到什么 |
|---|---|---|
| 1 | 视觉主题与气质（Visual Theme & Atmosphere） | 整体情绪、信息密度，以及个性由什么承载 |
| 2 | 色板与角色（Color Palette & Roles） | 具名 token——哪个颜色用于画布、文字、强调、发丝线——而不是一堆 hex |
| 3 | 字体规则（Typography Rules） | 字族、字重、字号、字距、行高、回退字体栈 |
| 4 | 组件样式（Component Stylings） | 按钮、输入框、卡片、导航、表格，含各种状态 |
| 5 | 布局原则（Layout Principles） | 网格、最大宽度、留白节奏、对齐方式 |
| 6 | 层次与阴影（Depth & Elevation） | 阴影/描边体系，以及各层何时使用 |
| 7 | 该做与不该做（Do's and Don'ts） | 品味护栏——最有价值的部分 |
| 8 | 响应式行为（Responsive Behavior） | 断点以及布局如何折叠 |
| 9 | Agent 提示指南（Agent Prompt Guide） | 可直接粘贴的提示词和快速 token 速查 |

## 全部 134 个品牌

<details>
<summary><strong>展开完整索引</strong> —— 按行业分组，每一项都链接到它的 <code>DESIGN.md</code></summary>

**AI 与大模型平台**

| 品牌 | 风格气质 |
|---|---|
| [**Anthropic**](./design-md/anthropic/DESIGN.md) | AI 安全实验室。暖象牙纸底，无衬线引导句直接接衬线句，燕麦色药丸控件 |
| [**Character.AI**](./design-md/character/DESIGN.md) | AI 陪伴聊天。安静的锌灰外壳，单颗近黑药丸 CTA，悬浮式注册卡片 |
| [**Claude**](./design-md/claude/DESIGN.md) | Anthropic 的 AI 助手。暖陶土色强调，干净的编辑感版式 |
| [**Cohere**](./design-md/cohere/DESIGN.md) | 企业级 AI 平台。醒目渐变，数据感十足的仪表盘美学 |
| [**DeepSeek**](./design-md/deepseek/DESIGN.md) | 开源权重大模型实验室。浅蓝天空下的玻璃质感输入框，细体 Montserrat 标题 |
| [**ElevenLabs**](./design-md/elevenlabs/DESIGN.md) | AI 语音平台。暗色电影感界面，声波视觉语言 |
| [**Gemini**](./design-md/gemini/DESIGN.md) | Google 的 AI 助手。暖白聊天外壳，悬浮提示药丸，柔和天蓝光晕 |
| [**Hugging Face**](./design-md/huggingface/DESIGN.md) | AI 模型社区。开发者密度很高的白色站点，黑色药丸按钮，IBM Plex Mono 写仓库名 |
| [**Jobright**](./design-md/jobright/DESIGN.md) | AI 求职平台。春薄荷绿，黑色药丸按钮，窄体 Titillium 标题 |
| [**LangChain**](./design-md/langchain/DESIGN.md) | Agent 工程平台。近黑画布配冰蓝光，超细标题，等宽字体做界面口吻 |
| [**Midjourney**](./design-md/midjourney/DESIGN.md) | AI 图像生成。午夜靛蓝落地页配 JetBrains Mono，玻璃药丸按钮，近白应用外壳 |
| [**Minimax**](./design-md/minimax/DESIGN.md) | AI 模型服务。大胆暗色界面配霓虹点缀 |
| [**Mistral AI**](./design-md/mistral.ai/DESIGN.md) | 开源大模型厂商。法式极简，紫色调 |
| [**Ollama**](./design-md/ollama/DESIGN.md) | 本地跑大模型。终端优先，单色极简 |
| [**OpenAI**](./design-md/openai/DESIGN.md) | AI 研究与产品。近乎单色的编辑舞台，纸白底上的黑墨，满幅影像 |
| [**OpenCode AI**](./design-md/opencode.ai/DESIGN.md) | AI 编程平台。开发者导向的暗色主题 |
| [**Perplexity**](./design-md/perplexity/DESIGN.md) | AI 问答引擎。近白应用外壳，青墨色代替纯黑，半透明同色系填充 |
| [**Replicate**](./design-md/replicate/DESIGN.md) | 通过 API 运行模型。干净白画布，代码优先 |
| [**Runway**](./design-md/runwayml/DESIGN.md) | AI 创作工具平台，电影节式的编辑美学——电影感暗色头图、纸白阅读区、单一专有字体、纯黑药丸 CTA |
| [**Together AI**](./design-md/together.ai/DESIGN.md) | 开源 AI 基础设施。技术蓝图风格 |
| [**v0**](./design-md/v0/DESIGN.md) | AI 应用构建器。近乎单色的米白画布，单个提示框，字距收紧的 Geist 标题 |
| [**VoltAgent**](./design-md/voltagent/DESIGN.md) | AI agent 框架。虚空白画布，翡翠绿强调，终端原生气质 |
| [**xAI**](./design-md/x.ai/DESIGN.md) | Elon Musk 的 AI 实验室。冷峻单色，未来极简 |

**开发者工具与 IDE**

| 品牌 | 风格气质 |
|---|---|
| [**Bitbucket**](./design-md/bitbucket/DESIGN.md) | Git 代码托管。一种高饱和 Atlassian 蓝，Charlie Display 标题，药丸 CTA，斜切色带 |
| [**Cursor**](./design-md/cursor/DESIGN.md) | AI 优先的代码编辑器。利落暗色界面，渐变点缀 |
| [**Expo**](./design-md/expo/DESIGN.md) | React Native 平台。暗色主题，紧字距，代码中心 |
| [**GitHub**](./design-md/github/DESIGN.md) | 代码托管平台。方格纸网格构图，浅色与纯黑双主题，Mona Sans 标题 |
| [**GitLab**](./design-md/gitlab/DESIGN.md) | DevSecOps 平台。直角石墨与纸白色带，GitLab Sans，渐变点缀 |
| [**Jenkins**](./design-md/jenkins/DESIGN.md) | 开源自动化服务器。文档感白页，炭黑顶栏，深蓝页脚 |
| [**Lovable**](./design-md/lovable/DESIGN.md) | AI 全栈构建器。俏皮渐变，友好的开发者气质 |
| [**Nuxt**](./design-md/nuxt/DESIGN.md) | Vue 框架。原生暗色中性色，Outfit 标题字，单点薄荷绿强调 |
| [**Raycast**](./design-md/raycast/DESIGN.md) | 效率启动器。利落暗色边框，鲜艳渐变点缀 |
| [**Replit**](./design-md/replit/DESIGN.md) | AI 应用构建器兼 IDE。暖奶油画布，发光输入框，橙色操作按钮，蜜桃色 bento 卡片 |
| [**Retool**](./design-md/retool/DESIGN.md) | 内部工具搭建平台。暖炭灰配骨白，细体 Saans 标题，骨白药丸按钮，发丝线网格 |
| [**Storybook**](./design-md/storybook/DESIGN.md) | UI 组件工坊。午夜藏青首页配粉蓝辉光，明亮的白色组件目录页 |
| [**Superhuman**](./design-md/superhuman/DESIGN.md) | 极速邮件客户端。高级暗色界面，键盘优先，紫色辉光 |
| [**Svelte**](./design-md/svelte/DESIGN.md) | Web 框架。编辑感的近白纸面，DM Serif Display 标题，说明书式的阅读页 |
| [**Tailwind CSS**](./design-md/tailwindcss/DESIGN.md) | 原子化 CSS 框架。带淡线的白色绘图纸，超大紧字距 Inter 标题 |
| [**Vercel**](./design-md/vercel/DESIGN.md) | 前端部署平台。黑白精准，Geist 字体 |
| [**Vite**](./design-md/vite/DESIGN.md) | 前端构建工具。暗色发丝线分格，带电光紫的颗粒质感 |
| [**Warp**](./design-md/warp/DESIGN.md) | 现代终端。类 IDE 的暗色界面，块状命令 UI |

**后端、数据库与 DevOps**

| 品牌 | 风格气质 |
|---|---|
| [**Algolia**](./design-md/algolia/DESIGN.md) | 搜索与发现 API。午夜藏青色带，字距收紧的 Sora 标题，电光蓝渐变 CTA |
| [**CircleCI**](./design-md/circleci/DESIGN.md) | CI/CD 平台。冷灰色带配深藏青面板，细体 Inter 标题 |
| [**ClickHouse**](./design-md/clickhouse/DESIGN.md) | 高速分析数据库。黄色点缀，技术文档风格 |
| [**Composio**](./design-md/composio/DESIGN.md) | 工具集成平台。现代暗色配彩色集成图标 |
| [**Databricks**](./design-md/databricks/DESIGN.md) | 数据与 AI 平台。白色与暖石色带，深藏青绿区块，DM Sans 与 DM Mono |
| [**Docker**](./design-md/docker/DESIGN.md) | 容器平台。暖白底配近黑与电光蓝色带，GT Planar 字体 |
| [**HashiCorp**](./design-md/hashicorp/DESIGN.md) | 基础设施自动化。企业级干净黑白 |
| [**Mixpanel**](./design-md/mixpanel/DESIGN.md) | 产品分析。浅色发丝线分页，Garnett 字体，紫到珊瑚的棱镜渐变光 |
| [**MongoDB**](./design-md/mongodb/DESIGN.md) | 文档数据库。绿叶品牌色，开发者文档导向 |
| [**Netlify**](./design-md/netlify/DESIGN.md) | Web 部署平台。大圆角白色舞台，紧字距 Systemia 标题，电光青药丸 |
| [**Oracle**](./design-md/oracle/DESIGN.md) | 企业云与数据库软件。暖中性色阶梯，仅炭黑操作按钮，红色只留给字标 |
| [**PlanetScale**](./design-md/planetscale/DESIGN.md) | Serverless 数据库。纯文本手册感，单一 16px 等宽字号，ASCII 图示 |
| [**PostHog**](./design-md/posthog/DESIGN.md) | 产品分析。俏皮刺猬品牌，开发者友好的暗色 UI |
| [**Prisma**](./design-md/prisma/DESIGN.md) | TypeScript ORM 与数据库。纸纹上的柔白卡片，近黑药丸，Sora 标题 |
| [**Sanity**](./design-md/sanity/DESIGN.md) | 无头内容平台，暗色优先的编辑感营销站——112px 大标题，IBM Plex Mono 技术标注 |
| [**Sentry**](./design-md/sentry/DESIGN.md) | 错误监控。暗色仪表盘，数据密集，粉紫强调色 |
| [**Snowflake**](./design-md/snowflake/DESIGN.md) | 数据云。白色与冷灰色带，单一天空蓝操作色，厚重的 Texta 标题字 |
| [**Supabase**](./design-md/supabase/DESIGN.md) | 开源 Firebase 替代品。暗色翡翠绿主题，代码优先 |

**效率与 SaaS**

| 品牌 | 风格气质 |
|---|---|
| [**Arc**](./design-md/arc/DESIGN.md) | 浏览器。单页告别信，手写签名带，柔和的 Exposure 衬线体 |
| [**Basecamp**](./design-md/basecamp/DESIGN.md) | 项目管理。轮换粉彩画布上的文档式页面，黄色马克笔高亮 |
| [**Cal.com**](./design-md/cal/DESIGN.md) | 开源日程工具。干净中性 UI，开发者导向的简洁 |
| [**Gamma**](./design-md/gamma/DESIGN.md) | AI 演示文稿。从星空藏青到明亮天空的渐变，圆润的 ES Build 标题字 |
| [**GitBook**](./design-md/gitbook/DESIGN.md) | 文档平台。纸白页面，暖近黑药丸，热橙色标题高亮 |
| [**Intercom**](./design-md/intercom/DESIGN.md) | 客户消息。友好蓝色系，对话式 UI 模式 |
| [**Linear**](./design-md/linear.app/DESIGN.md) | 面向工程师的项目管理。极致极简、精准、紫色点缀 |
| [**Loom**](./design-md/loom/DESIGN.md) | 异步视频消息。利落白纸，自信钴蓝，蓬松圆润的曲面 |
| [**Mintlify**](./design-md/mintlify/DESIGN.md) | 文档平台。干净、绿色点缀、为阅读优化 |
| [**monday.com**](./design-md/monday/DESIGN.md) | 工作操作系统。厚重 Poppins 标题，电光靛蓝 CTA，多状态强调色板 |
| [**Notion**](./design-md/notion/DESIGN.md) | 一体化工作空间。暖调极简，衬线标题，柔和曲面 |
| [**Resend**](./design-md/resend/DESIGN.md) | 面向开发者的邮件 API。极简暗色主题，等宽字体点缀 |
| [**SAP**](./design-md/sap/DESIGN.md) | 企业业务软件。白色画布，扁平蓝色带，应用框架式外壳 |
| [**Todoist**](./design-md/todoist/DESIGN.md) | 任务管理。暖白页面，Graphik 标题，单一有触感的红色操作色 |
| [**Zapier**](./design-md/zapier/DESIGN.md) | 自动化平台。暖橙色，友好的插画驱动 |
| [**Slack**](./design-md/slack/DESIGN.md) | 团队沟通。茄紫色，俏皮的多彩点缀，高密度工作区 UI |

**设计与创意工具**

| 品牌 | 风格气质 |
|---|---|
| [**Airtable**](./design-md/airtable/DESIGN.md) | 表格与数据库的混合体。多彩、友好、结构化的数据美学 |
| [**Clay**](./design-md/clay/DESIGN.md) | 创意机构。有机形状，柔和渐变，艺术指导式排版 |
| [**Dribbble**](./design-md/dribbble/DESIGN.md) | 设计师作品展示与招聘。画廊优先的白页，Mona Sans，近黑药丸，粉色点缀 |
| [**Figma**](./design-md/figma/DESIGN.md) | 协作设计工具。鲜艳多色，俏皮而专业 |
| [**Framer**](./design-md/framer/DESIGN.md) | 网站构建器。大胆黑蓝，动效优先，设计感领先 |
| [**Miro**](./design-md/miro/DESIGN.md) | 可视化协作。亮黄强调色，无限画布美学 |
| [**Sketch**](./design-md/sketch/DESIGN.md) | Mac 设计工具。Inter 之上叠加不羁的衬线体，柔灰画布，带粉彩光晕的亮黑药丸 |
| [**Webflow**](./design-md/webflow/DESIGN.md) | 可视化建站。蓝色点缀，精致的营销站美学 |

**金融科技与加密**

| 品牌 | 风格气质 |
|---|---|
| [**Binance**](./design-md/binance/DESIGN.md) | 加密交易所。单色底上大胆的币安黄，交易大厅的紧迫感 |
| [**Chase**](./design-md/chase/DESIGN.md) | 个人银行。高饱和 Chase 蓝，开户流程单独用绿色，通篇 Open Sans |
| [**Coinbase**](./design-md/coinbase/DESIGN.md) | 加密交易所。干净的蓝色识别，信任导向，机构感 |
| [**Kraken**](./design-md/kraken/DESIGN.md) | 加密交易平台。紫色点缀的暗色 UI，数据密集的仪表盘 |
| [**Mastercard**](./design-md/mastercard/DESIGN.md) | 全球支付网络。暖奶油画布，轨道式药丸形状，编辑感的温度 |
| [**Mercury**](./design-md/mercury/DESIGN.md) | 初创企业银行。墨紫夜色世界，靛蓝操作药丸，轻量自研无衬线体 |
| [**NerdWallet**](./design-md/nerdwallet/DESIGN.md) | 个人理财比价平台。深云杉绿，薄荷水洗，近直角 |
| [**PayPal**](./design-md/paypal/DESIGN.md) | 数字支付。单色优先，超大 900 字重标题，满幅色彩瞬间 |
| [**Ramp**](./design-md/ramp/DESIGN.md) | 费用管理。近单色的白与石灰，一种 grotesque 字体，酸性青柠主色 |
| [**Revolut**](./design-md/revolut/DESIGN.md) | 数字银行。利落暗色界面，渐变卡片，金融科技式精准 |
| [**Square**](./design-md/squareup/DESIGN.md) | 商业平台。高对比展示衬线体，几何无衬线，Square 蓝药丸 CTA |
| [**Stripe**](./design-md/stripe/DESIGN.md) | 支付基础设施。标志性的紫色渐变，300 字重的优雅 |
| [**Wise**](./design-md/wise/DESIGN.md) | 跨境汇款。亮绿强调，友好清晰 |

**电商与零售**

| 品牌 | 风格气质 |
|---|---|
| [**Airbnb**](./design-md/airbnb/DESIGN.md) | 旅行平台。暖珊瑚强调，摄影驱动，圆润 UI |
| [**Meta**](./design-md/meta/DESIGN.md) | 科技零售商店。摄影优先，明暗二元表面，Meta 蓝 CTA |
| [**mydealz**](./design-md/mydealz/DESIGN.md) | 德国优惠社区。高密度白卡片信息流，冷热投票药丸，品牌绿 |
| [**Nike**](./design-md/nike/DESIGN.md) | 运动零售。单色 UI，超大号全大写 Futura，满幅摄影 |
| [**Saint Laurent**](./design-md/ysl/DESIGN.md) | 奢侈时装屋。严峻的黑白店面，小号大写 Helvetica，直角 |
| [**Shopify**](./design-md/shopify/DESIGN.md) | 电商平台。暗色优先的电影感，霓虹绿点缀，超细标题字 |
| [**Starbucks**](./design-md/starbucks/DESIGN.md) | 咖啡零售旗舰。四层大地绿体系，暖奶油画布，专有 SoDoSans 字体 |

**媒体与消费科技**

| 品牌 | 风格气质 |
|---|---|
| [**1win**](./design-md/1win/DESIGN.md) | 加密赌场与体育博彩。近黑画布，鲜绿操作色，密集的游戏卡片轨道 |
| [**Al Jazeera**](./design-md/aljazeera/DESIGN.md) | 全球新闻网络。平白纸面，密集 Roboto 标题，橙色签名与直播红 |
| [**Apple**](./design-md/apple/DESIGN.md) | 消费电子。高级留白，SF Pro，电影感影像 |
| [**DJI**](./design-md/dji/DESIGN.md) | 无人机与影像厂商。影棚式产品卡片，工程蓝药丸，紧字距 Open Sans |
| [**Ghost**](./design-md/ghost/DESIGN.md) | 开源发布平台。粗体 Inter，白、石板灰与藏青色带，小号黑色 6px 按钮 |
| [**HP**](./design-md/hp/DESIGN.md) | PC 与打印机厂商。纯白画布，HP 电光蓝信号 CTA，几何感 Forma DJR Micro，蓝色人字纹装饰 |
| [**IBM**](./design-md/ibm/DESIGN.md) | 企业科技。Carbon 设计系统，结构化蓝色色板 |
| [**NVIDIA**](./design-md/nvidia/DESIGN.md) | GPU 计算。绿黑能量感，技术力量美学 |
| [**Oura**](./design-md/oura/DESIGN.md) | 智能戒指健康品牌。暖纸奶油色，编辑感衬线体，大地色点缀 |
| [**Pinterest**](./design-md/pinterest/DESIGN.md) | 视觉发现平台。红色强调，瀑布流网格，图片优先 |
| [**PlayStation**](./design-md/playstation/DESIGN.md) | 游戏主机零售。三层表面频道布局，青色悬停缩放交互 |
| [**SpaceX**](./design-md/spacex/DESIGN.md) | 航天科技。冷峻黑白，满幅影像，未来感 |
| [**Spotify**](./design-md/spotify/DESIGN.md) | 音乐流媒体。暗底上的鲜艳绿，大胆字体，专辑封面驱动 |
| [**Suno**](./design-md/suno/DESIGN.md) | AI 音乐创作。近黑试听室，象牙色药丸按钮，Editorial New 衬线体 |
| [**The Verge**](./design-md/theverge/DESIGN.md) | 科技媒体。酸性薄荷与紫外光点缀，Manuka 标题字 |
| [**Threads**](./design-md/threads/DESIGN.md) | Meta 的社交应用。单色、内容优先的外壳，黑色药丸按钮，发丝线分隔帖子 |
| [**Uber**](./design-md/uber/DESIGN.md) | 出行平台。大胆黑白，紧字距，都市能量 |
| [**Vodafone**](./design-md/vodafone/DESIGN.md) | 全球电信品牌。纪念碑式全大写展示字，Vodafone 红章节色带 |
| [**WIRED**](./design-md/wired/DESIGN.md) | 科技杂志。纸白大报密度，自研衬线体，墨蓝链接 |

**企业与咨询**

| 品牌 | 风格气质 |
|---|---|
| [**Deloitte**](./design-md/deloitte/DESIGN.md) | 全球咨询。炭黑导航，摄影头图压暗遮罩，果断的青绿强调色 |
| [**McKinsey**](./design-md/mckinsey/DESIGN.md) | 管理咨询。轻量大标题，满幅摄影，零圆角 |
| [**Palantir**](./design-md/palantir/DESIGN.md) | 数据与国防软件。冷峻暗色工业体系，技术等宽字体细节 |

**汽车**

| 品牌 | 风格气质 |
|---|---|
| [**BMW**](./design-md/bmw/DESIGN.md) | 豪华汽车。暗色高级表面，精准的德国工程美学 |
| [**BMW M**](./design-md/bmw-m/DESIGN.md) | 性能汽车。赛车运动式对比，M 色点缀，精准导向的布局 |
| [**Bugatti**](./design-md/bugatti/DESIGN.md) | 豪华超跑。影院级黑画布，单色的肃穆，纪念碑式标题字 |
| [**Ferrari**](./design-md/ferrari/DESIGN.md) | 豪华汽车。明暗对比的黑白编辑感，法拉利红用得极度克制 |
| [**Lamborghini**](./design-md/lamborghini/DESIGN.md) | 豪华汽车。纯黑殿堂，金色点缀，LamboType 自研新怪诞体 |
| [**Renault**](./design-md/renault/DESIGN.md) | 法国汽车。鲜艳极光渐变，专有 NouvelR 字体，零圆角按钮 |
| [**Tesla**](./design-md/tesla/DESIGN.md) | 电动车。极致做减法，电影感满屏摄影，Universal Sans |

**复古 Web（怀旧向）**

| 品牌 | 风格气质 |
|---|---|
| [**Dell（1996）**](./design-md/dell-1996/DESIGN.md) | 目录时代的企业网站。字面意义上的黑色页框，扁平色块「丝带卡片」，粗壮的 Helvetica Black 标题 |
| [**Nintendo.com（2001）**](./design-md/nintendo-2001/DESIGN.md) | 千禧年「主机金属」风。拉丝长春花蓝的斜面金属面板，半调网点碳黑导航泛着琥珀光，描边字体 |

</details>

## 常见问题

**一定要用 Cursor / Claude Code / WorkBuddy 吗？**
不用。任何能读文件的 agent 都行。支持 skill 的工具会自动加载；不支持的，直接告诉它该读哪份 `DESIGN.md` 即可。

**为什么不干脆把整套设计系统贴进对话里？**
可以，但 134 份加起来约 4 MB。这个 skill 在上下文里只常驻一小段描述，用到哪个品牌才按需读那一份约 30 KB 的规范——token 花在你真正要用的品牌上。

**字体包含在内吗？**
不含。专有字族（Söhne、Geist、Universal Sans 等）只在规范里「点名」。项目里没有该字体时，agent 会使用规范给出的回退字体栈并说明情况，不会私自下载或盗用字体。

**产出可以商用吗？**
规范描述的是公开可见的 CSS 值，定位是设计参考。你可以据此做自己的产品，但不要把产出冒充官方品牌物料，也不要再分发品牌 logo 或字标。详见[署名与许可](#署名与许可)。

**可以加自己的品牌吗？**
可以——按九段格式新增 `design-md/<slug>/DESIGN.md`，再把 slug 追加到 `SKILL.md` 的索引里。保持同样结构，skill 才能「盲读」。

**某份规范看着有问题？**
这些文档来自上游，原样保留。打包层面的问题（skill 加载、索引、本 README）在这里提 issue；某个品牌的分析本身，建议反馈到 [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md)。

## 仓库结构

```
awesome-design-skill/
├── SKILL.md             # skill 入口——何时触发、怎么用、134 个 slug 的索引
├── README.md            # 英文说明
├── README.zh-CN.md      # 本文件
├── design-md/<brand>/   # 每个品牌一份 DESIGN.md（+ 简短的 README.md）
├── assets/
│   ├── banner.svg       # README 头图
│   ├── showcase.svg     # 由真实 token 生成的 24 张样本卡墙
│   └── icon.svg         # 仓库图标
├── UPSTREAM_README.md   # 上游整理的分行业索引（逐字保留）
├── LICENSE              # MIT —— Copyright (c) 2026 VoltAgent
└── CONTRIBUTING.md      # 上游贡献说明
```

## 参与贡献

欢迎提 issue 和 PR，范围限于*这个 skill 包本身*：安装路径、触发描述、索引、缺失品牌、中英文 README 的修正。上游 `DESIGN.md` 内容保持不动，以便这份快照能追溯到来源——对分析本身的改进请去 [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md)。

## Star 历史

<p align="center">
  <a href="https://star-history.com/#ZeiKis/awesome-design-skill&Date">
    <img src="https://api.star-history.com/svg?repos=ZeiKis/awesome-design-skill&type=Date" alt="Star 历史" width="640">
  </a>
</p>

<p align="center"><sub>如果它让你下一个页面少了点千篇一律的味道，一颗 star 能帮下一个人找到它。</sub></p>

## 署名与许可

整套设计合集——所有 `design-md/` 文档、`LICENSE`、`CONTRIBUTING.md`、`assets/design-md-pro.svg` 和 `UPSTREAM_README.md`——来自 [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md)，采用 MIT 许可证，`Copyright (c) 2026 VoltAgent`。`LICENSE` 原样保留，原始 README 逐字保留为 `UPSTREAM_README.md`。`SKILL.md`、`README.md`、`README.zh-CN.md` 以及 `assets/` 中的新视觉素材是为本 skill 新增的内容。

正如上游所说明的，这些设计 token 取自公开可见的 CSS 值，VoltAgent 不主张对任何站点视觉身份的所有权。品牌名、商标与专有字体归各自所有者。本项目为非官方项目，与 VoltAgent 及所引用的任何品牌均无关联或背书关系。请勿用它把生成结果冒充官方品牌物料，也不要再分发品牌 logo 和字标。

MIT 许可证——见 [LICENSE](./LICENSE)。中文版与英文版同步维护，如有出入以英文版为准。
