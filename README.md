# FlowEngine

Self-hosted white-label client portal for automation agencies (focused on n8n). Manage instances, invite clients, control access permissions, build embeddable UI widgets, and handle billing via Stripe.

---

## Quick Start

```bash
git clone https://github.com/jayantsharma/flowengine.git && cd flowengine && ./setup.sh
```

Open [http://localhost:3000](http://localhost:3000).

`setup.sh` writes `.env` from `.env.docker`, creates the Docker network, and starts the stack. Edit `.env` for your domain and passwords. Using a pre-built image and HTTPS via Traefik are covered under [Deploy](#deploy).

---

## Overview

You run the portal. Your clients log in and see only the instances, workflows, and widgets you assign to them, while you manage hosting, credentials, and billing behind the scenes.

---

## Features

### Manage
Built primarily for n8n — this is the main client-facing view. The underlying hosting layer stays hidden unless you choose to expose it. Also includes management views for OpenClaw and Docker/static website instances (status, URL, notes).

### Overview
Monitor executions and workflows across all connected instances in one place, with filters by workflow, status, and client.

### UI Embeds
Build embeddable chatbots, forms, and UI widgets and link them directly to n8n workflows, automatically picking up the webhook and trigger configuration.

### Templates
Create reusable n8n workflow templates so clients can browse, see required credentials, and import workflows in one click. Push template updates out to live client workflows across instances.

### Credentials
Clients enter their API keys through the portal and credentials are injected straight into their n8n instance. Configure OAuth apps once under Settings (Microsoft, Google, Slack, X, Reddit, LinkedIn) so clients can authenticate directly from the portal.

### Services
Link WhatsApp sessions (via Evolution API) to client instances.

### Hosting
Deploy and manage instances (hidden from simplified clients by default):
- **n8n** — connect any self-hosted instance or optional managed hosting provider
- **OpenClaw** — multi-channel bot platform (Telegram, Discord, Slack)
- **Docker / Website** — manage Docker deployments or static site endpoints
- **External instances** — link any existing instance via URL + API key

### Clients
- Invite clients via email or add managed client records
- Assign which instances each client can access (full access or simplified view)
- Manage payments and subscriptions via Stripe or manual off-platform records
- Track AI token budgets and invite client team members

### Settings
- **Branding** — custom logo and company name
- **Authentication** — Google/GitHub/LinkedIn OAuth and signup restrictions
- **SMTP** — email delivery for client invitations
- **Stripe** — connect your Stripe account to bill clients
- **OAuth apps** — configure Microsoft, Google, Slack, X, Reddit, LinkedIn for client n8n workflows
- **Team** — invite agency team members with role-based access (`owner`, `admin`, `manager`, `member`)
- **API & MCP** — generate `fp_` API keys and connect MCP-compatible assistants

---

## Deploy

### Option 1: Docker Compose (Build from Source)

Everything runs in one stack — no external Supabase account required.

```bash
git clone https://github.com/jayantsharma/flowengine.git
cd flowengine
./setup.sh
```

`setup.sh` copies `.env.docker` to `.env`, creates the Docker network, and starts the stack.

Edit `.env` with your domain and secrets, then:

```bash
docker compose up -d --build
```

Open `http://your-server:3000` (or your domain if using Traefik). Set `PORTAL_DOMAIN=portal.yourdomain.com` in `.env` for automatic HTTPS via Let's Encrypt.

### Option 2: Pre-built Docker Image (Production)

```bash
cp .env.docker .env   # edit .env first
docker compose -f docker-compose.prod.yml up -d
```

To update manually:

```bash
docker compose -f docker-compose.prod.yml pull portal
docker compose -f docker-compose.prod.yml up -d portal
```

Pin a specific version with `IMAGE_TAG=v0.1.1` in `.env`.

### Option 3: Coolify

1. In Coolify, create a new **Docker Compose** service
2. Source: **GitHub** (`jayantsharma/flowengine`)
3. Compose file: `docker-compose.prod.yml`
4. Add environment variables from `.env.docker`
5. Deploy

### Option 4: DigitalOcean Droplet

```bash
curl -fsSL https://get.docker.com | sh
git clone https://github.com/jayantsharma/flowengine.git
cd flowengine
./setup.sh --prod
```

Point your domain to the Droplet IP and set `PORTAL_DOMAIN` in `.env` for HTTPS behind Traefik or Nginx Proxy Manager.

### Option 5: External Supabase

If you already have a Supabase project:

```bash
cp .env.example .env.local
# Fill in your Supabase URL and keys
npm install
npm run build
npm start
```

Run `migrations/supabase-schema.sql` in your Supabase SQL editor.

---

## Environment Variables

### Required

| Variable | Description |
|---|---|
| `POSTGRES_PASSWORD` | Postgres password (self-hosted stack) |
| `JWT_SECRET` | JWT secret (`openssl rand -base64 32`) |
| `ANON_KEY` / `SERVICE_ROLE_KEY` | Supabase JWT keys |
| `SITE_URL` | Public URL users open in their browser |
| `ENCRYPTION_SECRET` | AES-256 key for stored credentials (`openssl rand -hex 32`) |

### Optional

| Variable | Description |
|---|---|
| `SMTP_HOST` / `SMTP_USER` / `SMTP_PASS` / `SMTP_FROM` | Email for client invitations |
| `STRIPE_SECRET_KEY` / `STRIPE_WEBHOOK_SECRET` / `NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY` | Stripe for client billing |
| `AI_BASE_URL` / `AI_API_KEY` / `AI_MODEL` | AI assistant in UI Studio (OpenAI-compatible) |
| `PORTAL_DOMAIN` | Domain for Traefik HTTPS routing |

> Most settings (Stripe, SMTP, branding, n8n API key) can also be configured from the portal Settings UI after login.

---

## Security

- Credentials encrypted at rest with AES-256 via `ENCRYPTION_SECRET`
- Client sessions use Supabase PKCE auth flow
- Row-level security (RLS) enforced in PostgreSQL so clients only access assigned data
- Stripe and SMTP credentials are kept server-side and never exposed to the browser

---

## Tech Stack

- **Next.js 15** + React 19 (App Router)
- **Supabase** — auth (GoTrue), database (PostgreSQL), storage
- **Tailwind CSS 4** + Radix UI + Framer Motion
- **Stripe** (optional billing)
- **Docker** with self-hosted Supabase stack

---

## Author & License

Maintained by **Jayant Sharma** (`jayant.sharma2023@vitstudent.ac.in`).

Licensed under MIT with Commons Clause and Additional Restrictions — see [LICENSE](./LICENSE) for full terms.
