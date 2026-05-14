# Marketing Site with AI Assistant

A product marketing site built with TanStack Start and deployed on Netlify. Features a product catalog, individual product pages, and a Steam server redirect page.

## Tech Stack

- **Framework:** TanStack Start (React 19, TanStack Router v1)
- **Build:** Vite 7
- **Styling:** Tailwind CSS 4
- **Language:** TypeScript 5.7 (strict mode)
- **Deployment:** Netlify

## Local Development

```bash
npm install
npm run dev
```

The dev server starts at `http://localhost:3000`. When using Netlify CLI features (functions, edge, etc.), use:

```bash
netlify dev
```

This runs on port 8888 and emulates all Netlify platform features locally.

## Build

```bash
npm run build
```

Output is written to `dist/client/`.

## Key Pages

| Path | Description |
|------|-------------|
| `/` | Product listing page |
| `/products/:id` | Product detail page |
| `/join.html` | Steam game server redirect (`steam://connect/87.228.59.99:27015`) |
