# Cloudflare Platform Overview

Cloudflare Developer Platform: comprehensive edge computing ecosystem for full-stack applications on global network across 300+ cities.

## Core Concepts

### Edge Computing Model

**Global Network:**
- Code runs on servers in 300+ cities globally
- Requests execute from nearest location
- Ultra-low latency (<50ms typical)
- Automatic failover and redundancy

**V8 Isolates:**
- Lightweight execution environments (faster than containers)
- Millisecond cold starts
- Zero infrastructure management
- Automatic scaling
- Pay-per-request pricing

### Key Components

**Workers** - Serverless functions & static assets on the edge
- HTTP/scheduled/queue/email handlers
- Static Assets & full-stack frameworks (Vite, Astro, SvelteKit, React Router, Next.js via [vinext](https://vinext.dev/))
- JavaScript/TypeScript/Python/Rust support
- Max 50ms CPU (free), 30s (paid)
- 128MB memory limit

**D1** - SQLite database with global read replication
- Standard SQLite syntax
- Single-writer consistency
- Global read replication
- 25GB database size limit
- Batch operations for transactions

**KV** - Distributed key-value store
- Sub-millisecond reads (edge-cached)
- Eventual consistency (~60s globally)
- 25MB value size limit
- Automatic TTL expiration
- Best for: cache, sessions, feature flags

**R2** - Object storage (S3-compatible)
- Zero egress fees (huge cost advantage)
- Unlimited storage
- 5TB object size limit
- S3-compatible API
- Multipart upload support

**Durable Objects** - Stateful compute with WebSockets
- Single-instance coordination (strong consistency)
- Persistent storage (1GB limit paid)
- WebSocket support
- Automatic hibernation

**Queues** - Message queue system
- At-least-once delivery
- Automatic retries (exponential backoff)
- Dead-letter queue support
- Batch processing

**Pages** - Static site hosting + serverless functions
- Git integration (auto-deploy)
- Directory-based routing
- Framework support (Next.js, Remix, Astro, SvelteKit)
- Built-in preview deployments

**Workers AI** - Run AI models on edge
- LLMs (Llama 3, Mistral, Gemma, Qwen)
- Image generation (Stable Diffusion, DALL-E)
- Embeddings (BGE, GTE)
- Speech recognition (Whisper)
- No GPU management required

**Browser Rendering** - Headless browser automation
- Puppeteer/Playwright support
- Screenshots, PDFs, web scraping
- Session reuse for cost optimization
- MCP server support for AI agents

## Architecture Patterns

### Full-Stack Application

```
┌─────────────────────────────────────────┐
│  Cloudflare Workers (Static Assets+API) │
│  - Static frontend (Vite/Astro/vinext)  │
│  - API routing, auth, business logic    │
└─┬──────┬──────┬──────┬──────┬───────────┘
  │      │      │      │      │
  ▼      ▼      ▼      ▼      ▼
┌────┐ ┌────┐ ┌────┐ ┌────┐ ┌────────────┐
│ D1 │ │ KV │ │ R2 │ │ DO │ │ Workers AI │
└────┘ └────┘ └────┘ └────┘ └────────────┘
```

### Polyglot Storage Pattern

```typescript
export default {
  async fetch(request: Request, env: Env) {
    // KV: Fast cache
    const cached = await env.KV.get(key);
    if (cached) return new Response(cached);

    // D1: Structured data
    const user = await env.DB.prepare(
      "SELECT * FROM users WHERE id = ?"
    ).bind(userId).first();

    // R2: Media files
    const avatar = await env.R2_BUCKET.get(`avatars/${user.id}.jpg`);

    // Durable Objects: Real-time
    const chat = env.CHAT_ROOM.get(env.CHAT_ROOM.idFromName(roomId));

    // Queue: Async processing
    await env.EMAIL_QUEUE.send({ to: user.email, template: 'welcome' });

    return new Response(JSON.stringify({ user }));
  }
};
```

## Cloudflare CLI (`cf`) Essentials

Use the [`cf` CLI](https://developers.cloudflare.com/cf/) for Cloudflare Workers, static sites, full-stack frameworks, and Cloudflare API resource management. `cf init` automatically detects your framework or built static output directory and generates [`cloudflare.config.ts`](https://developers.cloudflare.com/cf/projects/cloudflare-config/). (For existing projects that already have a `wrangler.toml` or `wrangler.jsonc`, keep using Wrangler or convert with `cf migrate`.)

### Installation & Auto-Configuration
```bash
npm install --global cf@latest
cf auth login
cf init my-worker && cd my-worker  # Scaffold and enter a new Worker project
# Or, in an existing frontend/full-stack project: cf init .
```

### Core Commands

For static-only sites without a supported build tool, use the site’s own build and local preview commands. Even after `cf init .`, pass the output directory to `cf deploy ./dist` or `cf previews deploy ./dist` (replace `dist` with the actual output).

```bash
# Development with a configured framework or bundler
cf dev                           # Local dev server (Local Explorer at /cdn-cgi/local/explorer)
cf dev --port 8788               # Custom local port

# Build & Deployment
cf build                         # Build to .cloudflare/output/v1/
cf deploy                        # Build and deploy to production
cf deploy --dry-run              # Build and validate without uploading
cf previews deploy               # Deploy a Worker Preview for the current branch

# CI / Prebuilt Deploy (with CLOUDFLARE_API_TOKEN & CLOUDFLARE_ACCOUNT_ID)
npx cf build
npx cf deploy --prebuilt

# Logs (requires Workers Logs enabled)
cf observability tail --worker my-worker

# Versions & Deployments
cf workers deployments list --worker my-worker
cf workers versions create

# Secrets
cf workers secrets update SECRET_NAME --worker my-worker --type secret_text --text "secret-value"
cf workers secrets list --worker my-worker
# Or upload multiple secrets with a deploy:
cf deploy --secrets-file .env.production

# Agent Command Discovery
cf cli search "create a D1 database"
cf schema d1 create
```

### Resource Management
```bash
# D1
cf d1 create --name my-db
cf d1 migrations apply <DATABASE_ID>
cf d1 query <DATABASE_ID> --sql "SELECT 1"

# KV
cf kv namespaces create --title MY_KV
cf kv keys put my-key --namespace-id <NAMESPACE_ID> --body "value"
cf kv keys list --namespace-id <NAMESPACE_ID>

# R2
cf r2 buckets create --name my-bucket
cf r2 objects put file.txt --bucket-name my-bucket --file ./file.txt
cf r2 objects list --bucket-name my-bucket
```

## Configuration (`cloudflare.config.ts`)

Run `cf init my-worker` or `cf init .` to generate `cloudflare.config.ts` automatically rather than authoring it by hand. Use `"type": "module"` in `package.json` and install `cf` as a devDependency (`npm install --save-dev cf@latest`). Static assets come from Vite's build (`@cloudflare/vite-plugin`), `cf init .`, or `cf deploy ./dist` — `worker.assets` configures runtime routing only (there is no `assets.directory` field in `cloudflare.config.ts`).

Customize the generated file to declare typed bindings, Durable Object exports, triggers, or asset routing:

```typescript
import { bindings, defineConfig, exports, triggers } from "cf/config";
import * as entrypoint from "./src/index.ts" with { type: "cf-worker" };

export default defineConfig({
	worker: {
		name: "my-worker",
		entrypoint,
		compatibilityDate: "2026-11-27",
		// Runtime routing for built static assets (optional)
		assets: {
			notFoundHandling: "single-page-application",
			runWorkerFirst: ["/api/*"],
		},
		env: {
			// Environment variables
			ENVIRONMENT: bindings.text("production"),
			// D1 Database
			DB: bindings.d1({ name: "my-database", id: "YOUR_DATABASE_ID" }),
			// KV Namespace
			KV: bindings.kv({ id: "YOUR_NAMESPACE_ID" }),
			// R2 Bucket
			R2_BUCKET: bindings.r2({ name: "my-bucket" }),
			// Durable Objects
			COUNTER: bindings.durableObject({
				worker: "my-worker",
				exportName: "Counter",
			}),
			// Queues
			MY_QUEUE: bindings.queue({ name: "my-queue" }),
			// Workers AI
			AI: bindings.ai(),
		},
		exports: {
			Counter: exports.durableObject({ storage: "sqlite" }),
		},
		// Cron triggers
		triggers: [triggers.scheduled({ schedule: "0 0 * * *" })],
	},
});
```

## Best Practices

### Performance
- Keep Workers lightweight (<1MB bundled)
- Use bindings over fetch (faster than HTTP)
- Leverage KV and Cache API for frequently accessed data
- Use D1 batch for multiple queries
- Stream large responses

### Security
- Use `cf workers secrets update` or `cf deploy --secrets-file` for API keys
- Use `--mode` with a mode-aware config that selects distinct Worker names for staging and production
- Validate user input
- Implement rate limiting (KV or Durable Objects)
- Configure proper CORS headers

### Cost Optimization
- R2 for large files (zero egress fees vs S3)
- KV for caching (reduce D1/R2 requests)
- Request deduplication with caching
- Efficient D1 queries (proper indexing)
- Monitor usage via Cloudflare Analytics

## Decision Matrix

| Need | Choose |
|------|--------|
| Sub-millisecond reads | KV |
| SQL queries | D1 |
| Large files (>25MB) | R2 |
| Real-time WebSockets | Durable Objects |
| Async background jobs | Queues |
| ACID transactions | D1 |
| Strong consistency | Durable Objects |
| Zero egress costs | R2 |
| AI inference | Workers AI |
| Static site & full-stack hosting | Workers (Static Assets); Pages for existing Pages projects |

## Resources

- Docs: https://developers.cloudflare.com
- `cf` CLI: https://developers.cloudflare.com/cf/
- `cloudflare.config.ts`: https://developers.cloudflare.com/cf/projects/cloudflare-config/
- Workers Static Assets: https://developers.cloudflare.com/workers/static-assets/
- Workers Builds (Git CI/CD): https://developers.cloudflare.com/workers/ci-cd/builds/
- Wrangler (existing Wrangler projects): https://developers.cloudflare.com/workers/wrangler/
- Discord: https://discord.cloudflare.com
- Examples: https://developers.cloudflare.com/workers/examples/
- Status: https://www.cloudflarestatus.com
