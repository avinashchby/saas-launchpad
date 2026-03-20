# Billing Reference — SaaS Launchpad

## Stripe Client Setup

```typescript
// src/lib/stripe/client.ts
import Stripe from "stripe";
import "server-only";

if (!process.env.STRIPE_SECRET_KEY) {
  throw new Error("STRIPE_SECRET_KEY is required");
}

export const stripe = new Stripe(process.env.STRIPE_SECRET_KEY, {
  apiVersion: "2024-12-18.acacia",
  typescript: true,
});
```

## Checkout Session Creation

```typescript
// src/app/api/checkout/route.ts
import { NextResponse } from "next/server";
import { createClient } from "@/lib/supabase/server";
import { stripe } from "@/lib/stripe/client";
import { z } from "zod";

const checkoutSchema = z.object({
  priceId: z.string().startsWith("price_"),
  organizationId: z.string().uuid(),
});

export async function POST(request: Request) {
  const supabase = await createClient();
  const { data: { user } } = await supabase.auth.getUser();

  if (!user) {
    return NextResponse.json({ error: "Unauthorized" }, { status: 401 });
  }

  const body = await request.json();
  const parsed = checkoutSchema.safeParse(body);

  if (!parsed.success) {
    return NextResponse.json({ error: "Invalid request" }, { status: 400 });
  }

  const { priceId, organizationId } = parsed.data;

  // Verify user has billing permission for this org
  const { data: membership } = await supabase
    .from("memberships")
    .select("role")
    .eq("user_id", user.id)
    .eq("organization_id", organizationId)
    .single();

  if (!membership || !["owner", "admin"].includes(membership.role)) {
    return NextResponse.json({ error: "Forbidden" }, { status: 403 });
  }

  // Get or create Stripe customer
  const { data: org } = await supabase
    .from("organizations")
    .select("stripe_customer_id, name")
    .eq("id", organizationId)
    .single();

  let customerId = org?.stripe_customer_id;

  if (!customerId) {
    const customer = await stripe.customers.create({
      email: user.email,
      name: org?.name,
      metadata: { organization_id: organizationId },
    });
    customerId = customer.id;

    // Store customer ID — use admin client to bypass RLS for this write
    const { supabaseAdmin } = await import("@/lib/supabase/admin");
    await supabaseAdmin
      .from("organizations")
      .update({ stripe_customer_id: customerId })
      .eq("id", organizationId);
  }

  const session = await stripe.checkout.sessions.create({
    customer: customerId,
    mode: "subscription",
    payment_method_types: ["card"],
    line_items: [{ price: priceId, quantity: 1 }],
    success_url: `${process.env.NEXT_PUBLIC_APP_URL}/settings/billing?success=true`,
    cancel_url: `${process.env.NEXT_PUBLIC_APP_URL}/pricing`,
    subscription_data: {
      metadata: { organization_id: organizationId },
    },
    // Enable automatic tax if configured in Stripe dashboard
    // automatic_tax: { enabled: true },
  });

  return NextResponse.json({ url: session.url });
}
```

## Webhook Handler

```typescript
// src/app/api/webhooks/stripe/route.ts
import { headers } from "next/headers";
import { NextResponse } from "next/server";
import { stripe } from "@/lib/stripe/client";
import { supabaseAdmin } from "@/lib/supabase/admin";
import type Stripe from "stripe";

// Disable body parsing — Stripe needs the raw body for signature verification
export const runtime = "nodejs";

async function handleEvent(event: Stripe.Event) {
  switch (event.type) {
    case "checkout.session.completed": {
      const session = event.data.object as Stripe.Checkout.Session;
      const orgId = session.subscription
        ? (await stripe.subscriptions.retrieve(session.subscription as string))
            .metadata.organization_id
        : null;

      if (!orgId) break;

      await supabaseAdmin
        .from("organizations")
        .update({
          stripe_subscription_id: session.subscription as string,
          stripe_price_id: session.metadata?.price_id ?? null,
          subscription_status: "active",
        })
        .eq("id", orgId);

      break;
    }

    case "customer.subscription.updated": {
      const subscription = event.data.object as Stripe.Subscription;
      const orgId = subscription.metadata.organization_id;

      if (!orgId) break;

      await supabaseAdmin
        .from("organizations")
        .update({
          subscription_status: subscription.status,
          stripe_price_id: subscription.items.data[0]?.price.id ?? null,
        })
        .eq("id", orgId);

      break;
    }

    case "customer.subscription.deleted": {
      const subscription = event.data.object as Stripe.Subscription;
      const orgId = subscription.metadata.organization_id;

      if (!orgId) break;

      await supabaseAdmin
        .from("organizations")
        .update({
          subscription_status: "canceled",
          stripe_subscription_id: null,
          stripe_price_id: null,
        })
        .eq("id", orgId);

      break;
    }

    case "invoice.payment_failed": {
      const invoice = event.data.object as Stripe.Invoice;
      const customerId = invoice.customer as string;

      const { data: org } = await supabaseAdmin
        .from("organizations")
        .select("id")
        .eq("stripe_customer_id", customerId)
        .single();

      if (!org) break;

      await supabaseAdmin
        .from("organizations")
        .update({ subscription_status: "past_due" })
        .eq("id", org.id);

      // TODO: Send payment failed email to org admins
      break;
    }

    case "invoice.paid": {
      const invoice = event.data.object as Stripe.Invoice;
      const customerId = invoice.customer as string;

      const { data: org } = await supabaseAdmin
        .from("organizations")
        .select("id")
        .eq("stripe_customer_id", customerId)
        .single();

      if (!org) break;

      await supabaseAdmin
        .from("organizations")
        .update({ subscription_status: "active" })
        .eq("id", org.id);

      break;
    }
  }

  // Log every event for audit trail
  const orgId = extractOrgId(event);
  if (orgId) {
    await supabaseAdmin.from("subscription_events").insert({
      organization_id: orgId,
      stripe_event_id: event.id,
      event_type: event.type,
      payload: event.data.object as Record<string, unknown>,
    });
  }
}

function extractOrgId(event: Stripe.Event): string | null {
  const obj = event.data.object as Record<string, unknown>;
  if ("metadata" in obj && typeof obj.metadata === "object" && obj.metadata) {
    return (obj.metadata as Record<string, string>).organization_id ?? null;
  }
  return null;
}

export async function POST(request: Request) {
  const body = await request.text();
  const headersList = await headers();
  const signature = headersList.get("stripe-signature");

  if (!signature) {
    return NextResponse.json({ error: "Missing signature" }, { status: 400 });
  }

  let event: Stripe.Event;

  try {
    event = stripe.webhooks.constructEvent(
      body,
      signature,
      process.env.STRIPE_WEBHOOK_SECRET!
    );
  } catch (err) {
    const message = err instanceof Error ? err.message : "Unknown error";
    console.error(`Webhook signature verification failed: ${message}`);
    return NextResponse.json({ error: "Invalid signature" }, { status: 400 });
  }

  try {
    await handleEvent(event);
  } catch (err) {
    console.error(`Webhook handler error for ${event.type}:`, err);
    // Return 200 anyway to prevent Stripe from retrying.
    // Log the error for investigation.
  }

  return NextResponse.json({ received: true });
}
```

## Customer Portal

```typescript
// src/app/api/billing/portal/route.ts
import { NextResponse } from "next/server";
import { createClient } from "@/lib/supabase/server";
import { stripe } from "@/lib/stripe/client";

export async function POST(request: Request) {
  const supabase = await createClient();
  const { data: { user } } = await supabase.auth.getUser();

  if (!user) {
    return NextResponse.json({ error: "Unauthorized" }, { status: 401 });
  }

  const { organizationId } = await request.json();

  const { data: org } = await supabase
    .from("organizations")
    .select("stripe_customer_id")
    .eq("id", organizationId)
    .single();

  if (!org?.stripe_customer_id) {
    return NextResponse.json({ error: "No billing account" }, { status: 400 });
  }

  const session = await stripe.billingPortal.sessions.create({
    customer: org.stripe_customer_id,
    return_url: `${process.env.NEXT_PUBLIC_APP_URL}/settings/billing`,
  });

  return NextResponse.json({ url: session.url });
}
```

## Subscription Hook

```typescript
// src/hooks/use-subscription.ts
"use client";

import { useEffect, useState } from "react";
import { createClient } from "@/lib/supabase/client";

interface Subscription {
  status: string;
  priceId: string | null;
  isActive: boolean;
  isPro: boolean;
}

export function useSubscription(organizationId: string) {
  const [subscription, setSubscription] = useState<Subscription | null>(null);
  const [loading, setLoading] = useState(true);
  const supabase = createClient();

  useEffect(() => {
    async function fetch() {
      const { data } = await supabase
        .from("organizations")
        .select("subscription_status, stripe_price_id")
        .eq("id", organizationId)
        .single();

      if (data) {
        setSubscription({
          status: data.subscription_status,
          priceId: data.stripe_price_id,
          isActive: ["active", "trialing"].includes(data.subscription_status),
          isPro: data.stripe_price_id === process.env.NEXT_PUBLIC_STRIPE_PRO_PRICE_ID,
        });
      }
      setLoading(false);
    }

    fetch();
  }, [organizationId, supabase]);

  return { subscription, loading };
}
```

## Plan Gating Helper

```typescript
// src/lib/stripe/plans.ts
import "server-only";
import { createClient } from "@/lib/supabase/server";

export const PLANS = [
  {
    name: "Free",
    price: 0,
    priceId: null,
    features: ["Up to 3 projects", "Basic analytics", "Community support"],
    limits: { projects: 3, members: 1 },
  },
  {
    name: "Pro",
    price: 29,
    priceId: process.env.NEXT_PUBLIC_STRIPE_PRO_PRICE_ID!,
    features: ["Unlimited projects", "Advanced analytics", "Priority support", "Custom domain"],
    limits: { projects: -1, members: 10 },
    popular: true,
  },
  {
    name: "Enterprise",
    price: 99,
    priceId: process.env.NEXT_PUBLIC_STRIPE_ENTERPRISE_PRICE_ID!,
    features: ["Everything in Pro", "SSO/SAML", "Dedicated support", "SLA", "Audit logs"],
    limits: { projects: -1, members: -1 },
  },
] as const;

export function getPlanByPriceId(priceId: string | null) {
  if (!priceId) return PLANS[0]; // Free
  return PLANS.find((p) => p.priceId === priceId) ?? PLANS[0];
}

export async function checkFeatureAccess(
  organizationId: string,
  feature: "projects" | "members"
): Promise<{ allowed: boolean; limit: number; current: number }> {
  const supabase = await createClient();

  const { data: org } = await supabase
    .from("organizations")
    .select("stripe_price_id, subscription_status")
    .eq("id", organizationId)
    .single();

  const plan = getPlanByPriceId(org?.stripe_price_id ?? null);
  const limit = plan.limits[feature];

  if (limit === -1) return { allowed: true, limit: -1, current: 0 };

  // Count current usage
  let current = 0;
  if (feature === "members") {
    const { count } = await supabase
      .from("memberships")
      .select("*", { count: "exact", head: true })
      .eq("organization_id", organizationId);
    current = count ?? 0;
  }

  return { allowed: current < limit, limit, current };
}
```

## Usage-Based Billing (Metered)

If user selected usage-based billing:

```typescript
// src/lib/stripe/usage.ts
import { stripe } from "@/lib/stripe/client";
import { supabaseAdmin } from "@/lib/supabase/admin";
import "server-only";

// Call this on a cron (e.g., every hour) to report usage to Stripe.
export async function reportUnbilledUsage() {
  const { data: records } = await supabaseAdmin
    .from("usage_records")
    .select("*, organizations!inner(stripe_subscription_id)")
    .eq("stripe_reported", false)
    .limit(1000);

  if (!records?.length) return;

  for (const record of records) {
    const subscriptionId = (record.organizations as { stripe_subscription_id: string })
      .stripe_subscription_id;

    if (!subscriptionId) continue;

    // Get the metered subscription item
    const subscription = await stripe.subscriptions.retrieve(subscriptionId);
    const meteredItem = subscription.items.data.find(
      (item) => item.price.recurring?.usage_type === "metered"
    );

    if (!meteredItem) continue;

    await stripe.subscriptionItems.createUsageRecord(meteredItem.id, {
      quantity: Number(record.quantity),
      timestamp: Math.floor(new Date(record.recorded_at).getTime() / 1000),
      action: "increment",
    });

    await supabaseAdmin
      .from("usage_records")
      .update({ stripe_reported: true })
      .eq("id", record.id);
  }
}

// Call this from your app to record usage
export async function recordUsage(
  organizationId: string,
  metric: string,
  quantity: number
) {
  await supabaseAdmin.from("usage_records").insert({
    organization_id: organizationId,
    metric,
    quantity,
  });
}
```

## Lemon Squeezy Alternative

If user selected Lemon Squeezy instead of Stripe:

```typescript
// src/lib/lemonsqueezy/client.ts
import "server-only";

const BASE_URL = "https://api.lemonsqueezy.com/v1";

async function lsApi(path: string, options?: RequestInit) {
  const response = await fetch(`${BASE_URL}${path}`, {
    ...options,
    headers: {
      Authorization: `Bearer ${process.env.LEMONSQUEEZY_API_KEY}`,
      Accept: "application/vnd.api+json",
      "Content-Type": "application/vnd.api+json",
      ...options?.headers,
    },
  });

  if (!response.ok) {
    throw new Error(`Lemon Squeezy API error: ${response.status}`);
  }

  return response.json();
}

export async function createCheckout(variantId: string, orgId: string) {
  const data = await lsApi("/checkouts", {
    method: "POST",
    body: JSON.stringify({
      data: {
        type: "checkouts",
        attributes: {
          checkout_data: {
            custom: { organization_id: orgId },
          },
          product_options: {
            redirect_url: `${process.env.NEXT_PUBLIC_APP_URL}/settings/billing`,
          },
        },
        relationships: {
          store: { data: { type: "stores", id: process.env.LEMONSQUEEZY_STORE_ID } },
          variant: { data: { type: "variants", id: variantId } },
        },
      },
    }),
  });

  return data.data.attributes.url;
}
```

### Lemon Squeezy Webhook

```typescript
// src/app/api/webhooks/lemonsqueezy/route.ts
import { NextResponse } from "next/server";
import { headers } from "next/headers";
import crypto from "crypto";
import { supabaseAdmin } from "@/lib/supabase/admin";

function verifySignature(payload: string, signature: string): boolean {
  const hmac = crypto.createHmac("sha256", process.env.LEMONSQUEEZY_WEBHOOK_SECRET!);
  const digest = hmac.update(payload).digest("hex");
  return crypto.timingSafeEqual(Buffer.from(signature), Buffer.from(digest));
}

export async function POST(request: Request) {
  const body = await request.text();
  const headersList = await headers();
  const signature = headersList.get("x-signature");

  if (!signature || !verifySignature(body, signature)) {
    return NextResponse.json({ error: "Invalid signature" }, { status: 400 });
  }

  const event = JSON.parse(body);
  const eventName = event.meta.event_name;
  const orgId = event.meta.custom_data?.organization_id;

  if (!orgId) {
    return NextResponse.json({ received: true });
  }

  switch (eventName) {
    case "subscription_created":
    case "subscription_updated": {
      const status = event.data.attributes.status;
      await supabaseAdmin
        .from("organizations")
        .update({
          subscription_status: status === "active" ? "active" : status,
          stripe_subscription_id: String(event.data.id), // reusing column
          stripe_price_id: String(event.data.attributes.variant_id),
        })
        .eq("id", orgId);
      break;
    }

    case "subscription_cancelled": {
      await supabaseAdmin
        .from("organizations")
        .update({ subscription_status: "canceled" })
        .eq("id", orgId);
      break;
    }
  }

  return NextResponse.json({ received: true });
}
```
