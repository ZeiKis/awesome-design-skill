<p align="center">
  <img src="./assets/banner.svg" alt="awesome-design-skill — 134 design languages, one skill" width="1440">
</p>

<h1 align="center">Awesome-Design-Skill</h1>

<p align="center"><strong>134 real design systems. One agent skill. No more purple-gradient slop.</strong></p>

<p align="center">
  <strong>English</strong> | <a href="./README.zh-CN.md">简体中文</a>
</p>

<p align="center">
  <a href="https://github.com/ZeiKis/awesome-design-skill"><img alt="stars" src="https://img.shields.io/github/stars/ZeiKis/awesome-design-skill?style=flat-square&color=3F46FF"></a>
  <a href="./LICENSE"><img alt="license MIT" src="https://img.shields.io/badge/license-MIT-101310?style=flat-square"></a>
  <img alt="134 design languages" src="https://img.shields.io/badge/design%20languages-134-3F46FF?style=flat-square">
  <img alt="works with Cursor, Claude Code, Codex, WorkBuddy" src="https://img.shields.io/badge/works%20with-Cursor%20%C2%B7%20Claude%20Code%20%C2%B7%20Codex%20%C2%B7%20WorkBuddy-101310?style=flat-square">
</p>

<p align="center"><sub>Built on <a href="https://github.com/VoltAgent/awesome-design-md">VoltAgent/awesome-design-md</a> · MIT License, Copyright (c) 2026 VoltAgent · unofficial, not endorsed by VoltAgent or any brand</sub></p>

Your coding agent can already build any page. It just doesn't know what the page should *look* like — so it reaches for the same rounded cards, the same soft shadow, the same safe gradient. This skill hands it a taste library: **134 design-system specs reverse-engineered from sites people actually admire** — Stripe, Linear, Vercel, Anthropic, Apple, Figma, Raycast, Supabase — written in the one format agents follow best: plain markdown called `DESIGN.md`.

Say *"build a pricing page in the style of Stripe"* and your agent opens `design-md/stripe/DESIGN.md`, then builds from that brand's real palette, type scale, spacing rhythm, component rules, and do's-and-don'ts. No Figma plugin, no JSON schema, no API key.

## Showcase

<p align="center">
  <img src="./assets/showcase.svg" alt="24 brand specimen cards built from real DESIGN.md tokens" width="1440">
</p>

<p align="center"><sub>24 of 134. Every card's background, ink, accent and swatches are pulled straight from that brand's <code>DESIGN.md</code> — nothing here is hand-tuned for the screenshot.</sub></p>

## How it works

1. **You name a vibe** — a brand, a site, or "something like X but warmer".
2. **The agent resolves the brand and reads one file** — `design-md/<brand>/DESIGN.md`, roughly 30 KB of tokens and rules. Nothing else is loaded up front.
3. **It builds against the spec** — colors, typography hierarchy, component states, spacing grid, elevation, responsive breakpoints. If the spec says *don't*, it doesn't.

The skill is deliberately lazy: only the short description sits in context until a task needs a specific design language, and only one brand is read at a time. Your context window stays yours.

## Install

The directory name (`awesome-design-skill`) must contain `SKILL.md` at its root. Pick whichever of these four fits you.

### Option 1 — one prompt: clone it

Send this to Cursor, Claude Code, Codex, WorkBuddy, or any agent that can run shell commands and has git:

```text
Install the Agent Skill at https://github.com/ZeiKis/awesome-design-skill into the skills directory of the agent you are running as. Clone the repository with git into that directory (if the folder already exists, pull the latest main instead), so that SKILL.md and design-md/ sit at the root of the installed awesome-design-skill folder. Then tell me how to invoke awesome-design-skill and whether I need to restart this session.
```

### Option 2 — one prompt: download it (no git needed)

If the agent can fetch URLs but git isn't available:

```text
Install the Agent Skill at https://github.com/ZeiKis/awesome-design-skill into the skills directory of the agent you are running as. Download the repository as a zip from https://github.com/ZeiKis/awesome-design-skill/archive/refs/heads/main.zip, extract it, and place the files so that SKILL.md and design-md/ sit at the root of the installed awesome-design-skill folder. Then tell me how to invoke awesome-design-skill and whether I need to restart this session.
```

### Option 3 — one command

Uses the open [skills CLI](https://github.com/vercel-labs/skills), which detects your agents and links the skill into the right directories. Requires Node.js 22.20+. Verified: it resolves this repo, finds the single skill at the root, installs it to `.agents/skills/awesome-design-skill`, and symlinks it for agents like Claude Code, Cursor, and Codex.

```bash
# user-level (available in every project)
npx skills add ZeiKis/awesome-design-skill -g -y

# current project only
npx skills add ZeiKis/awesome-design-skill -y
```

### Option 4 — git clone by hand

Clone the folder into a skills directory your agent scans.

```bash
# Cursor (user-level)
git clone https://github.com/ZeiKis/awesome-design-skill.git ~/.cursor/skills/awesome-design-skill

# Claude Code (user-level)
git clone https://github.com/ZeiKis/awesome-design-skill.git ~/.claude/skills/awesome-design-skill

# Codex (user-level)
git clone https://github.com/ZeiKis/awesome-design-skill.git ~/.codex/skills/awesome-design-skill

# WorkBuddy (user-level)
git clone https://github.com/ZeiKis/awesome-design-skill.git ~/.workbuddy/skills/awesome-design-skill
```

Prefer project-level? Drop the same folder under `.cursor/skills/`, `.claude/skills/`, `.codex/skills/`, `.workbuddy/skills/`, or the vendor-neutral `.agents/skills/` inside your repo.

| Agent | Project-level | User-level |
|---|---|---|
| Cursor | `.cursor/skills/awesome-design-skill/` or `.agents/skills/awesome-design-skill/` | `~/.cursor/skills/awesome-design-skill/` or `~/.agents/skills/awesome-design-skill/` |
| Claude Code | `.claude/skills/awesome-design-skill/` | `~/.claude/skills/awesome-design-skill/` |
| Codex | `.codex/skills/awesome-design-skill/` | `~/.codex/skills/awesome-design-skill/` |
| WorkBuddy | `.workbuddy/skills/awesome-design-skill/` | `~/.workbuddy/skills/awesome-design-skill/` |

> Windows PowerShell: replace `~` with `$HOME`. Start a new agent session after installing so the skill gets discovered.

Not using a skill-aware agent? No problem — point the agent at the file: *"Read `design-md/stripe/DESIGN.md` and follow it as the visual contract."*

## Use it

Invoke the skill by name, or just describe the style — most agents auto-trigger it from the description:

```text
/awesome-design-skill build a pricing page in the style of Stripe
```

```text
Redesign our dashboard. Make it feel like Linear — dark, dense, quietly luxurious.
```

```text
Landing page for a developer tool. Use Vercel's design language.
```

```text
Make this docs site read like Anthropic's: warm ivory paper, serif + sans mix.
```

```text
A mobile music app UI in Spotify's dark theme, but keep the brand color for play buttons only.
```

You can also blend two specs explicitly — *"Stripe's layout and type scale, Linear's dark surfaces"* — and the agent will read both files.

**As a human reference it's just as useful.** Browse `design-md/` like a swipe file: every file opens with YAML color and typography tokens, then explains *why* the system works.

## Inside a DESIGN.md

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

<p align="center"><sub>The first lines of <code>design-md/stripe/DESIGN.md</code>. Every spec follows the same nine-part structure.</sub></p>

| # | Section | What the agent learns |
|---|---|---|
| 1 | Visual Theme & Atmosphere | The mood, density, and what carries the personality |
| 2 | Color Palette & Roles | Named tokens — which color is for canvas, ink, accent, hairline — not just hex soup |
| 3 | Typography Rules | Families, weights, sizes, tracking, line-height, fallback stacks |
| 4 | Component Stylings | Buttons, inputs, cards, nav, tables — including states |
| 5 | Layout Principles | Grid, max-width, whitespace rhythm, alignment |
| 6 | Depth & Elevation | The shadow / border system and when to use each level |
| 7 | Do's and Don'ts | The taste guardrails — the most valuable part |
| 8 | Responsive Behavior | Breakpoints and how the layout collapses |
| 9 | Agent Prompt Guide | Ready-to-paste prompts and a quick token reference |

## All 134 brands

<details>
<summary><strong>Open the full index</strong> — grouped by industry, each linked to its <code>DESIGN.md</code></summary>

**AI & LLM Platforms**

| Brand | What it feels like |
|---|---|
| [**Anthropic**](./design-md/anthropic/DESIGN.md) | AI safety lab. Warm ivory paper, sans lead-ins running into serif sentences, oat-toned pills |
| [**Character.AI**](./design-md/character/DESIGN.md) | AI companion chat. Quiet zinc-grey shell, single near-black pill CTA, floating sign-up card |
| [**Claude**](./design-md/claude/DESIGN.md) | Anthropic's AI assistant. Warm terracotta accent, clean editorial layout |
| [**Cohere**](./design-md/cohere/DESIGN.md) | Enterprise AI platform. Vibrant gradients, data-rich dashboard aesthetic |
| [**DeepSeek**](./design-md/deepseek/DESIGN.md) | Open-weight LLM lab. Glass prompt box in a pale blue sky, thin Montserrat headlines |
| [**ElevenLabs**](./design-md/elevenlabs/DESIGN.md) | AI voice platform. Dark cinematic UI, audio-waveform aesthetics |
| [**Gemini**](./design-md/gemini/DESIGN.md) | Google's AI assistant. Warm off-white chat shell, floating prompt pill, soft sky-blue glow |
| [**Hugging Face**](./design-md/huggingface/DESIGN.md) | AI model hub. Developer-dense white hub, black pill buttons, IBM Plex Mono repo names |
| [**Jobright**](./design-md/jobright/DESIGN.md) | AI job-hunting platform. Spring-mint green, black pill buttons, condensed Titillium headlines |
| [**LangChain**](./design-md/langchain/DESIGN.md) | Agent engineering platform. Near-black canvas lit in ice blue, ultra-light headlines, monospaced UI voice |
| [**Midjourney**](./design-md/midjourney/DESIGN.md) | AI image generation. Midnight-indigo landing in JetBrains Mono, glass pill buttons, near-white app shell |
| [**Minimax**](./design-md/minimax/DESIGN.md) | AI model provider. Bold dark interface with neon accents |
| [**Mistral AI**](./design-md/mistral.ai/DESIGN.md) | Open-weight LLM provider. French-engineered minimalism, purple-toned |
| [**Ollama**](./design-md/ollama/DESIGN.md) | Run LLMs locally. Terminal-first, monochrome simplicity |
| [**OpenAI**](./design-md/openai/DESIGN.md) | AI research and products. Editorial near-monochrome stage, black ink on paper white, full-bleed imagery |
| [**OpenCode AI**](./design-md/opencode.ai/DESIGN.md) | AI coding platform. Developer-centric dark theme |
| [**Perplexity**](./design-md/perplexity/DESIGN.md) | AI answer engine. Near-white app shell, teal-navy ink instead of black, translucent tonal fills |
| [**Replicate**](./design-md/replicate/DESIGN.md) | Run ML models via API. Clean white canvas, code-forward |
| [**Runway**](./design-md/runwayml/DESIGN.md) | AI creative-tools platform with an editorial film-festival aesthetic — cinematic dark heroes, paper-white reading bands, single proprietary sans, and pure black pill CTAs. |
| [**Together AI**](./design-md/together.ai/DESIGN.md) | Open-source AI infrastructure. Technical, blueprint-style design |
| [**v0**](./design-md/v0/DESIGN.md) | AI app builder. Near-monochrome off-white canvas, single prompt box, tightly tracked Geist headlines |
| [**VoltAgent**](./design-md/voltagent/DESIGN.md) | AI agent framework. Void-black canvas, emerald accent, terminal-native |
| [**xAI**](./design-md/x.ai/DESIGN.md) | Elon Musk's AI lab. Stark monochrome, futuristic minimalism |

**Developer Tools & IDEs**

| Brand | What it feels like |
|---|---|
| [**Bitbucket**](./design-md/bitbucket/DESIGN.md) | Git code hosting. One saturated Atlassian blue, Charlie Display headlines, pill CTAs, angled color bands |
| [**Cursor**](./design-md/cursor/DESIGN.md) | AI-first code editor. Sleek dark interface, gradient accents |
| [**Expo**](./design-md/expo/DESIGN.md) | React Native platform. Dark theme, tight letter-spacing, code-centric |
| [**GitHub**](./design-md/github/DESIGN.md) | Code hosting platform. Graph-paper grid framing, light and pure-black themes, Mona Sans headlines |
| [**GitLab**](./design-md/gitlab/DESIGN.md) | DevSecOps platform. Square-cornered graphite and paper-white bands, GitLab Sans, gradient accents |
| [**Jenkins**](./design-md/jenkins/DESIGN.md) | Open-source automation server. Document-first white pages, charcoal top bar, cerulean footer |
| [**Lovable**](./design-md/lovable/DESIGN.md) | AI full-stack builder. Playful gradients, friendly dev aesthetic |
| [**Nuxt**](./design-md/nuxt/DESIGN.md) | Vue framework. Dark-native neutrals, Outfit display type, single mint-green accent |
| [**Raycast**](./design-md/raycast/DESIGN.md) | Productivity launcher. Sleek dark chrome, vibrant gradient accents |
| [**Replit**](./design-md/replit/DESIGN.md) | AI app builder and IDE. Warm cream canvas, glowing prompt box, orange actions, peach bento tiles |
| [**Retool**](./design-md/retool/DESIGN.md) | Internal-tools builder. Warm charcoal and bone, light Saans headlines, bone pill buttons, hairline grids |
| [**Storybook**](./design-md/storybook/DESIGN.md) | UI component workshop. Midnight-navy home with pink and blue glows, bright white catalog pages |
| [**Superhuman**](./design-md/superhuman/DESIGN.md) | Fast email client. Premium dark UI, keyboard-first, purple glow |
| [**Svelte**](./design-md/svelte/DESIGN.md) | Web framework. Editorial near-white paper, DM Serif Display headlines, manual-like reading pages |
| [**Tailwind CSS**](./design-md/tailwindcss/DESIGN.md) | Utility-first CSS framework. White drafting sheet with faint rules, huge tight Inter headlines |
| [**Vercel**](./design-md/vercel/DESIGN.md) | Frontend deployment platform. Black and white precision, Geist font |
| [**Vite**](./design-md/vite/DESIGN.md) | Frontend build tool. Dark hairline-ruled cells, grainy electric-violet texture |
| [**Warp**](./design-md/warp/DESIGN.md) | Modern terminal. Dark IDE-like interface, block-based command UI |

**Backend, Database & DevOps**

| Brand | What it feels like |
|---|---|
| [**Algolia**](./design-md/algolia/DESIGN.md) | Search and discovery API. Midnight-navy bands, tightly tracked Sora headlines, electric-blue gradient CTAs |
| [**CircleCI**](./design-md/circleci/DESIGN.md) | CI/CD platform. Cool-grey bands with deep navy panels, light Inter headlines |
| [**ClickHouse**](./design-md/clickhouse/DESIGN.md) | Fast analytics database. Yellow-accented, technical documentation style |
| [**Composio**](./design-md/composio/DESIGN.md) | Tool integration platform. Modern dark with colorful integration icons |
| [**Databricks**](./design-md/databricks/DESIGN.md) | Data and AI platform. White and warm-stone bands, deep navy-teal sections, DM Sans and DM Mono |
| [**Docker**](./design-md/docker/DESIGN.md) | Container platform. Warm off-white with near-black and electric-blue bands, GT Planar type |
| [**HashiCorp**](./design-md/hashicorp/DESIGN.md) | Infrastructure automation. Enterprise-clean, black and white |
| [**Mixpanel**](./design-md/mixpanel/DESIGN.md) | Product analytics. Pale hairline-ruled pages, Garnett type, prismatic violet-to-coral glow |
| [**MongoDB**](./design-md/mongodb/DESIGN.md) | Document database. Green leaf branding, developer documentation focus |
| [**Netlify**](./design-md/netlify/DESIGN.md) | Web deployment platform. Large rounded white stages, tight Systemia headlines, electric-cyan pill |
| [**Oracle**](./design-md/oracle/DESIGN.md) | Enterprise cloud and database software. Warm neutral ladder, charcoal-only actions, red saved for the wordmark |
| [**PlanetScale**](./design-md/planetscale/DESIGN.md) | Serverless database. Plain-text manual look, single 16px monospace size, ASCII diagrams |
| [**PostHog**](./design-md/posthog/DESIGN.md) | Product analytics. Playful hedgehog branding, developer-friendly dark UI |
| [**Prisma**](./design-md/prisma/DESIGN.md) | TypeScript ORM and database. Soft white cards on paper grain, near-black pills, Sora display |
| [**Sanity**](./design-md/sanity/DESIGN.md) | Headless content platform with a dark-first editorial marketing surface — 112px display type, IBM Plex Mono technical eyebrows, and a single coral-red accent reserved for the highest-priority CTA. |
| [**Sentry**](./design-md/sentry/DESIGN.md) | Error monitoring. Dark dashboard, data-dense, pink-purple accent |
| [**Snowflake**](./design-md/snowflake/DESIGN.md) | Data cloud. White and cool-grey bands, one sky-blue action color, heavy Texta display type |
| [**Supabase**](./design-md/supabase/DESIGN.md) | Open-source Firebase alternative. Dark emerald theme, code-first |

**Productivity & SaaS**

| Brand | What it feels like |
|---|---|
| [**Arc**](./design-md/arc/DESIGN.md) | Web browser. Single-page farewell letter, handwritten signature band, soft Exposure serif |
| [**Basecamp**](./design-md/basecamp/DESIGN.md) | Project management. Document-like pages on rotating pastel canvases, yellow marker highlights |
| [**Cal.com**](./design-md/cal/DESIGN.md) | Open-source scheduling. Clean neutral UI, developer-oriented simplicity |
| [**Gamma**](./design-md/gamma/DESIGN.md) | AI presentations. Starry navy night to bright sky gradients, rounded ES Build display type |
| [**GitBook**](./design-md/gitbook/DESIGN.md) | Documentation platform. Paper-white pages, warm near-black pills, hot-orange headline highlight |
| [**Intercom**](./design-md/intercom/DESIGN.md) | Customer messaging. Friendly blue palette, conversational UI patterns |
| [**Linear**](./design-md/linear.app/DESIGN.md) | Project management for engineers. Ultra-minimal, precise, purple accent |
| [**Loom**](./design-md/loom/DESIGN.md) | Async video messaging. Crisp white paper, confident cobalt blue, pillowy rounded surfaces |
| [**Mintlify**](./design-md/mintlify/DESIGN.md) | Documentation platform. Clean, green-accented, reading-optimized |
| [**monday.com**](./design-md/monday/DESIGN.md) | Work OS. Heavy Poppins display, electric-indigo CTA, multi-status accent palette |
| [**Notion**](./design-md/notion/DESIGN.md) | All-in-one workspace. Warm minimalism, serif headings, soft surfaces |
| [**Resend**](./design-md/resend/DESIGN.md) | Email API for developers. Minimal dark theme, monospace accents |
| [**SAP**](./design-md/sap/DESIGN.md) | Enterprise business software. White canvas, flat blue bands, application-frame chrome |
| [**Todoist**](./design-md/todoist/DESIGN.md) | Task manager. Warm off-white page, Graphik headlines, single tactile red action |
| [**Zapier**](./design-md/zapier/DESIGN.md) | Automation platform. Warm orange, friendly illustration-driven |
| [**Slack**](./design-md/slack/DESIGN.md) | Team messaging. Aubergine purple, playful multi-color accents, dense workspace UI |

**Design & Creative Tools**

| Brand | What it feels like |
|---|---|
| [**Airtable**](./design-md/airtable/DESIGN.md) | Spreadsheet-database hybrid. Colorful, friendly, structured data aesthetic |
| [**Clay**](./design-md/clay/DESIGN.md) | Creative agency. Organic shapes, soft gradients, art-directed layout |
| [**Dribbble**](./design-md/dribbble/DESIGN.md) | Designer showcase and hiring. Gallery-first white pages, Mona Sans, near-black pills, pink accents |
| [**Figma**](./design-md/figma/DESIGN.md) | Collaborative design tool. Vibrant multi-color, playful yet professional |
| [**Framer**](./design-md/framer/DESIGN.md) | Website builder. Bold black and blue, motion-first, design-forward |
| [**Miro**](./design-md/miro/DESIGN.md) | Visual collaboration. Bright yellow accent, infinite canvas aesthetic |
| [**Sketch**](./design-md/sketch/DESIGN.md) | Mac design tool. Reckless serif over Inter, soft grey canvases, glossy black pills with pastel halos |
| [**Webflow**](./design-md/webflow/DESIGN.md) | Visual web builder. Blue-accented, polished marketing site aesthetic |

**Fintech & Crypto**

| Brand | What it feels like |
|---|---|
| [**Binance**](./design-md/binance/DESIGN.md) | Crypto exchange. Bold Binance Yellow on monochrome, trading-floor urgency |
| [**Chase**](./design-md/chase/DESIGN.md) | Consumer banking. Saturated Chase Blue, separate account-opening green, Open Sans throughout |
| [**Coinbase**](./design-md/coinbase/DESIGN.md) | Crypto exchange. Clean blue identity, trust-focused, institutional feel |
| [**Kraken**](./design-md/kraken/DESIGN.md) | Crypto trading platform. Purple-accented dark UI, data-dense dashboards |
| [**Mastercard**](./design-md/mastercard/DESIGN.md) | Global payments network. Warm cream canvas, orbital pill shapes, editorial warmth |
| [**Mercury**](./design-md/mercury/DESIGN.md) | Startup banking platform. Ink-violet night world, indigo action pill, light custom sans |
| [**NerdWallet**](./design-md/nerdwallet/DESIGN.md) | Personal finance comparison platform. Deep spruce green, mint washes, near-square corners |
| [**PayPal**](./design-md/paypal/DESIGN.md) | Digital payments. Monochrome-first, colossal weight-900 headlines, full-bleed color moments |
| [**Ramp**](./design-md/ramp/DESIGN.md) | Spend management. Near-monochrome white and stone, one grotesque face, acid-lime primary |
| [**Revolut**](./design-md/revolut/DESIGN.md) | Digital banking. Sleek dark interface, gradient cards, fintech precision |
| [**Square**](./design-md/squareup/DESIGN.md) | Commerce platform. High-contrast display serif, geometric sans, Square Blue pill CTAs |
| [**Stripe**](./design-md/stripe/DESIGN.md) | Payment infrastructure. Signature purple gradients, weight-300 elegance |
| [**Wise**](./design-md/wise/DESIGN.md) | International money transfer. Bright green accent, friendly and clear |

**E-commerce & Retail**

| Brand | What it feels like |
|---|---|
| [**Airbnb**](./design-md/airbnb/DESIGN.md) | Travel marketplace. Warm coral accent, photography-driven, rounded UI |
| [**Meta**](./design-md/meta/DESIGN.md) | Tech retail store. Photography-first, binary light/dark surfaces, Meta Blue CTAs |
| [**mydealz**](./design-md/mydealz/DESIGN.md) | German deals community. Dense white-card feed, hot and cold voting pill, brand green |
| [**Nike**](./design-md/nike/DESIGN.md) | Athletic retail. Monochrome UI, massive uppercase Futura, full-bleed photography |
| [**Saint Laurent**](./design-md/ysl/DESIGN.md) | Luxury fashion house. Severe black-on-white storefront, small uppercase Helvetica, square corners |
| [**Shopify**](./design-md/shopify/DESIGN.md) | E-commerce platform. Dark-first cinematic, neon green accent, ultra-light display type |
| [**Starbucks**](./design-md/starbucks/DESIGN.md) | Coffee retail flagship. Four-tier earth-green system, warm cream canvas, proprietary SoDoSans typography |

**Media & Consumer Tech**

| Brand | What it feels like |
|---|---|
| [**1win**](./design-md/1win/DESIGN.md) | Crypto casino and sportsbook. Near-black canvas, vivid green action color, dense game-tile rails |
| [**Al Jazeera**](./design-md/aljazeera/DESIGN.md) | Global news network. Flat white paper, dense Roboto headlines, orange signature and live red |
| [**Apple**](./design-md/apple/DESIGN.md) | Consumer electronics. Premium white space, SF Pro, cinematic imagery |
| [**DJI**](./design-md/dji/DESIGN.md) | Drone and camera maker. Studio product tiles, engineering-blue pills, tight Open Sans |
| [**Ghost**](./design-md/ghost/DESIGN.md) | Open-source publishing. Bold Inter, white, slate and navy bands, small black 6px buttons |
| [**HP**](./design-md/hp/DESIGN.md) | PC and printer maker. Pure white canvas, HP Electric Blue signal CTA, geometric Forma DJR Micro, blue chevron decorations |
| [**IBM**](./design-md/ibm/DESIGN.md) | Enterprise technology. Carbon design system, structured blue palette |
| [**NVIDIA**](./design-md/nvidia/DESIGN.md) | GPU computing. Green-black energy, technical power aesthetic |
| [**Oura**](./design-md/oura/DESIGN.md) | Smart ring wellness brand. Warm paper cream, editorial serif, earth-tone accents |
| [**Pinterest**](./design-md/pinterest/DESIGN.md) | Visual discovery platform. Red accent, masonry grid, image-first |
| [**PlayStation**](./design-md/playstation/DESIGN.md) | Gaming console retail. Three-surface channel layout, cyan hover-scale interaction |
| [**SpaceX**](./design-md/spacex/DESIGN.md) | Space technology. Stark black and white, full-bleed imagery, futuristic |
| [**Spotify**](./design-md/spotify/DESIGN.md) | Music streaming. Vibrant green on dark, bold type, album-art-driven |
| [**Suno**](./design-md/suno/DESIGN.md) | AI music creation. Near-black listening room, ivory pill buttons, Editorial New serif |
| [**The Verge**](./design-md/theverge/DESIGN.md) | Tech editorial media. Acid-mint and ultraviolet accents, Manuka display type |
| [**Threads**](./design-md/threads/DESIGN.md) | Social app by Meta. Monochrome content-first shell, black pill buttons, hairline post rows |
| [**Uber**](./design-md/uber/DESIGN.md) | Mobility platform. Bold black and white, tight type, urban energy |
| [**Vodafone**](./design-md/vodafone/DESIGN.md) | Global telecom brand. Monumental uppercase display, Vodafone Red chapter bands |
| [**WIRED**](./design-md/wired/DESIGN.md) | Tech magazine. Paper-white broadsheet density, custom serif, ink-blue links |

**Enterprise & Consulting**

| Brand | What it feels like |
|---|---|
| [**Deloitte**](./design-md/deloitte/DESIGN.md) | Global consultancy. Charcoal navigation, photographic hero scrims, decisive teal accent |
| [**McKinsey**](./design-md/mckinsey/DESIGN.md) | Management consulting. Light oversized headlines, full-bleed photography, zero-radius corners |
| [**Palantir**](./design-md/palantir/DESIGN.md) | Data and defense software. Stark dark industrial system, technical monospace details |

**Automotive**

| Brand | What it feels like |
|---|---|
| [**BMW**](./design-md/bmw/DESIGN.md) | Luxury automotive. Dark premium surfaces, precise German engineering aesthetic |
| [**BMW M**](./design-md/bmw-m/DESIGN.md) | Performance automotive. Motorsport-inspired contrast, M color accents, precision-driven layout |
| [**Bugatti**](./design-md/bugatti/DESIGN.md) | Luxury hypercar. Cinema-black canvas, monochrome austerity, monumental display type |
| [**Ferrari**](./design-md/ferrari/DESIGN.md) | Luxury automotive. Chiaroscuro black-white editorial, Ferrari Red with extreme sparseness |
| [**Lamborghini**](./design-md/lamborghini/DESIGN.md) | Luxury automotive. True black cathedral, gold accent, LamboType custom Neo-Grotesk |
| [**Renault**](./design-md/renault/DESIGN.md) | French automotive. Vivid aurora gradients, NouvelR proprietary typeface, zero-radius buttons |
| [**Tesla**](./design-md/tesla/DESIGN.md) | Electric vehicles. Radical subtraction, cinematic full-viewport photography, Universal Sans |

**Retro Web · DESIGN.md Nostalgia**

| Brand | What it feels like |
|---|---|
| [**Dell (1996)**](./design-md/dell-1996/DESIGN.md) | Catalog-era enterprise web. Literal black page frame, flat color-block "ribbon cards", chunky Helvetica-Black titles over Times Roman body, and hand-cut GIF stickers (NEW! bursts, award seals, beveled product photos). |
| [**Nintendo.com (2001)**](./design-md/nintendo-2001/DESIGN.md) | Y2K "console chrome" web. Brushed-periwinkle beveled metal panels, a halftone-dotted carbon nav glowing amber, outlined Arial-Black box-art wordmarks over circuit-board hero fields, and a pixel Mario welcome bubble. |

</details>

## FAQ

**Do I need Cursor / Claude Code / WorkBuddy specifically?**
No. Any agent that can read files works. Skill-aware tools pick it up automatically; otherwise tell the agent which `DESIGN.md` to follow.

**Why not just paste a whole design system into the chat?**
You can, but 134 specs add up to ~4 MB. The skill keeps only a short description in context and loads a single ~30 KB spec on demand — so you spend tokens on the brand you're actually using.

**Are the fonts included?**
No. Proprietary families (Söhne, Geist, Universal Sans…) are only *named* in the specs. When one isn't available, the agent uses the spec's fallback stack and tells you — it won't download or pirate fonts.

**Can I use the output commercially?**
The specs describe publicly visible CSS values and are meant as a design reference. Build your own product with them, but don't pass output off as official brand material, and don't redistribute brand logos or wordmarks. See [Attribution & license](#attribution--license).

**Can I add my own brand?**
Yes — add `design-md/<slug>/DESIGN.md` following the nine-section format and append the slug to the index in `SKILL.md`. Keep the same structure so the skill can read it blindly.

**Something looks off in a spec?**
The documents come from upstream and are kept verbatim. Packaging issues (skill loading, index, this README) belong here; a brand's analysis is best raised at [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md).

## Repository layout

```
awesome-design-skill/
├── SKILL.md             # skill entry — when to trigger, how to use, index of all 134 slugs
├── README.md            # English
├── README.zh-CN.md      # 简体中文
├── design-md/<brand>/   # DESIGN.md (+ short README.md) per brand
├── assets/
│   ├── banner.svg       # README header
│   ├── showcase.svg     # 24-card specimen wall built from real tokens
│   └── icon.svg         # repository icon
├── UPSTREAM_README.md   # original curated index (kept verbatim)
├── LICENSE              # MIT — Copyright (c) 2026 VoltAgent
└── CONTRIBUTING.md      # upstream contributing notes
```

## Contributing

Issues and PRs are welcome for anything about *this skill package*: install paths, trigger wording, the index, missing brands, a README fix. Upstream `DESIGN.md` content stays untouched so the snapshot remains traceable to its source — improvements to the analyses themselves should go to [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md).

## Star history

<p align="center">
  <a href="https://star-history.com/#ZeiKis/awesome-design-skill&Date">
    <img src="https://api.star-history.com/svg?repos=ZeiKis/awesome-design-skill&type=Date" alt="Star history" width="640">
  </a>
</p>

<p align="center"><sub>If this made your next page look a little less like everyone else's, a star helps the next person find it.</sub></p>

## Attribution & license

The design collection — every `design-md/` document, `LICENSE`, `CONTRIBUTING.md`, `assets/design-md-pro.svg`, and `UPSTREAM_README.md` — comes from [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md) under the MIT License, `Copyright (c) 2026 VoltAgent`. The `LICENSE` file is included unchanged, and the original README is preserved verbatim as `UPSTREAM_README.md`. `SKILL.md`, `README.md`, and the new visuals in `assets/` are additions made for this skill.

As upstream notes, the design tokens represent publicly visible CSS values and VoltAgent does not claim ownership of any site's visual identity. Brand names, trademarks, and proprietary typefaces belong to their respective owners. This project is unofficial and not affiliated with or endorsed by VoltAgent or any brand it references. Do not use it to pass generated output off as official brand material, or to redistribute brand logos and wordmarks.

MIT License — see [LICENSE](./LICENSE).
