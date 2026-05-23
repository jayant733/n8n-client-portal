# Changelog

All notable changes to FlowEngine Portal are documented here.

Format: `## vX.Y.Z — YYYY-MM-DD`

---

## v0.1.1 — 2026-05-23

- Added Playwright end-to-end test suite for auth, API keys, MCP routes, and portal access control
- Added unit tests for n8n workflow validation, credential normalization, and team access
- Improved CI workflow, Docker deployment templates, and architecture docs

## v0.1.0 — 2026-04-28

Initial release.

- White-labeled client portal for automation agencies
- Self-hosted Supabase stack (Postgres, Auth, Storage, Realtime, Kong)
- n8n instance management — browse, trigger, and manage workflows
- Client management — invite clients, assign instances, role-based access
- Hosting management — deploy n8n, OpenClaw, Docker, or link external instances
- Template library — import/export n8n workflow templates
- UI Studio — build embeddable chatbots and widgets without code
- MCP server — `/api/mcp/*` routes for AI assistant integration via `fp_` API keys
- API keys — portal-specific `fp_` keys for programmatic access
- Settings — branding, SMTP, Stripe, Google/GitHub/LinkedIn OAuth
- WhatsApp session management via Evolution API
- AES-256 encryption for all stored credentials
- Docker Compose setup with Traefik / Coolify / DigitalOcean support
