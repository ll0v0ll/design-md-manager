[English](README.md) | **中文文档**

---

# Design MD Manager

<p align="center">
  <strong>基于 <a href="https://github.com/VoltAgent/awesome-design-md">awesome-design-md</a> 构建的 Trae IDE 技能，用于 AI Agent 友好的设计系统浏览与管理。</strong>
</p>

<p align="center">

[![设计系统数量](https://img.shields.io/badge/设计系统-58-10b981?style=flat-square)](./awesome-design-md/design-md/)
[![许可证](https://img.shields.io/badge/许可证-MIT-blue?style=flat-square)](./awesome-design-md/LICENSE)
[![来源](https://img.shields.io/badge/来源-awesome--design--md-6366f1?style=flat-square)](https://github.com/VoltAgent/awesome-design-md)

</p>

## 来源 / Source

本项目是一个基于 [**VoltAgent/awesome-design-md**](https://github.com/VoltAgent/awesome-design-md) 构建的 **Trae IDE 技能（Skill）**。

本仓库中的 `awesome-design-md/` 目录克隆自上游项目：

**https://github.com/VoltAgent/awesome-design-md**

所有设计系统文件（`DESIGN.md`、`preview.html` 等）均为 **awesome-design-md 原作者的作品**。本仓库仅添加了：
- `SKILL.md` — Trae IDE 技能定义文件
- `README.md` / `README_CN.md` — 安装与使用文档
- 一个技能封装层，使 Trae 的 AI Agent 能够浏览、搜索和复制这些设计系统

原作者的 README 原文保留在本文档末尾。

---

## 本技能功能

### 核心功能

| 功能 | 说明 |
|------|------|
| 浏览 58 个设计系统 | 探索来自 Vercel、Stripe、Apple、Figma、Tesla 等 58 个世界级品牌的精选 DESIGN.md 文件 |
| 复制到项目 | 一条命令将任意品牌的 DESIGN.md 复制到你的项目根目录 |
| 智能推荐 | 根据产品类型（SaaS、电商、企业级、创意、AI）提供设计建议 |
| 预览支持 | 每个设计系统均包含亮色/暗色模式的 HTML 可视化目录 |

### 工作原理

当你向 Trae AI Agent 询问设计系统相关问题时（例如"展示 Vercel 的设计"或"哪个设计适合我的仪表盘？"），此技能会自动激活。Agent 从集合中读取对应的 `DESIGN.md` 文件，并据此生成符合真实世界设计标准的 UI。

---

## 安装

### 前置要求

- **Trae IDE** — 此技能在 Trae IDE 环境中运行
- **Git** — 用于克隆和更新设计系统集合

### 安装步骤

1. **将仓库克隆**到 Trae 技能目录：

```bash
cd ~/.trae-cn/skills/
git clone <你的仓库地址> design-md-manager
```

2. **初始化 awesome-design-md 子模块**（如果已手动复制过，可跳过）：

```bash
cd design-md-manager
git submodule update --init --recursive
```

3. **验证安装**：

```
design-md-manager/
├── SKILL.md                  # 技能定义文件
├── README.md                 # 英文文档
├── README_CN.md              # 中文文档（本文件）
└── awesome-design-md/        # 克隆自 VoltAgent/awesome-design-md
    ├── design-md/            # 58 个品牌目录
    │   ├── <品牌>/DESIGN.md
    │   ├── <品牌>/preview.html
    │   └── <品牌>/preview-dark.html
    ├── README.md             # 原始上游 README
    ├── CONTRIBUTING.md
    └── LICENSE
```

4. **重启 Trae IDE** 或重新加载技能面板以激活。

---

## 使用示例

当询问设计系统相关问题时，此技能会自动调用。常见用法：

### 浏览与探索
> "显示所有可用的设计系统"
> "你有哪些暗色主题的设计方案？"
> "我需要一个极简风格的设计系统"

### 查看特定品牌详情
> "介绍一下 Vercel 的设计系统"
> "展示一下 Apple 的 DESIGN.md"
> "Stripe 用了哪些颜色？"

### 复制到你的项目
> "把 Vercel 的设计复制到我的项目中"
> "用 Apple 的设计来做这个页面"

→ Agent 会将 `DESIGN.md` 复制到你的项目根目录。

### 获取设计推荐
> "哪个设计适合我的 SaaS 仪表盘？"
> "为我的电商网站推荐一个设计方案"
> "我想要类似 Linear 的风格"

→ Agent 会分析你的需求并推荐匹配的设计方案。

---

## 设计选择速查表

| 项目类型 | 推荐设计 | 特征 |
|----------|----------|------|
| SaaS / 仪表盘 | Vercel、Linear、PostHog、Supabase、Cursor、Sentry | 暗色主题、数据密集、开发者友好 |
| 电商 / 消费应用 | Airbnb、Spotify、Notion、Intercom、Coinbase | 友好、可信、温暖色调 |
| 企业级 / B2B | IBM、HashiCorp、MongoDB、Stripe、ClickHouse | 专业、整洁、结构化 |
| 创意 / 作品集 | Figma、Framer、Clay、Ferrari、Lamborghini | 大胆、艺术感、动效优先 |
| AI / 科技创业 | Claude、Cohere、ElevenLabs、Together.ai、xAI | 未来感、暗色界面、霓虹/渐变 |

---

## 更新

设计集合由上游维护。获取最新更新：

```bash
cd ./awesome-design-md && git pull
```

拉取后新的设计系统立即可用。

---

## 项目结构

```
design-md-manager/
├── SKILL.md                   # Trae 技能定义（前置元数据 + 使用指令）
├── README.md                  # 英文文档
├── README_CN.md               # 中文文档（本文件）
└── awesome-design-md/         # 克隆自 https://github.com/VoltAgent/awesome-design-md
    ├── design-md/             # 58 个品牌设计系统目录
    ├── README.md              # 原始上游 README
    ├── CONTRIBUTING.md
    └── LICENSE                # MIT 许可证
```

## 许可证

- **本技能封装层**: MIT 许可证
- **设计系统集合** ([awesome-design-md](https://github.com/VoltAgent/awesome-design-md)): MIT 许可证
- 所有 DESIGN.md 文件均为 awesome-design-md 原作者的作品。不对任何网站的视觉形象主张所有权。

---

# 原始上游 README

*以下为 [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md) 的原始 README，原封不动保留。*

---

<a href="https://github.com/VoltAgent/voltagent">
     <img width="1500" height="801" alt="claude-skills" src="https://github.com/user-attachments/assets/d012a0d2-cec3-4630-ba5e-acc339dbe6cf" />
</a>


<br/>
<br/>

<div align="center">
    <strong>Curated collection of DESIGN.md files inspired by developer focused websites.</strong>
    <br />
    <br />

</div>

<div align="center">

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
![DESIGN.md Count](https://img.shields.io/badge/DESIGN.md%20count-58-10b981?style=classic)
[![Last Update](https://img.shields.io/github/last-commit/VoltAgent/awesome-design-md?label=Last%20update&style=classic)](https://github.com/VoltAgent/awesome-design-md)
[![Discord](https://img.shields.io/discord/1361559153780195478.svg?label=&logo=discord&logoColor=ffffff&color=7389D8&labelColor=6A7EC2)](https://s.voltagent.dev/discord)

</div>
</div>

# Awesome DESIGN.md

Copy a DESIGN.md into your project, tell your AI agent "build me a page that looks like this" and get pixel-perfect UI that actually matches.


## What is DESIGN.md?

[DESIGN.md](https://stitch.withgoogle.com/docs/design-md/overview/) is a new concept introduced by Google Stitch. A plain-text design system document that AI agents read to generate consistent UI.

It's just a markdown file. No Figma exports, no JSON schemas, no special tooling. Drop it into your project root and any AI coding agent or Google Stitch instantly understands how your UI should look. Markdown is the format LLMs read best, so there's nothing to parse or configure.

| File | Who reads it | What it defines |
|------|-------------|-----------------|
| `AGENTS.md` | Coding agents | How to build the project |
| `DESIGN.md` | Design agents | How the project should look and feel |

**This repo provides ready-to-use DESIGN.md files** extracted from real websites. 



## What's Inside Each DESIGN.md

Every file follows the [Stitch DESIGN.md format](https://stitch.withgoogle.com/docs/design-md/format/) with extended sections:

| # | Section | What it captures |
|---|---------|-----------------|
| 1 | Visual Theme & Atmosphere | Mood, density, design philosophy |
| 2 | Color Palette & Roles | Semantic name + hex + functional role |
| 3 | Typography Rules | Font families, full hierarchy table |
| 4 | Component Stylings | Buttons, cards, inputs, navigation with states |
| 5 | Layout Principles | Spacing scale, grid, whitespace philosophy |
| 6 | Depth & Elevation | Shadow system, surface hierarchy |
| 7 | Do's and Don'ts | Design guardrails and anti-patterns |
| 8 | Responsive Behavior | Breakpoints, touch targets, collapsing strategy |
| 9 | Agent Prompt Guide | Quick color reference, ready-to-use prompts |

Each site includes:

| File | Purpose |
|------|---------|
| `DESIGN.md` | The design system (what agents read) |
| `preview.html` | Visual catalog showing color swatches, type scale, buttons, cards |
| `preview-dark.html` | Same catalog with dark surfaces |

### How to Use


1. Copy a site's `DESIGN.md` into your project root
2. Tell your AI agent to use it.


## Request a DESIGN.md

[Open a GitHub issue with this template](https://github.com/VoltAgent/awesome-design-md/issues/new?template=design-md-request.yml) to request a DESIGN.md generation for a website.


## Collection

### AI & Machine Learning

- [**Claude**](https://github.com/VoltAgent/awesome-design-md/tree/main/design-md/claude/) - Anthropic's AI assistant. Warm terracotta accent, clean editorial layout
- [**Cohere**](https://github.com/VoltAgent/awesome-design-md/tree/main/design-md/cohere/) - Enterprise AI platform. Vibrant gradients, data-rich dashboard aesthetic
- [**ElevenLabs**](https://github.com/VoltAgent/awesome-design-md/tree/main/design-md/elevenlabs/) - AI voice platform. Dark cinematic UI, audio-waveform aesthetics
- [**Minimax**](https://github.com/VoltAgent/awesome-design-md/tree/main/design-md/minimax/) - AI model provider. Bold dark interface with neon accents
- [**Mistral AI**](https://github.com/VoltAgent/awesome-design-md/tree/main/design-md/mistral.ai/) - Open-weight LLM provider. French-engineered minimalism, purple-toned
- [**Ollama**](https://github.com/VoltAgent/awesome-design-md/tree/main/design-md/ollama/) - Run LLMs locally. Terminal-first, monochrome simplicity
- [**OpenCode AI**](https://github.com/VoltAgent/awesome-design-md/tree/main/design-md/opencode.ai/) - AI coding platform. Developer-centric dark theme
- [**Replicate**](https://github.com/VoltAgent/awesome-design-md/tree/main/design-md/replicate/) - Run ML models via API. Clean white canvas, code-forward
- [**RunwayML**](https://github.com/VoltAgent/awesome-design-md/tree/main/design-md/runwayml/) - AI video generation. Cinematic dark UI, media-rich layout
- [**Together AI**](https://github.com/VoltAgent/awesome-design-md/tree/main/design-md/together.ai/) - Open-source AI infrastructure. Technical, blueprint-style design
- [**VoltAgent**](https://github.com/VoltAgent/awesome-design-md/tree/main/design-md/voltagent/) - AI agent framework. Void-black canvas, emerald accent, terminal-native
- [**xAI**](https://github.com/VoltAgent/awesome-design-md/tree/main/design-md/x.ai/) - Elon Musk's AI lab. Stark monochrome, futuristic minimalism

### Developer Tools & Platforms

- [**Cursor**](https://github.com/VoltAgent/awesome-design-md/tree/main/design-md/cursor/) - AI-first code editor. Sleek dark interface, gradient accents
- [**Expo**](https://github.com/VoltAgent/awesome-design-md/tree/main/design-md/expo/) - React Native platform. Dark theme, tight letter-spacing, code-centric
- [**Linear**](https://github.com/VoltAgent/awesome-design-md/tree/main/design-md/linear.app/) - Project management for engineers. Ultra-minimal, precise, purple accent
- [**Lovable**](https://github.com/VoltAgent/awesome-design-md/tree/main/design-md/lovable/) - AI full-stack builder. Playful gradients, friendly dev aesthetic
- [**Mintlify**](https://github.com/VoltAgent/awesome-design-md/tree/main/design-md/mintlify/) - Documentation platform. Clean, green-accented, reading-optimized
- [**PostHog**](https://github.com/VoltAgent/awesome-design-md/tree/main/design-md/posthog/) - Product analytics. Playful hedgehog branding, developer-friendly dark UI
- [**Raycast**](https://github.com/VoltAgent/awesome-design-md/tree/main/design-md/raycast/) - Productivity launcher. Sleek dark chrome, vibrant gradient accents
- [**Resend**](https://github.com/VoltAgent/awesome-design-md/tree/main/design-md/resend/) - Email API for developers. Minimal dark theme, monospace accents
- [**Sentry**](https://github.com/VoltAgent/awesome-design-md/tree/main/design-md/sentry/) - Error monitoring. Dark dashboard, data-dense, pink-purple accent
- [**Supabase**](https://github.com/VoltAgent/awesome-design-md/tree/main/design-md/supabase/) - Open-source Firebase alternative. Dark emerald theme, code-first
- [**Superhuman**](https://github.com/VoltAgent/awesome-design-md/tree/main/design-md/superhuman/) - Fast email client. Premium dark UI, keyboard-first, purple glow
- [**Vercel**](https://github.com/VoltAgent/awesome-design-md/tree/main/design-md/vercel/) - Frontend deployment platform. Black and white precision, Geist font
- [**Warp**](https://github.com/VoltAgent/awesome-design-md/tree/main/design-md/warp/) - Modern terminal. Dark IDE-like interface, block-based command UI
- [**Zapier**](https://github.com/VoltAgent/awesome-design-md/tree/main/design-md/zapier/) - Automation platform. Warm orange, friendly illustration-driven

### Infrastructure & Cloud

- [**ClickHouse**](https://github.com/VoltAgent/awesome-design-md/tree/main/design-md/clickhouse/) - Fast analytics database. Yellow-accented, technical documentation style
- [**Composio**](https://github.com/VoltAgent/awesome-design-md/tree/main/design-md/composio/) - Tool integration platform. Modern dark with colorful integration icons
- [**HashiCorp**](https://github.com/VoltAgent/awesome-design-md/tree/main/design-md/hashicorp/) - Infrastructure automation. Enterprise-clean, black and white
- [**MongoDB**](https://github.com/VoltAgent/awesome-design-md/tree/main/design-md/mongodb/) - Document database. Green leaf branding, developer documentation focus
- [**Sanity**](https://github.com/VoltAgent/awesome-design-md/tree/main/design-md/sanity/) - Headless CMS. Red accent, content-first editorial layout
- [**Stripe**](https://github.com/VoltAgent/awesome-design-md/tree/main/design-md/stripe/) - Payment infrastructure. Signature purple gradients, weight-300 elegance

### Design & Productivity

- [**Airtable**](https://github.com/VoltAgent/awesome-design-md/tree/main/design-md/airtable/) - Spreadsheet-database hybrid. Colorful, friendly, structured data aesthetic
- [**Cal.com**](https://github.com/VoltAgent/awesome-design-md/tree/main/design-md/cal/) - Open-source scheduling. Clean neutral UI, developer-oriented simplicity
- [**Clay**](https://github.com/VoltAgent/awesome-design-md/tree/main/design-md/clay/) - Creative agency. Organic shapes, soft gradients, art-directed layout
- [**Figma**](https://github.com/VoltAgent/awesome-design-md/tree/main/design-md/figma/) - Collaborative design tool. Vibrant multi-color, playful yet professional
- [**Framer**](https://github.com/VoltAgent/awesome-design-md/tree/main/design-md/framer/) - Website builder. Bold black and blue, motion-first, design-forward
- [**Intercom**](https://github.com/VoltAgent/awesome-design-md/tree/main/design-md/intercom/) - Customer messaging. Friendly blue palette, conversational UI patterns
- [**Miro**](https://github.com/VoltAgent/awesome-design-md/tree/main/design-md/miro/) - Visual collaboration. Bright yellow accent, infinite canvas aesthetic
- [**Notion**](https://github.com/VoltAgent/awesome-design-md/tree/main/design-md/notion/) - All-in-one workspace. Warm minimalism, serif headings, soft surfaces
- [**Pinterest**](https://github.com/VoltAgent/awesome-design-md/tree/main/design-md/pinterest/) - Visual discovery platform. Red accent, masonry grid, image-first
- [**Webflow**](https://github.com/VoltAgent/awesome-design-md/tree/main/design-md/webflow/) - Visual web builder. Blue-accented, polished marketing site aesthetic

### Fintech & Crypto

- [**Coinbase**](https://github.com/VoltAgent/awesome-design-md/tree/main/design-md/coinbase/) - Crypto exchange. Clean blue identity, trust-focused, institutional feel
- [**Kraken**](https://github.com/VoltAgent/awesome-design-md/tree/main/design-md/kraken/) - Crypto trading platform. Purple-accented dark UI, data-dense dashboards
- [**Revolut**](https://github.com/VoltAgent/awesome-design-md/tree/main/design-md/revolut/) - Digital banking. Sleek dark interface, gradient cards, fintech precision
- [**Wise**](https://github.com/VoltAgent/awesome-design-md/tree/main/design-md/wise/) - International money transfer. Bright green accent, friendly and clear

### Enterprise & Consumer

- [**Airbnb**](https://github.com/VoltAgent/awesome-design-md/tree/main/design-md/airbnb/) - Travel marketplace. Warm coral accent, photography-driven, rounded UI
- [**Apple**](https://github.com/VoltAgent/awesome-design-md/tree/main/design-md/apple/) - Consumer electronics. Premium white space, SF Pro, cinematic imagery
- [**IBM**](https://github.com/VoltAgent/awesome-design-md/tree/main/design-md/ibm/) - Enterprise technology. Carbon design system, structured blue palette
- [**NVIDIA**](https://github.com/VoltAgent/awesome-design-md/tree/main/design-md/nvidia/) - GPU computing. Green-black energy, technical power aesthetic
- [**SpaceX**](https://github.com/VoltAgent/awesome-design-md/tree/main/design-md/spacex/) - Space technology. Stark black and white, full-bleed imagery, futuristic
- [**Spotify**](https://github.com/VoltAgent/awesome-design-md/tree/main/design-md/spotify/) - Music streaming. Vibrant green on dark, bold type, album-art-driven
- [**Uber**](https://github.com/VoltAgent/awesome-design-md/tree/main/design-md/uber/) - Mobility platform. Bold black and white, tight type, urban energy

### Car Brands

- [**BMW**](https://github.com/VoltAgent/awesome-design-md/tree/main/design-md/bmw/) - Luxury automotive. Dark premium surfaces, precise German engineering aesthetic
- [**Ferrari**](https://github.com/VoltAgent/awesome-design-md/tree/main/design-md/ferrari/) - Luxury automotive. Chiaroscuro black-white editorial, Ferrari Red with extreme sparseness
- [**Lamborghini**](https://github.com/VoltAgent/awesome-design-md/tree/main/design-md/lamborghini/) - Luxury automotive. True black cathedral, gold accent, LamboType custom Neo-Grotesk
- [**Renault**](https://github.com/VoltAgent/awesome-design-md/tree/main/design-md/renault/) - French automotive. Vivid aurora gradients, NouvelR proprietary typeface, zero-radius buttons
- [**Tesla**](https://github.com/VoltAgent/awesome-design-md/tree/main/design-md/tesla/) - Electric vehicles. Radical subtraction, cinematic full-viewport photography, Universal Sans



## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

- **Improve existing files**: Fix wrong colors, missing tokens, weak descriptions
- **Report issues**: Let us know if something looks off

Before opening a PR, please [open an issue](https://github.com/VoltAgent/awesome-design-md/issues) first to discuss your idea and get feedback from maintainers.


## License

MIT License - see [LICENSE](LICENSE)

This repository is a curated collection of design system documents extracted from public websites. All DESIGN.md files are provided "as is" without warranty. The extracted design tokens represent publicly visible CSS values. We do not claim ownership of any site's visual identity. These documents exist to help AI agents generate consistent UI.
