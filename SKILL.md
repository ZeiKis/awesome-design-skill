---
name: awesome-design-skill
description: Full collection of 134 DESIGN.md design-system documents extracted from real websites (Stripe, Apple, OpenAI, Vercel, Linear, Spotify, Anthropic, Supabase, Figma, Notion, etc.). Use when the user wants to build or restyle a UI in the visual language of a named brand or site ("make it look like Stripe", "a Linear-style dashboard", "Vercel-looking landing page"), asks for a ready-made design system spec (colors, typography, components, layout, spacing, depth, responsive rules) to follow, or wants to compare design languages across sites.
---

# Awesome Design Skill

This repository packages the complete [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md) collection as an Agent Skill: 134 brand-style design system documents written for AI coding agents. Drop-in usage is "follow `DESIGN.md` as the visual contract for the UI you build."

## What is inside

| Path | Contents |
|------|----------|
| `design-md/<brand>/DESIGN.md` | The design system spec for one site (tokens + rules + agent prompt guide) |
| `design-md/<brand>/README.md` | Short note for that brand (present for most brands) |
| `UPSTREAM_README.md` | Upstream curated index of all brands, grouped by industry, with one-line style summaries |
| `LICENSE` | MIT license (Copyright (c) 2026 VoltAgent) — must travel with any reuse |
| `CONTRIBUTING.md`, `assets/`, `.gitignore` | Original repository files plus the skill's banner/showcase/icon SVGs |

Each `DESIGN.md` typically opens with a YAML frontmatter block (`version`, `name`, `description`, `colors`, `typography` tokens) followed by these sections:

1. Visual Theme & Atmosphere
2. Color Palette & Roles
3. Typography Rules
4. Component Stylings
5. Layout Principles
6. Depth & Elevation
7. Do's and Don'ts
8. Responsive Behavior
9. Agent Prompt Guide

## How to use

1. **Identify the target brand.** Match what the user names to a folder slug below. If the name is ambiguous (e.g. "Google" → `gemini` or `cal`, "Runway" → `runwayml`, "Square" → `squareup`), check `UPSTREAM_README.md` for the one-line descriptions, or list `design-md/` and pick the closest slug; ask the user only if two plausible candidates remain. If the user names a brand that is not in the collection, say so, offer the closest available match, or fall back to their written description.
2. **Read the whole spec first.** Read `design-md/<brand>/DESIGN.md` in full before writing any UI code. Do not rely on the folder name or the README one-liner alone.
3. **Treat it as the visual contract.** All colors (use the hex tokens as given), typography hierarchy (families, weights, sizes, tracking, line-height), component styling and states, spacing/grid/whitespace rules, shadow/elevation system, do's and don'ts, and responsive breakpoints come from the file. Where the spec includes an Agent Prompt Guide with ready prompts or a quick color reference, use it.
4. **Load only what you need.** Read one brand's `DESIGN.md` at a time; never preload the whole `design-md/` tree into context. Only open a second brand if the user explicitly asks to compare or blend styles (e.g. "Stripe's layout, Linear's dark surfaces" → read both and state which traits come from which).
5. **Fonts are named, not bundled.** Proprietary families referenced in specs (e.g. Söhne, Geist, Universal Sans) are not shipped here. If a font is unavailable in the project, use the spec's fallback stack and say so instead of downloading or pirating fonts.
6. **Respect the guardrails.** If a spec marks something as a Don't (e.g. "never use the accent for body text", "no gradients on cards"), honor it; when the user's explicit request conflicts with a spec rule, follow the user and mention the deviation.
7. **Attribution.** This collection is MIT-licensed by VoltAgent; brand names and visual identities belong to their owners. When redistributing derived work, keep `LICENSE` and the original attribution. Do not present generated output as official brand material or reuse brand logos/wordmarks.

### Example requests

- "Build a pricing page in the style of Stripe." → `design-md/stripe/DESIGN.md`
- "Redesign this dashboard so it feels like Linear." → `design-md/linear.app/DESIGN.md`
- "Give this docs site Anthropic's editorial, ivory-paper feel." → `design-md/anthropic/DESIGN.md`
- "Make the onboarding flow look like Raycast's dark command palette." → `design-md/raycast/DESIGN.md`
- "Compare Vercel, Supabase and Figma's color systems." → read those three only, summarize the differences.

## Brand index (folder slugs under `design-md/`)

```
1win, airbnb, airtable, algolia, aljazeera, anthropic, apple, arc, basecamp, binance, bitbucket, bmw, bmw-m, bugatti, cal, character, chase, circleci, claude, clay, clickhouse, cohere, coinbase, composio, cursor, databricks, deepseek, dell-1996, deloitte, dji, docker, dribbble, elevenlabs, expo, ferrari, figma, framer, gamma, gemini, ghost, gitbook, github, gitlab, hashicorp, hp, huggingface, ibm, intercom, jenkins, jobright, kraken, lamborghini, langchain, linear.app, loom, lovable, mastercard, mckinsey, mercury, meta, midjourney, minimax, mintlify, miro, mistral.ai, mixpanel, monday, mongodb, mydealz, nerdwallet, netlify, nike, nintendo-2001, notion, nuxt, nvidia, ollama, openai, opencode.ai, oracle, oura, palantir, paypal, perplexity, pinterest, planetscale, playstation, posthog, prisma, ramp, raycast, renault, replicate, replit, resend, retool, revolut, runwayml, sanity, sap, sentry, shopify, sketch, slack, snowflake, spacex, spotify, squareup, starbucks, storybook, stripe, suno, supabase, superhuman, svelte, tailwindcss, tesla, theverge, threads, todoist, together.ai, uber, v0, vercel, vite, vodafone, voltagent, warp, webflow, wired, wise, x.ai, ysl, zapier
```

Path pattern: `design-md/<slug>/DESIGN.md` (e.g. `design-md/stripe/DESIGN.md`, `design-md/vercel/DESIGN.md`).
