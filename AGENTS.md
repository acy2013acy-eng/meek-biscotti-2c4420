# AGENTS.md

This document provides an overview of the project structure for developers and AI agents working on this codebase.

## Project Overview

A product marketing site with an AI-powered assistant. Built with TanStack Start and deployed on Netlify. Also includes a Steam game server redirect page at `/join.html`.

### Tech Stack

| Layer | Technology |
|-------|------------|
| Framework | TanStack Start |
| Frontend | React 19, TanStack Router v1 |
| Build | Vite 7 |
| Styling | Tailwind CSS 4 |
| UI Components | Radix UI + custom components |
| AI | TanStack AI with multi-provider support |
| Language | TypeScript 5.7 (strict mode) |
| Deployment | Netlify |

## Directory Structure

```
├── public
│   ├── favicon.ico
│   ├── placeholder.png
│   └── join.html          # Static Steam server redirect page
├── src
│   ├── data
│   │   └── products.ts    # Product catalog data
│   ├── routes
│   │   ├── products
│   │   │   └── $productId.tsx  # Product detail page
│   │   ├── __root.tsx     # Root layout
│   │   └── index.tsx      # Product listing home page
│   ├── router.tsx         # TanStack Router setup
│   └── styles.css         # Global styles (Tailwind + CSS vars)
├── netlify.toml           # Build config: vite build, publish dist/client
├── package.json
├── tsconfig.json          # Strict mode, @/* → src/* alias
└── vite.config.ts         # Vite plugins: TanStack Start, Netlify, Tailwind
```

## Key Concepts

### File-Based Routing (TanStack Router)

Routes are files in `src/routes/`:

- `__root.tsx` — root layout wrapping all pages
- `index.tsx` — `/`
- `products/$productId.tsx` — `/products/:id`
- `api.*.ts` — server API endpoints

### Static Files

Files placed in `public/` are served as-is at the root path. `public/join.html` is a static Steam protocol redirect — no React, just a plain HTML page that immediately issues `window.location.href = "steam://connect/..."` on load.

## Configuration Files

| File | Purpose |
|------|---------|
| `vite.config.ts` | Vite plugins: TanStack Start, Netlify, Tailwind |
| `tsconfig.json` | TypeScript with `@/*` path alias for `src/*` |
| `netlify.toml` | Build command, output directory, dev server settings |
| `src/styles.css` | Tailwind imports + CSS custom properties (oklch colors) |

## Development Commands

```bash
npm run dev      # Start dev server (port 3000)
npm run build    # Production build
netlify dev      # Dev server with Netlify platform emulation (port 8888)
```

## Conventions

### Naming
- Components: PascalCase
- Utilities/hooks: camelCase
- Routes: kebab-case files

### Styling
- Tailwind CSS utility classes
- `cn()` helper for conditional class merging
- CSS variables for theme tokens in `styles.css`

### TypeScript
- Strict mode enabled
- Import paths use `@/` alias
- Type-only imports with `type` keyword

### State Management
- React hooks for local state
- Zustand for global state if needed

## Environment Variables

For AI features: `ANTHROPIC_API_KEY`, `OPENAI_API_KEY`, `GEMINI_API_KEY`, or `OLLAMA_BASE_URL`.
