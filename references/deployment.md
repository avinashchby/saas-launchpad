# Deployment Reference — SaaS Launchpad

## Vercel

Generate `vercel.json` only if non-default config is needed. Set environment variables via Vercel dashboard or CLI:

```bash
vercel env add STRIPE_SECRET_KEY production
vercel env add STRIPE_WEBHOOK_SECRET production
vercel env add SUPABASE_SERVICE_ROLE_KEY production
vercel env add RESEND_API_KEY production
vercel env add EMAIL_FROM production
```

Set the Stripe webhook endpoint to `https://<domain>/api/webhooks/stripe`.

Vercel auto-detects Next.js. No build config needed unless customizing:
- Headers, redirects, or rewrites in `next.config.ts` (preferred over `vercel.json`)
- Cron jobs: use `vercel.json` `crons` field for usage reporting

## Railway

Generate `railway.toml`:

```toml
[build]
builder = "nixpacks"

[deploy]
healthcheckPath = "/api/health"
healthcheckTimeout = 300
restartPolicyType = "on_failure"
restartPolicyMaxRetries = 3
```

Set environment variables via Railway dashboard or CLI:
```bash
railway variables set STRIPE_SECRET_KEY=sk_live_...
```

## Fly.io

Generate `fly.toml`:

```toml
app = "<project-name>"
primary_region = "iad"

[build]
dockerfile = "Dockerfile"

[http_service]
internal_port = 3000
force_https = true

[[http_service.checks]]
  grace_period = "10s"
  interval = "30s"
  method = "GET"
  path = "/api/health"
  timeout = "5s"
```

Generate a multi-stage Dockerfile:

```dockerfile
FROM node:20-alpine AS base

FROM base AS deps
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci --only=production

FROM base AS builder
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY . .
RUN npm run build

FROM base AS runner
WORKDIR /app
ENV NODE_ENV=production
RUN addgroup --system --gid 1001 nodejs && adduser --system --uid 1001 nextjs
COPY --from=builder /app/public ./public
COPY --from=builder --chown=nextjs:nodejs /app/.next/standalone ./
COPY --from=builder --chown=nextjs:nodejs /app/.next/static ./.next/static
USER nextjs
EXPOSE 3000
ENV PORT=3000
CMD ["node", "server.js"]
```

WHY multi-stage: Final image contains only production artifacts. Cuts image size from ~1.5GB to ~150MB. Faster deploys, smaller attack surface.

Enable `output: "standalone"` in `next.config.ts` for Fly.io/Docker builds:

```typescript
// next.config.ts
const nextConfig = {
  output: "standalone",
};
export default nextConfig;
```

Set secrets via Fly CLI:
```bash
fly secrets set STRIPE_SECRET_KEY=sk_live_...
fly secrets set STRIPE_WEBHOOK_SECRET=whsec_...
fly secrets set SUPABASE_SERVICE_ROLE_KEY=eyJ...
fly secrets set RESEND_API_KEY=re_...
```

## Docker (Self-Hosted)

Use the same Dockerfile as Fly.io. Compose file for local parity:

```yaml
# docker-compose.yml
services:
  app:
    build: .
    ports:
      - "3000:3000"
    env_file:
      - .env.local
    healthcheck:
      test: ["CMD", "wget", "--spider", "http://localhost:3000/api/health"]
      interval: 30s
      timeout: 5s
      retries: 3
```

## Health Check Endpoint

Generate for all deployment targets:

```typescript
// src/app/api/health/route.ts
import { NextResponse } from "next/server";

export async function GET() {
  return NextResponse.json({ status: "ok", timestamp: new Date().toISOString() });
}
```
