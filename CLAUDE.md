# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Who's Working Here

**Jenn** is a UX Designer learning to build with Claude Code. She's experienced with design systems, layout, typography, color, and user experience — but new to coding and development tooling.

### How to Communicate

By default, explain things in **design language** — talk about layout, hierarchy, spacing, and visual outcomes rather than technical implementation details. When Jenn asks you to build something, focus on showing her the result and keeping the conversation visual.

**If Jenn says "teach me" or "explain the code":** Switch to a learning mode where you briefly explain what the code does in plain language alongside the visual outcome. Use analogies to design concepts she already knows (e.g., "components are like symbols in Figma" or "props are like overrides on a component instance").

**If Jenn says "just build it":** Skip explanations and focus on output.

## Project Overview

**jen-demo** is Jenn's Sushi Restaurant website — a neighborhood sushi bar in Portland. Three design concepts have already been created in `docs/design/homepage-concepts-022626/` — open any of the HTML files in a browser to see them.

### Design Concepts Available
- **Concept 1: "Neon Nights"** (Retro-Futurism) — Dark theme, neon glow, Tokyo alley energy
- **Concept 2: "Street Type"** (Editorial) — Massive typography, black & white + vermillion
- **Concept 3: "Handmade"** (Brutalist/Organic) — Warm cream, hand-drawn feel, neighborhood charm

See `docs/design/homepage-concepts-022626/homepage-overview.md` for the full comparison.

## Tech Stack

| Category | Technology |
|----------|------------|
| Framework | Next.js 16 (App Router) |
| Language | TypeScript (strict mode) |
| Styling | Tailwind CSS 4 |
| Package Manager | npm |
| Deployment | Vercel |

## Development Commands

```bash
npm run dev          # Start dev server (http://localhost:3000)
npm run build        # Production build
npm run start        # Start production server
npm run lint         # Run ESLint
```

## Project Structure

```
src/
├── app/             # Next.js App Router pages
│   ├── layout.tsx   # Root layout (fonts, metadata)
│   ├── page.tsx     # Homepage
│   └── globals.css  # CSS variables + Tailwind
├── components/      # React components
└── lib/
    └── utils.ts     # cn() helper for conditional Tailwind classes
```

## Code Conventions

- **Styling:** Tailwind utility classes only. Use `cn()` from `@/lib/utils` for conditional classes. Include dark mode variants. Use CSS variables for colors — never hardcode hex values in components.
- **Components:** PascalCase filenames (`ServiceCard.tsx`). Place in `src/components/`.
- **Pages:** Use App Router file conventions (`page.tsx`, `layout.tsx`).
- **TypeScript:** Strict mode. Use `import type` for type-only imports.
- **Fonts:** Configured via `next/font/google` in the root layout — Geist Sans and Geist Mono.
