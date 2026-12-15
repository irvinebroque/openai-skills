# Cloudflare Workers

Expert guidance for building, deploying, and optimizing Cloudflare Workers applications.

## Overview

Cloudflare Workers run on V8 isolates (NOT containers/VMs):
- Extremely fast cold starts (< 1ms)
- Global deployment across 300+ locations
- Web standards compliant (fetch, URL, Headers, Request, Response)
- Support JS/TS, Python, Rust, and WebAssembly
- Built-in [Static Assets](../static-assets/README.md), full-stack web frameworks (Vite, Astro, SvelteKit, React Router, Nuxt, Next.js via [vinext](https://vinext.dev/)), and Git-connected CI/CD via [Workers Builds](https://developers.cloudflare.com/workers/ci-cd/builds/)

**Key principle**: Workers use web platform APIs wherever possible for portability.

## Module Worker Pattern (Recommended)

```typescript
export default {
  async fetch(request: Request, env: Env, ctx: ExecutionContext): Promise<Response> {
    return new Response('Hello World!');
  },
};
```

**Handler parameters**:
- `request`: Incoming HTTP request (standard Request object)
- `env`: Environment bindings (KV, D1, R2, ASSETS, secrets, vars)
- `ctx`: Execution context (`waitUntil`, `passThroughOnException`)

## Essential Commands (`cf` CLI)

Use the [`cf` CLI](https://developers.cloudflare.com/cf/) with automatic configuration and [`cloudflare.config.ts`](https://developers.cloudflare.com/cf/projects/cloudflare-config/) for new projects:

```bash
npm install --global cf@latest       # Install cf CLI (current Node.js LTS patch)
cf init my-worker && cd my-worker    # Create a new Workers project
cf init .                            # OR: configure a supported existing app (generates cloudflare.config.ts)
cf dev                               # Local dev server
cf build                             # Build into .cloudflare/output/v1/
cf deploy                            # Build & deploy to production
cf deploy ./dist                     # Deploy a prebuilt static output directory
cf deploy --mode staging             # Deploy a specific mode
cf previews deploy                   # Preview a supported app; use `cf previews deploy ./dist` for static output
cf workers types                     # Generate .cloudflare/types/index.d.ts
```

For existing projects with `wrangler.jsonc`/`wrangler.toml`, continue using `npx wrangler dev` / `npx wrangler deploy` (or convert with `cf migrate`). With `cf`, use `cf observability tail --worker <WORKER_NAME>` for live logs (enable Workers Logs first) and `cf workers secrets update <NAME> --worker <WORKER_NAME>` to rotate one secret.

## When to Use Workers

- Static sites, SPAs, and full-stack web apps (with [Workers Static Assets](../static-assets/README.md) and [Workers Builds](https://developers.cloudflare.com/workers/ci-cd/builds/))
- Web frameworks (Vite/React/Vue, Astro, SvelteKit, React Router, Nuxt, Next.js with [vinext](https://vinext.dev/))
- API endpoints at the edge
- Request/response transformation
- Authentication/authorization layers
- A/B testing and feature flags
- Rate limiting and security
- Proxy/routing logic
- WebSocket applications

## Quick Start

```bash
# New Worker project
cf init my-worker
cd my-worker
cf dev
cf deploy

# Existing web app / framework (auto-detects framework and generates cloudflare.config.ts)
cf init .
cf dev
cf deploy
```

## Handler Signatures

```typescript
// HTTP requests
async fetch(request: Request, env: Env, ctx: ExecutionContext): Promise<Response>

// Cron triggers
async scheduled(event: ScheduledEvent, env: Env, ctx: ExecutionContext): Promise<void>

// Queue consumer
async queue(batch: MessageBatch, env: Env, ctx: ExecutionContext): Promise<void>

// Tail consumer
async tail(events: TraceItem[], env: Env, ctx: ExecutionContext): Promise<void>
```

## Resources

**Docs**: https://developers.cloudflare.com/workers/  
**`cf` CLI**: https://developers.cloudflare.com/cf/  
**Static Assets**: https://developers.cloudflare.com/workers/static-assets/  
**Workers Builds (Git CI/CD)**: https://developers.cloudflare.com/workers/ci-cd/builds/  
**Runtime APIs**: https://developers.cloudflare.com/workers/runtime-apis/

## In This Reference

- [Configuration](./configuration.md) - `cf init .`, `cloudflare.config.ts` (and `wrangler.jsonc`), bindings, modes
- [API](./api.md) - Runtime APIs, bindings, execution context
- [Patterns](./patterns.md) - Common workflows, testing, optimization
- [Frameworks](./frameworks.md) - Full-stack frameworks (`vinext`, Vite, Astro, SvelteKit) & API routers (Hono)
- [Gotchas](./gotchas.md) - Common issues, limits, troubleshooting

## Reading Order

| Task | Start With | Then Read |
|------|------------|-----------|
| First Worker or web app | README → Configuration → API | Patterns |
| Static site / full-stack app | [Static Assets](../static-assets/README.md) → Frameworks | Configuration |
| Add storage/bindings | Configuration → API (binding usage) | See Also links |
| Debug issues | Gotchas | API (specific binding docs) |
| Production optimization | Patterns | API (caching, streaming) |
| Type safety | Configuration (TypeScript) | Frameworks (Hono typing) |

## See Also

- [Static Assets](../static-assets/README.md) - Serving SPAs, SSGs, and full-stack frontends on Workers
- [KV](../kv/README.md) - Key-value storage
- [D1](../d1/README.md) - SQL database
- [R2](../r2/README.md) - Object storage
- [Durable Objects](../durable-objects/README.md) - Stateful coordination
- [Queues](../queues/README.md) - Message queues
- [Wrangler](../wrangler/README.md) - CLI reference for existing Wrangler projects
