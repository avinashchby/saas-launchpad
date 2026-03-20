# Database Schema Reference — SaaS Launchpad

## Multi-Tenant Schema (Supabase/PostgreSQL)

Generate this as `supabase/migrations/00001_initial_schema.sql`.

```sql
-- Enable required extensions
create extension if not exists "uuid-ossp";

-- ============================================================
-- USERS (extends Supabase auth.users)
-- ============================================================
-- Do NOT duplicate auth.users. Store only app-specific profile data.
create table public.profiles (
  id uuid primary key references auth.users(id) on delete cascade,
  full_name text,
  avatar_url text,
  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now()
);

-- Auto-create profile on signup
create or replace function public.handle_new_user()
returns trigger
language plpgsql
security definer set search_path = ''
as $$
begin
  insert into public.profiles (id, full_name, avatar_url)
  values (
    new.id,
    coalesce(new.raw_user_meta_data ->> 'full_name', new.raw_user_meta_data ->> 'name'),
    new.raw_user_meta_data ->> 'avatar_url'
  );
  return new;
end;
$$;

create trigger on_auth_user_created
  after insert on auth.users
  for each row execute function public.handle_new_user();

-- ============================================================
-- ORGANIZATIONS
-- ============================================================
create table public.organizations (
  id uuid primary key default uuid_generate_v4(),
  name text not null,
  slug text not null unique,
  logo_url text,
  stripe_customer_id text unique,
  stripe_subscription_id text unique,
  stripe_price_id text,
  subscription_status text default 'inactive'
    check (subscription_status in (
      'active', 'inactive', 'trialing', 'past_due', 'canceled', 'unpaid'
    )),
  trial_ends_at timestamptz,
  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now()
);

-- Generate slug from name
create or replace function public.slugify(text)
returns text
language sql
immutable strict
as $$
  select lower(regexp_replace(regexp_replace($1, '[^a-zA-Z0-9\s-]', '', 'g'), '[\s]+', '-', 'g'));
$$;

-- ============================================================
-- MEMBERSHIPS (user <-> org join table)
-- ============================================================
create type public.membership_role as enum ('owner', 'admin', 'member', 'viewer');

create table public.memberships (
  id uuid primary key default uuid_generate_v4(),
  user_id uuid not null references auth.users(id) on delete cascade,
  organization_id uuid not null references public.organizations(id) on delete cascade,
  role public.membership_role not null default 'member',
  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now(),

  unique(user_id, organization_id)
);

create index idx_memberships_user on public.memberships(user_id);
create index idx_memberships_org on public.memberships(organization_id);

-- ============================================================
-- INVITATIONS
-- ============================================================
create table public.invitations (
  id uuid primary key default uuid_generate_v4(),
  organization_id uuid not null references public.organizations(id) on delete cascade,
  email text not null,
  role public.membership_role not null default 'member',
  invited_by uuid not null references auth.users(id),
  token text not null unique default encode(gen_random_bytes(32), 'hex'),
  expires_at timestamptz not null default (now() + interval '7 days'),
  accepted_at timestamptz,
  created_at timestamptz not null default now(),

  unique(organization_id, email)
);

create index idx_invitations_token on public.invitations(token);
create index idx_invitations_email on public.invitations(email);

-- ============================================================
-- SUBSCRIPTION EVENTS (audit log)
-- ============================================================
create table public.subscription_events (
  id uuid primary key default uuid_generate_v4(),
  organization_id uuid not null references public.organizations(id) on delete cascade,
  stripe_event_id text not null unique,
  event_type text not null,
  payload jsonb not null default '{}'::jsonb,
  created_at timestamptz not null default now()
);

create index idx_sub_events_org on public.subscription_events(organization_id);
create index idx_sub_events_stripe on public.subscription_events(stripe_event_id);

-- ============================================================
-- UPDATED_AT TRIGGER (reusable)
-- ============================================================
create or replace function public.set_updated_at()
returns trigger
language plpgsql
as $$
begin
  new.updated_at = now();
  return new;
end;
$$;

create trigger set_profiles_updated_at
  before update on public.profiles
  for each row execute function public.set_updated_at();

create trigger set_organizations_updated_at
  before update on public.organizations
  for each row execute function public.set_updated_at();

create trigger set_memberships_updated_at
  before update on public.memberships
  for each row execute function public.set_updated_at();

-- ============================================================
-- ROW LEVEL SECURITY
-- ============================================================

-- Profiles: users can read/update only their own profile
alter table public.profiles enable row level security;

create policy "Users can read own profile"
  on public.profiles for select
  using (auth.uid() = id);

create policy "Users can update own profile"
  on public.profiles for update
  using (auth.uid() = id);

-- Organizations: members can read their orgs
alter table public.organizations enable row level security;

create policy "Members can read their organizations"
  on public.organizations for select
  using (
    exists (
      select 1 from public.memberships
      where memberships.organization_id = organizations.id
        and memberships.user_id = auth.uid()
    )
  );

create policy "Owners can update their organizations"
  on public.organizations for update
  using (
    exists (
      select 1 from public.memberships
      where memberships.organization_id = organizations.id
        and memberships.user_id = auth.uid()
        and memberships.role in ('owner', 'admin')
    )
  );

-- Memberships: members can read their org's memberships
alter table public.memberships enable row level security;

create policy "Members can read org memberships"
  on public.memberships for select
  using (
    exists (
      select 1 from public.memberships as m
      where m.organization_id = memberships.organization_id
        and m.user_id = auth.uid()
    )
  );

create policy "Admins can insert memberships"
  on public.memberships for insert
  with check (
    exists (
      select 1 from public.memberships as m
      where m.organization_id = memberships.organization_id
        and m.user_id = auth.uid()
        and m.role in ('owner', 'admin')
    )
  );

create policy "Admins can update memberships"
  on public.memberships for update
  using (
    exists (
      select 1 from public.memberships as m
      where m.organization_id = memberships.organization_id
        and m.user_id = auth.uid()
        and m.role in ('owner', 'admin')
    )
  );

create policy "Admins can delete memberships"
  on public.memberships for delete
  using (
    exists (
      select 1 from public.memberships as m
      where m.organization_id = memberships.organization_id
        and m.user_id = auth.uid()
        and m.role in ('owner', 'admin')
    )
    -- Prevent removing yourself if you're the last owner
    and not (
      memberships.user_id = auth.uid()
      and memberships.role = 'owner'
      and (
        select count(*) from public.memberships as m2
        where m2.organization_id = memberships.organization_id
          and m2.role = 'owner'
      ) = 1
    )
  );

-- Invitations: org admins can manage, invited users can read their own
alter table public.invitations enable row level security;

create policy "Admins can manage invitations"
  on public.invitations for all
  using (
    exists (
      select 1 from public.memberships
      where memberships.organization_id = invitations.organization_id
        and memberships.user_id = auth.uid()
        and memberships.role in ('owner', 'admin')
    )
  );

create policy "Invited users can read their invitations"
  on public.invitations for select
  using (
    email = (select auth.jwt() ->> 'email')
  );

-- Subscription events: org members can read
alter table public.subscription_events enable row level security;

create policy "Members can read subscription events"
  on public.subscription_events for select
  using (
    exists (
      select 1 from public.memberships
      where memberships.organization_id = subscription_events.organization_id
        and memberships.user_id = auth.uid()
    )
  );
```

## Seed Data

Generate as `supabase/seed.sql`:

```sql
-- Seed data is only for local development.
-- In production, organizations and memberships are created through the app.

-- No seed needed for auth.users — use Supabase dashboard or signup flow.
-- After creating a test user via signup, run:

-- insert into public.organizations (id, name, slug)
-- values ('00000000-0000-0000-0000-000000000001', 'Test Org', 'test-org');

-- insert into public.memberships (user_id, organization_id, role)
-- values ('<your-test-user-uuid>', '00000000-0000-0000-0000-000000000001', 'owner');
```

## Per-Seat Schema Extension

If user selected per-seat billing, add:

```sql
create table public.seats (
  id uuid primary key default uuid_generate_v4(),
  organization_id uuid not null references public.organizations(id) on delete cascade,
  user_id uuid references auth.users(id) on delete set null,
  stripe_subscription_item_id text,
  allocated_at timestamptz not null default now(),
  released_at timestamptz
);

create index idx_seats_org on public.seats(organization_id);
```

## Usage-Based Schema Extension

If user selected usage-based billing, add:

```sql
create table public.usage_records (
  id uuid primary key default uuid_generate_v4(),
  organization_id uuid not null references public.organizations(id) on delete cascade,
  metric text not null,           -- e.g., 'api_calls', 'storage_gb'
  quantity bigint not null,
  recorded_at timestamptz not null default now(),
  stripe_reported boolean not null default false
);

create index idx_usage_org_metric on public.usage_records(organization_id, metric);
create index idx_usage_unreported on public.usage_records(stripe_reported) where not stripe_reported;
```

## Prisma Schema (Stack Option C)

If user selected Auth.js + Prisma:

```prisma
generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

model User {
  id            String    @id @default(cuid())
  name          String?
  email         String    @unique
  emailVerified DateTime?
  image         String?
  passwordHash  String?
  accounts      Account[]
  sessions      Session[]
  memberships   Membership[]
  invitedBy     Invitation[] @relation("InvitedBy")
  createdAt     DateTime  @default(now())
  updatedAt     DateTime  @updatedAt
}

model Account {
  id                String  @id @default(cuid())
  userId            String
  type              String
  provider          String
  providerAccountId String
  refresh_token     String?
  access_token      String?
  expires_at        Int?
  token_type        String?
  scope             String?
  id_token          String?
  session_state     String?
  user              User    @relation(fields: [userId], references: [id], onDelete: Cascade)

  @@unique([provider, providerAccountId])
}

model Session {
  id           String   @id @default(cuid())
  sessionToken String   @unique
  userId       String
  expires      DateTime
  user         User     @relation(fields: [userId], references: [id], onDelete: Cascade)
}

model Organization {
  id                    String        @id @default(cuid())
  name                  String
  slug                  String        @unique
  logoUrl               String?
  stripeCustomerId      String?       @unique
  stripeSubscriptionId  String?       @unique
  stripePriceId         String?
  subscriptionStatus    String        @default("inactive")
  trialEndsAt           DateTime?
  memberships           Membership[]
  invitations           Invitation[]
  subscriptionEvents    SubscriptionEvent[]
  createdAt             DateTime      @default(now())
  updatedAt             DateTime      @updatedAt
}

enum MembershipRole {
  owner
  admin
  member
  viewer
}

model Membership {
  id             String         @id @default(cuid())
  userId         String
  organizationId String
  role           MembershipRole @default(member)
  user           User           @relation(fields: [userId], references: [id], onDelete: Cascade)
  organization   Organization   @relation(fields: [organizationId], references: [id], onDelete: Cascade)
  createdAt      DateTime       @default(now())
  updatedAt      DateTime       @updatedAt

  @@unique([userId, organizationId])
  @@index([organizationId])
}

model Invitation {
  id             String          @id @default(cuid())
  organizationId String
  email          String
  role           MembershipRole  @default(member)
  invitedById    String
  token          String          @unique @default(cuid())
  expiresAt      DateTime
  acceptedAt     DateTime?
  organization   Organization    @relation(fields: [organizationId], references: [id], onDelete: Cascade)
  invitedBy      User            @relation("InvitedBy", fields: [invitedById], references: [id])
  createdAt      DateTime        @default(now())

  @@unique([organizationId, email])
  @@index([token])
  @@index([email])
}

model SubscriptionEvent {
  id             String       @id @default(cuid())
  organizationId String
  stripeEventId  String       @unique
  eventType      String
  payload        Json         @default("{}")
  organization   Organization @relation(fields: [organizationId], references: [id], onDelete: Cascade)
  createdAt      DateTime     @default(now())

  @@index([organizationId])
}
```
