# Support Desk

A multi-tenant support ticketing web app: teams create an organization, invite
teammates with roles, and triage tickets through a shared queue. Built with
TanStack Start (React + TypeScript) and Supabase (Postgres, Auth, Row Level
Security).

Live demo: https://aksuportdesk.lovable.app/

> Honest scope note: this is a portfolio / learning project. It is a working
> ticket queue with auth, organizations, roles and replies — it does **not**
> include AI features, SLA automation, email ingestion, a customer-facing
> portal, or analytics beyond simple ticket counts, despite what earlier
> versions of this README claimed.

## What actually works

- **Authentication** — email/password sign-up and sign-in via Supabase Auth,
  plus "Continue with Google" OAuth (through Lovable Cloud auth).
- **Organizations & onboarding** — a new user creates an organization and
  becomes its owner; the app is scoped to the currently selected org
  (persisted in `localStorage`).
- **Roles** — `owner`, `admin`, `agent`, `viewer`. Owners/admins manage
  members; owner/admin/agent can write (create tickets, reply, change
  status/priority); viewers are read-only in the UI. Only owner/admin can
  delete a ticket.
- **Invites** — owners/admins invite teammates by email with a chosen role;
  the invite is a tokenized link (`/invite/$token`) that can be copied and
  revoked, with expiry/acceptance tracked in the database.
- **Tickets** — create tickets with subject, description, priority
  (`low` / `normal` / `high` / `urgent`) and optional requester name/email;
  list view scoped to the current org; detail view with status workflow
  (`open` → `pending` → `solved` → `closed`) and priority editing.
- **Conversation** — replies on a ticket, including internal notes flagged
  as agent-only.
- **Dashboard** — counts of open / pending / solved / total tickets for the
  current org, plus the 5 most recent tickets.
- **Database** — Supabase Postgres schema defined by SQL migrations in
  `supabase/migrations/` (organizations, memberships, invites, profiles,
  tickets, ticket messages), with generated TypeScript types in
  `src/integrations/supabase/types.ts`.

## Tech stack

- **Frontend / full-stack framework:** TanStack Start + TanStack Router
  (file-based routes in `src/routes/`), React 19, TypeScript
- **Data fetching:** TanStack Query
- **Backend / database / auth:** Supabase (`@supabase/supabase-js`) — Postgres,
  Auth, and server client + auth middleware in `src/integrations/supabase/`
- **UI:** Tailwind CSS 4, shadcn/ui-style components (Radix UI primitives) in
  `src/components/ui/`, Lucide icons, Sonner toasts
- **Forms / validation:** React Hook Form + Zod (where used)
- **Tooling:** Vite, ESLint, Prettier

There is no separate custom REST API server, Docker setup, or message queue in
this repo — the app talks to Supabase directly (browser client + TanStack
Start server functions/middleware).

## Project structure

```
src/
  routes/            File-based routes: landing, auth, invite acceptance,
                     and the authenticated app (dashboard, tickets,
                     new ticket, ticket detail, members, onboarding)
  components/        App shell + UI component library (ui/)
  lib/               Org context / role helpers, error handling, utilities
  integrations/
    supabase/        Browser client, server client, auth middleware,
                     generated database types
    lovable/         Lovable Cloud auth integration (Google OAuth)
supabase/
  migrations/        SQL schema migrations
  config.toml        Supabase project config
```

## Setup and run

Prerequisites: Node.js 22 (or a recent LTS) and a Supabase project.

```bash
npm install
cp .env.example .env   # then fill in your Supabase values
npm run dev
```

Environment variables (names only — see `.env.example`):

| Variable | Used by |
|---|---|
| `VITE_SUPABASE_URL` | Browser client |
| `VITE_SUPABASE_PUBLISHABLE_KEY` | Browser client |
| `VITE_SUPABASE_PROJECT_ID` | Project identification |
| `SUPABASE_URL` | Server client / auth middleware |
| `SUPABASE_PUBLISHABLE_KEY` | Server client / auth middleware |
| `SUPABASE_PROJECT_ID` | Project identification |
| `SUPABASE_SERVICE_ROLE_KEY` | Server-only admin client — **secret, never commit or expose to the browser** |

The publishable key is designed to be public in the browser and relies on
Supabase Row Level Security for data protection. The service role key bypasses
RLS and must stay server-side only.

To set up the database, apply the SQL in `supabase/migrations/` to your
Supabase project (via the Supabase CLI or SQL editor), in filename order.

Other scripts:

```bash
npm run build      # production build
npm run preview    # preview the production build
npm run lint       # ESLint
npm run format     # Prettier
```

## Limitations

- **No automated tests** — there is no test script or test suite in this repo.
- No AI features, SLA timers/automation, email-to-ticket ingestion,
  attachments, customer-facing portal, knowledge base, or reporting beyond
  the dashboard counts listed above.
- Ticket assignment to a specific agent, tags/categories, and search/filter
  on the ticket list are not implemented.
- Notifications are in-app toasts only; there is no email/push notification
  system.
- The Google OAuth flow depends on Lovable Cloud auth configuration, so it
  may not work unchanged outside that environment.
