# C3 (create-cloudflare)

CLI for scaffolding Cloudflare Workers (and Pages) projects with framework templates and TypeScript.

For new Workers projects or adding Cloudflare to an existing app with [`cloudflare.config.ts`](https://developers.cloudflare.com/cf/projects/cloudflare-config/), you can also use the [`cf` CLI](https://developers.cloudflare.com/cf/) directly (`cf init my-app` or `cf init .` → `cf dev` → `cf deploy`).

## Quick Start

```bash
# New Worker with cf CLI (generates cloudflare.config.ts)
cf init my-worker

# Interactive framework scaffold with C3 (defaults to Workers)
npm create cloudflare@latest my-app

# Worker API (TypeScript)
npm create cloudflare@latest my-api -- --type=hello-world --ts

# Full-stack framework on Workers (e.g., Astro, React Router, Next.js with vinext)
npm create cloudflare@latest my-site -- --type=web-app --framework=astro
npm create cloudflare@latest my-next-app -- --framework=next
```

## Platform Decision Tree

```
What are you building?

├─ API / WebSocket / Cron / Email handler
│   └─ Workers (default) — `cf init my-api` or `npm create cloudflare@latest my-api -- --type=hello-world`
│
├─ Static site / SSG / SPA / Documentation
│   └─ Workers Static Assets (default) — `cf init .` / `cf deploy ./dist`
│       or `npm create cloudflare@latest my-site -- --type=web-app --framework=astro`
│
├─ Full-stack web app (Vite, Astro, SvelteKit, React Router, Nuxt, Next.js via vinext)
│   └─ Workers (default) — supports Static Assets, Workers Builds (Git CI/CD + branch previews), D1, KV, R2, Durable Objects, Queues
│       `npm create cloudflare@latest my-app -- --framework=next`
│
├─ Existing project (add Cloudflare Workers)
│   └─ `cf init .` (auto-detects framework / build output and generates cloudflare.config.ts)
│
└─ Specifically targeting Cloudflare Pages
    └─ Add `--platform=pages` (C3 defaults to Workers without it)
```

## Interactive Flow

When run without flags, C3 prompts in this order:

1. **Project name** - Directory to create (defaults to current dir with `.`)
2. **Application type** - `hello-world`, `web-app`, `demo`, `pre-existing`, `remote-template`
3. **Platform** - `workers` (default) or `pages` (for web apps only)
4. **Framework** - If web-app: `next`, `remix`, `astro`, `react-router`, `solid`, `svelte`, etc.
5. **TypeScript** - `yes` (recommended) or `no`
6. **Git** - Initialize repository? `yes` or `no`
7. **Deploy** - Deploy now? `yes` or `no` (requires `wrangler login`)

## Installation Methods

```bash
# NPM
npm create cloudflare@latest

# Yarn
yarn create cloudflare

# PNPM
pnpm create cloudflare@latest
```

## In This Reference

| File | Purpose | Use When |
|------|---------|----------|
| **api.md** | Complete CLI flag reference | Scripting, CI/CD, advanced usage |
| **configuration.md** | Generated files, bindings, types | Understanding output, customization |
| **patterns.md** | Workflows, CI/CD, monorepos | Real-world integration |
| **gotchas.md** | Troubleshooting failures | Deployment blocked, errors |

## Reading Order

| Task | Read |
|------|------|
| Create first project | README only |
| Set up CI/CD | README → api → patterns |
| Debug failed deploy | gotchas |
| Understand generated files | configuration |
| Full CLI reference | api |
| Create custom template | patterns → configuration |
| Convert existing project | README → patterns |

## Post-Creation

```bash
cd my-app

# Local dev with hot reload
npm run dev

# Generate TypeScript types for bindings
npm run cf-typegen

# Deploy to Cloudflare
npm run deploy
```

## See Also

- **workers/README.md** - Workers runtime, bindings, APIs
- **workers-ai/README.md** - AI/ML models
- **pages/README.md** - Pages-specific features
- **wrangler/README.md** - Wrangler CLI beyond initial setup
- **d1/README.md** - SQLite database
- **r2/README.md** - Object storage
