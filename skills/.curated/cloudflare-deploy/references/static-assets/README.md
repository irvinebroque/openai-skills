# Cloudflare Static Assets Skill Reference

Expert guidance for deploying and configuring static assets with Cloudflare Workers. This skill covers configuration patterns, routing architectures, asset binding usage, and best practices for SPAs, SSG sites, and full-stack applications.

## Quick Start (`cf` CLI)

Use the [`cf` CLI](https://developers.cloudflare.com/cf/) to automatically configure [`cloudflare.config.ts`](https://developers.cloudflare.com/cf/projects/cloudflare-config/) and deploy:

```bash
# Existing Vite / SPA / full-stack web app (auto-detects framework and adds @cloudflare/vite-plugin)
cf init .
cf dev
cf deploy

# Prebuilt static site / SSG (Hugo, Zola, MkDocs, Vite < 7, or static exports)
npm run build        # or your SSG build command
cf deploy ./dist     # deploy the built output directory directly (no config file required)
```

For Git-connected CI/CD and automatic preview URLs per branch/PR, connect your repository to [Workers Builds](https://developers.cloudflare.com/workers/ci-cd/builds/).

To add a Worker API alongside static assets, import your Worker entrypoint in `cloudflare.config.ts` and route dynamic paths first (`assets: { runWorkerFirst: ["/api/*"] }`; see [configuration.md](configuration.md)).

## Workers Static Assets vs Cloudflare Pages

| Factor | Workers Static Assets | Cloudflare Pages |
|--------|----------------------|------------------|
| **Use case** | Static sites, SSGs, SPAs, full-stack frameworks, & hybrid APIs | Static sites & JAMstack apps (existing Pages projects) |
| **Frameworks** | Vite, Astro, SvelteKit, React Router, Nuxt, Next.js ([vinext](https://vinext.dev/)) | SvelteKit, Astro, Nuxt, Qwik, Solid Start |
| **Git CI/CD** | [Workers Builds](https://developers.cloudflare.com/workers/ci-cd/builds/) (auto-config + branch previews) | Built-in Git integration + branch previews |
| **Worker control** | Full Workers runtime, bindings, Durable Objects, Queues, Cron | Pages Functions (`functions/` file-based routing) |
| **Configuration** | `cf init .` / `cloudflare.config.ts` (or `wrangler.jsonc`) | Dashboard or `wrangler.jsonc` (`pages_build_output_dir`) |

**Decision tree:**

- Static site, SSG, or SPA → Workers Static Assets (`cf init .` or `cf deploy ./dist`)
- Full-stack web app or framework (Vite, Astro, SvelteKit, React Router, Nuxt, Next.js via `vinext`) → Workers Static Assets + Workers
- API routes + frontend, custom routing, or Git builds → Workers Static Assets + [Workers Builds](https://developers.cloudflare.com/workers/ci-cd/builds/)
- Maintaining an existing Cloudflare Pages project → [Pages](../pages/README.md)

## Reading Order

1. **configuration.md** - `cf init .`, `cloudflare.config.ts` (and `wrangler.jsonc`), routing options
2. **api.md** - ASSETS binding API, request/response handling
3. **patterns.md** - Common patterns (SPA, API routes, auth, A/B testing)
4. **gotchas.md** - Limits, errors, performance tips

## In This Reference

- **[configuration.md](configuration.md)** - Setup, deployment, configuration
- **[api.md](api.md)** - API endpoints, methods, interfaces
- **[patterns.md](patterns.md)** - Common patterns, use cases, examples
- **[gotchas.md](gotchas.md)** - Troubleshooting, best practices, limitations

## See Also

- [Cloudflare Workers Docs](https://developers.cloudflare.com/workers/)
- [Static Assets Docs](https://developers.cloudflare.com/workers/static-assets/)
- [Cloudflare CLI (`cf`)](https://developers.cloudflare.com/cf/)
- [Workers Builds](https://developers.cloudflare.com/workers/ci-cd/builds/)
- [Cloudflare Pages](https://developers.cloudflare.com/pages/)
