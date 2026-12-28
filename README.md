# awesome-design-skill

An [Agent Skill](https://agentskills.io) that turns the full [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md) collection into a single installable skill for AI coding agents.

It bundles **134 `DESIGN.md` files** — design-system analyses extracted from real websites (Stripe, Apple, OpenAI, Vercel, Linear, Spotify, Anthropic, Supabase, and more). Each file captures a site's palette, type scale, component styling, spacing, elevation, do's and don'ts, responsive behavior, and a ready-to-use prompt guide. Ask your agent to build a page "in the style of Stripe", and it pulls `design-md/stripe/DESIGN.md` and follows it as the visual contract.

## Install

Copy or clone this repository into a skills directory your agent reads. The folder name (`awesome-design-skill`) must contain `SKILL.md` at its root.

| Agent | Project-level | User-level |
|-------|---------------|------------|
| Cursor | `.cursor/skills/awesome-design-skill/` or `.agents/skills/awesome-design-skill/` | `~/.cursor/skills/awesome-design-skill/` or `~/.agents/skills/awesome-design-skill/` |
| Claude Code | `.claude/skills/awesome-design-skill/` | `~/.claude/skills/awesome-design-skill/` |
| Codex | `.codex/skills/awesome-design-skill/` | `~/.codex/skills/awesome-design-skill/` |
| WorkBuddy | `.workbuddy/skills/awesome-design-skill/` | `~/.workbuddy/skills/awesome-design-skill/` |

```bash
# example: install globally for Cursor
git clone https://github.com/ZeiKis/awesome-design-skill.git ~/.cursor/skills/awesome-design-skill
```

Start a new agent session after installing so the skill is discovered.

## Use

Invoke the skill by name, or just describe the target style:

```
/awesome-design-skill build a pricing page in the style of stripe
```

```
Make the onboarding screen feel like Linear. Use the awesome-design-skill.
```

The agent then:

1. resolves the brand to a folder slug (`stripe`, `linear.app`, `vercel`, …) using the index in `SKILL.md`,
2. reads `design-md/<brand>/DESIGN.md` in full,
3. builds the UI strictly from its tokens and rules.

Only the skill description is loaded up front; a brand's `DESIGN.md` is read on demand, one brand at a time.

## Contents

```
awesome-design-skill/
├── SKILL.md             # skill entry: usage rules + index of all 134 brand slugs
├── design-md/<brand>/   # DESIGN.md (+ README.md) per brand
├── UPSTREAM_README.md   # original curated index with one-line summaries per brand
├── LICENSE              # MIT (Copyright (c) 2026 VoltAgent)
├── CONTRIBUTING.md      # upstream contributing notes
├── assets/              # upstream banner asset
└── .github/             # upstream repo metadata
```

Every `DESIGN.md` follows the Stitch DESIGN.md format with these sections:

1. Visual Theme & Atmosphere
2. Color Palette & Roles
3. Typography Rules
4. Component Stylings
5. Layout Principles
6. Depth & Elevation
7. Do's and Don'ts
8. Responsive Behavior
9. Agent Prompt Guide

## Attribution and license

The collection — all `design-md/` documents, `LICENSE`, `CONTRIBUTING.md`, `assets/`, `.github/`, and `UPSTREAM_README.md` — is taken from [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md) under the MIT License (Copyright (c) 2026 VoltAgent). The `LICENSE` file is kept unchanged.

As the upstream project notes, the design tokens describe publicly visible CSS values and VoltAgent does not claim ownership of any site's visual identity. Brand names, trademarks, and proprietary typefaces belong to their respective owners. This skill is unofficial and not affiliated with or endorsed by any brand it references. Do not use it to pass generated output off as official brand material or to redistribute brand logos/wordmarks.

MIT License — see [LICENSE](./LICENSE).
