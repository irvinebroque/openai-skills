# Workers Configuration

## Automatic Configuration with the `cf` CLI (Recommended)

For new projects and existing apps without a Wrangler config file, let the [`cf` CLI](https://developers.cloudflare.com/cf/) generate [`cloudflare.config.ts`](https://developers.cloudflare.com/cf/projects/cloudflare-config/) automatically instead of hand-authoring config from scratch:

```bash
cf init my-worker   # New project (scaffolds cloudflare.config.ts, Vite plugin, scripts)
cf init .           # Existing app (auto-detects framework/build output & creates cloudflare.config.ts)
```

Set `"type": "module"` in `package.json`, use the latest patch of a supported Node.js LTS release (Bun is not supported), and install `cf` as a devDependency (`npm install --save-dev cf@latest`, added automatically by `cf init`) so TypeScript can resolve `cf/config`.

### Customizing `cloudflare.config.ts`

Extend the generated file with typed `bindings`, `triggers`, `assets`, or mode-based configuration:

```typescript
import { bindings, defineConfig, triggers } from "cf/config";
import * as entrypoint from "./src/index.ts" with { type: "cf-worker" };

export default defineConfig(({ mode }) => {
  const isStaging = mode === "staging";
  return {
    worker: {
      name: isStaging ? "my-worker-staging" : "my-worker",
      entrypoint,
      compatibilityDate: "2026-11-27", // Use a recent compatibility date
      assets: {
        notFoundHandling: "single-page-application", // Optional for SPAs ("404-page" for SSGs)
        runWorkerFirst: ["/api/*"],
      },
      env: {
        ENVIRONMENT: bindings.text(isStaging ? "staging" : "production"),
        MY_KV: bindings.kv({ id: "abc123" }),
        MY_BUCKET: bindings.r2({ name: "my-bucket" }),
        DB: bindings.d1({ name: "my-db" }),
        API_KEY: bindings.secret(),
      },
      triggers: [triggers.scheduled({ schedule: "0 */6 * * *" })],
    },
  };
});
```

- `cloudflare.config.ts` does **not** have an `assets.directory` field; static assets come from Vite's client build (`@cloudflare/vite-plugin`), `assetsDirectory` in `wrangler.config.ts` for Wrangler builds, or positional `cf deploy ./dist` for prebuilt static builds.
- Return a complete config object for each `mode` (modes do not inherit/merge blocks).
- For `API_KEY: bindings.secret()`, provide the value on the first deploy with `cf deploy --secrets-file .env.production` (keep the file out of Git).
- Generate binding and runtime types with `cf workers types` (writes `.cloudflare/types/index.d.ts`, updated automatically by `@cloudflare/vite-plugin`). Include `".cloudflare/types"` and `"cloudflare.config.ts"` in `tsconfig.json`.

### `cf` Deploy & CI Commands

```bash
cf dev                                          # Local development
cf deploy                                       # Build & deploy to production
cf deploy --mode staging                        # Deploy staging mode
cf deploy --dry-run                             # Validate without uploading
cf deploy ./dist                                # Deploy prebuilt static assets only

# CI / GitHub Actions (with CLOUDFLARE_API_TOKEN & CLOUDFLARE_ACCOUNT_ID):
npx cf build
npx cf deploy --prebuilt
```

See [Use `cf` in CI](https://developers.cloudflare.com/cf/ci/) and [Workers Builds](https://developers.cloudflare.com/workers/ci-cd/builds/) for Git-connected deploys.

---

## Existing Wrangler Projects (`wrangler.jsonc`)

Keep Wrangler for existing projects that already have `wrangler.jsonc` or `wrangler.toml` (do not run `cf init .` or `cf deploy` directly in a Wrangler repo without converting first via `cf migrate`).

```jsonc
{
  "$schema": "./node_modules/wrangler/config-schema.json",
  "name": "my-worker",
  "main": "src/index.ts",
  "compatibility_date": "2025-01-01", // Use current date for new projects
  
  // Bindings (non-inheritable)
  "vars": { "ENVIRONMENT": "production" },
  "kv_namespaces": [{ "binding": "MY_KV", "id": "abc123" }],
  "r2_buckets": [{ "binding": "MY_BUCKET", "bucket_name": "my-bucket" }],
  "d1_databases": [{ "binding": "DB", "database_name": "my-db", "database_id": "xyz789" }],
  
  // Environments
  "env": {
    "staging": {
      "vars": { "ENVIRONMENT": "staging" },
      "kv_namespaces": [{ "binding": "MY_KV", "id": "staging-id" }]
    }
  }
}
```

## Configuration Rules

**Inheritable**: `name`, `main`, `compatibility_date`, `routes`, `workers_dev`  
**Non-inheritable**: All bindings (`vars`, `kv_namespaces`, `r2_buckets`, etc.)  
**Top-level only**: `migrations`, `keep_vars`, `send_metrics`

**ALWAYS set `compatibility_date` to current date for new projects**

## Bindings

```jsonc
{
  // Environment variables - access via env.VAR_NAME
  "vars": { "ENVIRONMENT": "production" },
  
  // KV (key-value storage)
  "kv_namespaces": [{ "binding": "MY_KV", "id": "abc123" }],
  
  // R2 (object storage)
  "r2_buckets": [{ "binding": "MY_BUCKET", "bucket_name": "my-bucket" }],
  
  // D1 (SQL database)
  "d1_databases": [{ "binding": "DB", "database_name": "my-db", "database_id": "xyz789" }],
  
  // Durable Objects (stateful coordination)
  "durable_objects": {
    "bindings": [{ "name": "COUNTER", "class_name": "Counter" }]
  },
  
  // Queues (message queues)
  "queues": {
    "producers": [{ "binding": "MY_QUEUE", "queue": "my-queue" }],
    "consumers": [{ "queue": "my-queue", "max_batch_size": 10 }]
  },
  
  // Service bindings (worker-to-worker RPC)
  "services": [{ "binding": "SERVICE_B", "service": "service-b" }],
  
  // Analytics Engine
  "analytics_engine_datasets": [{ "binding": "ANALYTICS" }]
}
```

### Secrets

Set via CLI (never in config):

```bash
npx wrangler secret put API_KEY
```

Access: `env.API_KEY`

### Automatic Provisioning (Beta)

Bindings without IDs are auto-created:

```jsonc
{ "kv_namespaces": [{ "binding": "MY_KV" }] }  // ID added on deploy
```

## Routes & Triggers

```jsonc
{
  "routes": [
    { "pattern": "example.com/*", "zone_name": "example.com" }
  ],
  "triggers": {
    "crons": ["0 */6 * * *"]  // Every 6 hours
  }
}
```

## TypeScript Setup

### Automatic Type Generation (Recommended)

```bash
npx wrangler types  # Generates worker-configuration.d.ts for existing Wrangler projects
```

`tsconfig.json`:

```jsonc
{
  "compilerOptions": {
    "target": "ES2022",
    "lib": ["ES2022"],
    "types": ["./worker-configuration.d.ts"]
  },
  "include": ["src/**/*"]
}
```

Use the generated global `Env` type directly:

```typescript
export default {
  async fetch(request: Request, env: Env, ctx: ExecutionContext): Promise<Response> {
    await env.MY_KV.get('key');  // Fully typed, autocomplete works
    return new Response('OK');
  },
};
```

Re-run `npx wrangler types` after changing bindings in wrangler.jsonc

### Manual Type Definition (Legacy)

```typescript
interface Env {
  MY_KV: KVNamespace;
  DB: D1Database;
  API_KEY: string;
}
```

## Advanced Options

```jsonc
{
  // Auto-locate compute near data sources
  "placement": { "mode": "smart" },
  
  // Enable Node.js built-ins (Buffer, process, path, etc.)
  "compatibility_flags": ["nodejs_compat_v2"],
  
  // Observability (10% sampling)
  "observability": { "enabled": true, "head_sampling_rate": 0.1 }
}
```

### Node.js Compatibility

`nodejs_compat_v2` enables:
- `Buffer`, `process.env`, `path`, `stream`
- CommonJS `require()` for Node modules
- `node:` imports (e.g., `import { Buffer } from 'node:buffer'`)

**Note:** Adds ~1-2ms cold start overhead. Use Workers APIs (R2, KV) when possible

## Deployment Commands

```bash
npx wrangler deploy              # Production
npx wrangler deploy --env staging
npx wrangler deploy --dry-run    # Validate only
```

## See Also

- [API](./api.md) - Runtime APIs and bindings usage
- [Patterns](./patterns.md) - Deployment strategies
- [Wrangler](../wrangler/README.md) - CLI reference
