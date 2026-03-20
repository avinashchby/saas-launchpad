# saas-launchpad

Scaffold a production-ready SaaS application in one command — full-stack boilerplate with auth, multi-tenancy, subscription billing, RBAC, transactional email, admin dashboard, and deployment configs.

![License](https://img.shields.io/badge/license-MIT-blue) ![Agent Compatible](https://img.shields.io/badge/agents-Claude%20Code%20%7C%20Cursor%20%7C%20Codex%20%7C%20Gemini%20CLI%20%7C%20Copilot-green)

## What It Does

Building a SaaS from scratch means assembling a dozen moving parts correctly before you can ship a single feature: auth with session refresh, multi-tenant data isolation, webhook-driven billing state, role enforcement at the database layer, and deployment configs that won't leak secrets. This skill walks an agent through 11 structured phases — from interactive requirements gathering through post-deploy checklist — generating the entire scaffold in one pass. It uses Next.js 15 App Router with Supabase (or Auth.js + Prisma), Stripe (or Lemon Squeezy), and Resend as the default stack, with per-phase reference files containing complete, copy-paste-ready implementation patterns. Every design decision is documented with a WHY comment so the generated code is maintainable, not just functional.

## When to Use This

- Starting a new SaaS product and want a production-grade foundation rather than a tutorial starter
- Building a B2B app that needs organization-based multi-tenancy with role-based access control
- Integrating Stripe subscription billing with idempotent webhook handling for plan provisioning
- Scaffolding a startup MVP that needs to go from zero to deployed on Vercel, Railway, Fly.io, or Docker
- Setting up a multi-tenant database schema with Row Level Security enforced at the PostgreSQL layer
- Adding an admin dashboard with user management, MRR metrics, and subscription oversight to an existing Next.js app

## Key Features

- **Interactive configuration** — prompts for stack, auth method, tenancy model, billing model, deployment target, and email provider before generating any code
- **Multi-tenant schema with RLS** — PostgreSQL schema covering profiles, organizations, memberships, invitations, and subscription events, all with Row Level Security policies
- **Webhook-first billing** — Stripe Checkout + idempotent webhook handlers for `checkout.session.completed`, `customer.subscription.updated`, `customer.subscription.deleted`, `invoice.payment_failed`, and `invoice.paid`
- **Four-role RBAC** — owner/admin/member/viewer hierarchy enforced at three layers: database RLS, server actions, and UI
- **Five transactional email templates** — welcome, org invite, subscription confirmed, payment failed, and password reset via Resend
- **Landing page with pricing table** — hero, problem/solution, features, pricing synced from static config (not Stripe API), testimonials, FAQ, and CTA sections
- **Runtime env validation** — Zod schema validates all required environment variables at startup, not at 2 AM in a webhook handler
- **Deployment configs for four targets** — Vercel (zero config), Railway (`railway.toml`), Fly.io (`fly.toml` + multi-stage Dockerfile), and Docker Compose

## Quick Start

### Install (copy to your agent's skills directory)

```bash
# Claude Code
cp -r ~/Claude\ Code\ Skills/saas-launchpad ~/.claude/skills/

# Or symlink for auto-updates
ln -s ~/Claude\ Code\ Skills/saas-launchpad ~/.claude/skills/saas-launchpad
```

### For other agents
```bash
# Cursor
cp -r ~/Claude\ Code\ Skills/saas-launchpad .cursor/skills/

# Codex CLI
cp -r ~/Claude\ Code\ Skills/saas-launchpad .codex/skills/

# Gemini CLI
cp -r ~/Claude\ Code\ Skills/saas-launchpad .gemini/skills/
```

## Usage Examples

```
/saas-launchpad TaskFlow — a project management SaaS for remote engineering teams
```

```
/saas-launchpad InvoiceKit — B2B invoicing tool with per-seat billing and SSO
```

```
/saas-launchpad DataPipe — usage-based API product, deploy to Fly.io, email via Postmark
```

```
/saas-launchpad StudyOS — solo-user SaaS with magic link auth and Lemon Squeezy billing
```

```
/saas-launchpad AnalyticsPro — workspace-based multi-tenancy, Stripe metered billing, self-hosted Docker
```

## Skill Structure

```
saas-launchpad/
├── SKILL.md                (483 lines — 11-phase scaffold instructions, anti-patterns, design decisions)
└── references/
    ├── auth.md             (408 lines — Supabase SSR client setup, middleware, login/OAuth forms, Auth.js alternative)
    ├── billing.md          (599 lines — Stripe Checkout, webhook handler, Customer Portal, plan gating, Lemon Squeezy alternative)
    ├── deployment.md       (144 lines — Vercel, Railway, Fly.io, Docker configs and health check endpoint)
    └── schema.md           (456 lines — multi-tenant PostgreSQL schema, RLS policies, Prisma alternative, per-seat and usage-based extensions)
```

Total: 2,090 lines across 5 files.

## Part of Forge Skills

This skill is part of the [Forge Skills](../README.md) collection — 23 production-grade agent skills for modern development.

## License

MIT
