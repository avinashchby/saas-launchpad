---
name: saas-launchpad
description: "Scaffold a production-ready SaaS application. Generates full-stack SaaS boilerplate with Next.js App Router, Supabase or alternative auth/database, Stripe or Lemon Squeezy subscription billing, multi-tenant database schema, RBAC, transactional email, admin dashboard, landing page with pricing table, SEO setup, and deployment configs. Use for: create SaaS app, SaaS starter, SaaS boilerplate, subscription app, multi-tenant app, billing integration, SaaS scaffold, startup MVP, B2B SaaS, payment integration. Usage: /saas-launchpad <product name and description>"
---

# SaaS Launchpad — Production SaaS Scaffold

Read this entire file before generating any code. Follow phases in order. Reference files in `references/` contain detailed schemas and implementation patterns — read them when each phase requires it.

---

## Phase 0: Requirements Gathering

Present this prompt to the user before writing any code:

```
## SaaS Launchpad — Configuration

Product name: [from user input]

Answer the following (or press Enter for defaults):

1. Stack
   (a) Next.js 15 + Supabase + Stripe [default]
   (b) Next.js 15 + Supabase + Lemon Squeezy
   (c) Next.js 15 + Auth.js + Prisma + Stripe
   (d) Custom — specify

2. Auth methods (comma-separated)
   (a) Email/password + OAuth (Google, GitHub) [default]
   (b) Magic links only
   (c) Email/password only
   (d) All of the above

3. Multi-tenancy model
   (a) Organization-based — users belong to orgs [default]
   (b) Single-user — no org layer
   (c) Workspace-based — orgs have multiple workspaces

4. Billing model
   (a) Flat-rate tiers (Free / Pro / Enterprise) [default]
   (b) Per-seat pricing
   (c) Usage-based (metered)
   (d) Hybrid (seat + usage)

5. Deployment target
   (a) Vercel [default]
   (b) Railway
   (c) Fly.io
   (d) Docker (self-hosted)

6. Transactional email provider
   (a) Resend [default]
   (b) Postmark
   (c) AWS SES
```

Wait for user responses. Store selections for all subsequent phases.

---

## Phase 1: Project Initialization

### Directory Structure

Generate this structure (adapt to stack selection):

```
<project-name>/
├── src/
│   ├── app/                    # Next.js App Router
│   │   ├── (auth)/             # Auth route group
│   │   │   ├── login/page.tsx
│   │   │   ├── signup/page.tsx
│   │   │   ├── forgot-password/page.tsx
│   │   │   └── layout.tsx
│   │   ├── (dashboard)/        # Authenticated route group
│   │   │   ├── dashboard/page.tsx
│   │   │   ├── settings/
│   │   │   │   ├── page.tsx
│   │   │   │   ├── billing/page.tsx
│   │   │   │   ├── members/page.tsx
│   │   │   │   └── profile/page.tsx
│   │   │   ├── admin/
│   │   │   │   ├── page.tsx
│   │   │   │   ├── users/page.tsx
│   │   │   │   └── subscriptions/page.tsx
│   │   │   └── layout.tsx
│   │   ├── (marketing)/        # Public pages
│   │   │   ├── page.tsx        # Landing page
│   │   │   ├── pricing/page.tsx
│   │   │   └── layout.tsx
│   │   ├── api/
│   │   │   ├── webhooks/
│   │   │   │   └── stripe/route.ts
│   │   │   └── health/route.ts
│   │   ├── layout.tsx          # Root layout
│   │   ├── not-found.tsx
│   │   └── sitemap.ts
│   ├── components/
│   │   ├── ui/                 # Primitives (shadcn/ui)
│   │   ├── auth/
│   │   ├── billing/
│   │   ├── dashboard/
│   │   └── marketing/
│   ├── lib/
│   │   ├── supabase/
│   │   │   ├── client.ts       # Browser client
│   │   │   ├── server.ts       # Server client
│   │   │   ├── middleware.ts   # Auth middleware
│   │   │   └── admin.ts       # Service role client
│   │   ├── stripe/
│   │   │   ├── client.ts
│   │   │   ├── webhooks.ts
│   │   │   └── plans.ts
│   │   ├── email/
│   │   │   ├── client.ts
│   │   │   └── templates.ts
│   │   └── utils.ts
│   ├── hooks/
│   │   ├── use-user.ts
│   │   ├── use-organization.ts
│   │   └── use-subscription.ts
│   └── types/
│       ├── database.ts         # Generated from Supabase
│       └── billing.ts
├── supabase/
│   ├── migrations/
│   │   └── 00001_initial_schema.sql
│   ├── seed.sql
│   └── config.toml
├── public/
├── .env.example
├── .env.local                  # gitignored
├── middleware.ts
├── next.config.ts
├── tailwind.config.ts
├── tsconfig.json
└── package.json
```

### Package Installation

```bash
npx create-next-app@latest <project-name> --typescript --tailwind --eslint --app --src-dir --import-alias "@/*"
cd <project-name>

# Core dependencies
npm install @supabase/supabase-js @supabase/ssr stripe @stripe/stripe-js
npm install resend                          # or postmark
npm install zod server-only
npm install @radix-ui/react-slot class-variance-authority clsx tailwind-merge lucide-react

# Dev dependencies
npm install -D supabase @types/node
npx supabase init
npx shadcn@latest init
```

WHY these choices:
- `@supabase/ssr` over `@supabase/auth-helpers-nextjs` — the auth helpers package is deprecated. `@supabase/ssr` is the official replacement with proper cookie handling for App Router.
- `zod` — runtime validation at API boundaries prevents garbage-in. Cheaper than debugging bad data in production.
- `server-only` — importing this in server files causes a build error if they leak to the client. Prevents accidental secret exposure.
- `shadcn/ui` over full component libraries — copy-paste components you own. No version lock-in, tree-shakes perfectly.

---

## Phase 2: Authentication

Read `references/auth.md` for complete implementation patterns.

### Core Principles

- Store Supabase client creation in `lib/supabase/` with separate browser, server, and middleware variants. Never instantiate clients inline.
- Use middleware to refresh sessions on every request. WHY: Supabase JWTs expire. Without middleware refresh, users get logged out mid-session.
- Protect routes in `middleware.ts`, not in page components. WHY: Layout-level checks still render the page briefly. Middleware redirects before any rendering.

### Anti-Patterns to Avoid

- NEVER store JWTs in localStorage. Use httpOnly cookies via `@supabase/ssr`.
- NEVER check auth in client components to gate access. Use middleware + server components.
- NEVER skip email confirmation in production. Unverified accounts are spam magnets.
- NEVER use Supabase service role key in client code. It bypasses RLS entirely.

---

## Phase 3: Database Schema

Read `references/schema.md` for the complete multi-tenant SQL schema.

### Design Decisions

- Enable Row Level Security (RLS) on every table. No exceptions. WHY: Without RLS, a single API bug leaks all tenant data. RLS is defense-in-depth.
- Use UUIDs for primary keys. WHY: Sequential IDs leak entity counts and are guessable. UUIDs prevent enumeration attacks.
- Store `stripe_customer_id` on the organization, not the user. WHY: Billing is per-org in B2B SaaS. One user may belong to multiple orgs with different subscriptions.
- Use a separate `memberships` join table for user-org relationships. WHY: Direct foreign keys cannot model multiple roles or org switches.

### Anti-Patterns to Avoid

- NEVER store pricing amounts in your database. Stripe is the source of truth. Store only plan IDs and status.
- NEVER use soft deletes on subscription records. Keep the Stripe event log as audit trail instead.
- NEVER skip `updated_at` trigger functions. Stale timestamps break cache invalidation.

---

## Phase 4: Subscription Billing

Read `references/billing.md` for complete Stripe/Lemon Squeezy integration.

### Core Architecture

- Use Stripe Checkout for initial subscription creation. WHY: Handles PCI compliance, SCA/3DS, tax calculation. Building a custom payment form adds liability with zero upside.
- Handle ALL state changes via webhooks, not client-side callbacks. WHY: The Checkout success URL fires even if payment ultimately fails. Webhooks are the only reliable signal.
- Implement idempotent webhook handlers. WHY: Stripe may send the same event multiple times. Processing duplicates causes double-provisioning or data corruption.

### Required Webhook Events

Handle at minimum:
- `checkout.session.completed` — provision access
- `customer.subscription.updated` — plan changes, renewals
- `customer.subscription.deleted` — cancellations
- `invoice.payment_failed` — dunning flow trigger
- `invoice.paid` — confirm renewal success

### Anti-Patterns to Avoid

- NEVER grant access based on Checkout redirect alone. Always wait for webhook confirmation.
- NEVER store card details. Use Stripe Customer Portal for payment method management.
- NEVER hard-code price IDs. Store them in environment variables or a config file.
- NEVER skip webhook signature verification. Unverified webhooks accept forged requests.

---

## Phase 5: RBAC (Role-Based Access Control)

### Role Hierarchy

Define roles on the `memberships` table, not the `users` table. WHY: A user may be an admin in one org and a member in another.

```typescript
// src/lib/permissions.ts
export const ROLES = {
  owner: { level: 100, label: "Owner" },
  admin: { level: 80, label: "Admin" },
  member: { level: 40, label: "Member" },
  viewer: { level: 20, label: "Viewer" },
} as const;

export type Role = keyof typeof ROLES;

export const PERMISSIONS = {
  "org:manage":       ["owner"],
  "org:delete":       ["owner"],
  "members:invite":   ["owner", "admin"],
  "members:remove":   ["owner", "admin"],
  "members:role":     ["owner"],
  "billing:manage":   ["owner", "admin"],
  "content:create":   ["owner", "admin", "member"],
  "content:read":     ["owner", "admin", "member", "viewer"],
  "content:delete":   ["owner", "admin"],
} as const;

export function hasPermission(role: Role, permission: keyof typeof PERMISSIONS): boolean {
  return (PERMISSIONS[permission] as readonly string[]).includes(role);
}
```

### Enforcement Layers

1. **Database (RLS)** — Primary enforcement. Policies check `memberships.role` via `auth.uid()`.
2. **Server actions / API routes** — Secondary check. Call `hasPermission()` before mutations.
3. **UI** — Cosmetic only. Hide buttons the user cannot use. Never rely on UI hiding for security.

### Anti-Patterns to Avoid

- NEVER check permissions only in the UI. Users bypass UIs trivially.
- NEVER store permissions as a JSON blob. Use the `memberships.role` column with RLS policies.
- NEVER allow members to modify their own role. Role changes require higher privilege.

---

## Phase 6: Transactional Email

### Setup (Resend — default)

```typescript
// src/lib/email/client.ts
import { Resend } from "resend";
import "server-only";

if (!process.env.RESEND_API_KEY) {
  throw new Error("RESEND_API_KEY is required");
}

export const resend = new Resend(process.env.RESEND_API_KEY);
```

### Required Email Templates

Generate these transactional emails:
1. **Welcome** — sent after email verification
2. **Organization invite** — with accept/decline links
3. **Subscription confirmed** — plan name, next billing date
4. **Payment failed** — with update-payment-method link (Stripe Customer Portal URL)
5. **Password reset** — time-limited token link

WHY Resend over SendGrid/Mailgun: Superior DX, React email templates, generous free tier (3k/month), reliable deliverability. Postmark is the alternative for highest deliverability requirements.

### Anti-Patterns to Avoid

- NEVER send emails synchronously in API routes. Use background jobs or at minimum fire-and-forget with error logging.
- NEVER include secrets or full tokens in email bodies. Use short-lived, single-use links.

---

## Phase 7: Admin Dashboard

### Required Pages

1. **Overview** (`/admin`) — Total users, MRR, active subscriptions, churn count
2. **Users** (`/admin/users`) — List, search, impersonate, ban/unban
3. **Subscriptions** (`/admin/subscriptions`) — Active plans breakdown, recent changes

### Access Control

Gate the admin route group with middleware:

```typescript
// In middleware.ts — admin route check
if (pathname.startsWith("/admin")) {
  const membership = await getActiveMembership(supabase, user.id);
  if (!membership || !["owner", "admin"].includes(membership.role)) {
    return NextResponse.redirect(new URL("/dashboard", request.url));
  }
}
```

WHY separate admin routes from settings: Admin operates across all users/orgs. Settings are scoped to one org. Mixing them causes permission confusion.

---

## Phase 8: Landing Page & SEO

### Landing Page Structure

Generate a marketing landing page at `/(marketing)/page.tsx` with these sections:
1. Hero — headline, subheading, primary CTA, social proof count
2. Problem/Solution — 3 pain points with resolution
3. Features — 3-6 features with icons
4. Pricing table — synced with Stripe plans, highlight recommended tier
5. Testimonials — placeholder slots (3 minimum)
6. FAQ — 5 common objections
7. Final CTA — repeat primary action

### Pricing Table

Pull plan data from a static config in `lib/stripe/plans.ts`, NOT from Stripe API at render time. WHY: Stripe API calls on every page load add latency and hit rate limits. Define a `PLANS` array with name, price, priceId (from env vars), features list, and limits object. See `references/billing.md` for the full PLANS config.

Mark the recommended tier with `popular: true`. Use -1 for unlimited limits.

### SEO Setup

Generate these files:

1. **Root layout metadata** — in `src/app/layout.tsx`
2. **`src/app/sitemap.ts`** — dynamic sitemap generation
3. **`src/app/robots.ts`** — robots.txt generation
4. **`src/app/opengraph-image.tsx`** — OG image via `ImageResponse`

WHY dynamic sitemap over static: Marketing pages change. A `sitemap.ts` route auto-regenerates.

---

## Phase 9: Environment Variables

Generate `.env.example` with every required variable. Generate `.env.local` with placeholder values.

```bash
# .env.example — commit this file
# App
NEXT_PUBLIC_APP_URL=http://localhost:3000
NEXT_PUBLIC_APP_NAME=

# Supabase
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
SUPABASE_SERVICE_ROLE_KEY=

# Stripe
STRIPE_SECRET_KEY=
STRIPE_WEBHOOK_SECRET=
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=
NEXT_PUBLIC_STRIPE_PRO_PRICE_ID=
NEXT_PUBLIC_STRIPE_ENTERPRISE_PRICE_ID=

# Email (Resend)
RESEND_API_KEY=
EMAIL_FROM=onboarding@resend.dev

# Optional
NEXT_PUBLIC_POSTHOG_KEY=
NEXT_PUBLIC_POSTHOG_HOST=
```

### Validation

Create a runtime env validator loaded at app startup:

```typescript
// src/lib/env.ts
import { z } from "zod";
import "server-only";

const envSchema = z.object({
  NEXT_PUBLIC_SUPABASE_URL: z.string().url(),
  NEXT_PUBLIC_SUPABASE_ANON_KEY: z.string().min(1),
  SUPABASE_SERVICE_ROLE_KEY: z.string().min(1),
  STRIPE_SECRET_KEY: z.string().startsWith("sk_"),
  STRIPE_WEBHOOK_SECRET: z.string().startsWith("whsec_"),
  RESEND_API_KEY: z.string().startsWith("re_"),
  EMAIL_FROM: z.string().email(),
});

export const env = envSchema.parse(process.env);
```

WHY validate at startup: A missing env var discovered at 2 AM in a webhook handler is a production incident. Validating at startup fails fast during deploy.

---

## Phase 10: Deployment

Read `references/deployment.md` for complete configs per platform.

### Key Points by Target

- **Vercel** — Zero config for Next.js. Set env vars via dashboard/CLI. Set Stripe webhook to `https://<domain>/api/webhooks/stripe`.
- **Railway** — Generate `railway.toml` with nixpacks builder and `/api/health` healthcheck.
- **Fly.io / Docker** — Generate multi-stage Dockerfile with `output: "standalone"` in next.config.ts. Final image ~150MB vs ~1.5GB without multi-stage. Generate `fly.toml` with health check config.

### Health Check (all targets)

Generate `/api/health` route returning `{ status: "ok", timestamp }`. WHY: Deployment platforms use this for zero-downtime deploys and automatic restarts.

---

## Phase 11: Post-Scaffold Checklist

After generating all files, present this checklist:

```
## Setup Complete — Next Steps

[ ] 1. Create Supabase project → copy URL + anon key + service role key
[ ] 2. Run `npx supabase db push` to apply migrations
[ ] 3. Create Stripe account → copy publishable + secret keys
[ ] 4. Create Stripe products/prices matching PLANS config
[ ] 5. Set up Stripe webhook endpoint → copy webhook secret
[ ] 6. Create Resend account → verify sending domain
[ ] 7. Fill in all values in .env.local
[ ] 8. Run `npm run dev` and verify:
     - Sign up flow works
     - Email confirmation arrives
     - Stripe checkout redirects correctly
     - Webhook endpoint returns 200
[ ] 9. Deploy to staging and test with Stripe test mode
[ ] 10. Switch Stripe to live mode and deploy to production
```

---

## Global Anti-Patterns

These apply across the entire scaffold:

- NEVER use `"use client"` on pages that can be server components. Default to server. Add `"use client"` only for interactivity (forms, onClick, hooks).
- NEVER fetch data in client components when server components can do it. Client fetches add waterfalls and loading states.
- NEVER use `any` type. Use `unknown` and narrow, or define proper types.
- NEVER commit `.env.local`. Verify `.gitignore` includes it.
- NEVER use `process.env` directly outside `lib/env.ts`. Centralized access enables validation and mocking.
- NEVER disable TypeScript strict mode. It catches real bugs.
- NEVER use inline styles or global CSS for component styling. Use Tailwind utility classes.
- NEVER skip the health check endpoint. Deployment platforms need it for zero-downtime deploys.
