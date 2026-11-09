# 🏛️ Welcome to the Trestle Wiki

> **Trestle** is an open-source, privacy-first productivity and project management platform. It unifies project tracking, canonical tasks, interactive Kanban workflows, milestone roadmaps, live task time tracking, and team knowledge into a single, high-performance static binary.

Welcome to the official developer and operator wiki for **[Trestle](https://github.com/blackstart-labs/trestle)**. This wiki serves as the central index for technical architecture, operator runbooks, API specifications, and contributor guides.

## 🗺️ Wiki Navigation & Documentation Index

```
├── 🚀 Getting Started
│   ├── Quickstart Guide (Local & Homelab)
│   ├── Environment Configuration (.env)
│   └── Operator CLI Commands
├── 🏗️ Architecture & Internals
│   ├── Modular Monolith Architecture
│   ├── Database Schema & PostgreSQL Migrations
│   ├── Identity, Argon2id & Session Lifecycles
│   └── Content Security Policy (CSP) & Hardening
├── 💼 User Manual & Core Features
│   ├── Multi-Tenant Workspaces & RBAC
│   ├── Projects, Prefix Keys & Task Identity
│   ├── List View vs. Kanban Board
│   ├── Milestone Timelines & Gantt View
│   ├── Live Task Time Tracking & Timesheets
│   └── Telegram, Discord & Slack Integrations
├── 🌐 Operations & Self-Hosting
│   ├── Docker Hub & Docker Compose Deployment
│   ├── Reverse Proxy (Caddy, Nginx, Cloudflare Tunnels)
│   ├── Production Backups & Restoration
│   └── Disaster Recovery
└── 🤝 Contributing & Community
    ├── Design System Guard (AGENTS.md)
    ├── Development Workflow & Testing
    └── Releases & Versioning
```

## ⚡ Core Principles & Architecture

Trestle is built with a clear architectural philosophy:

1. **Single Lightweight Binary (`go:embed`)**: The Go backend embeds the compiled Svelte 5 single-page application into one static executable. It has zero runtime dependencies beyond a PostgreSQL database.
2. **Zero SaaS Telemetry**: No third-party analytics, no tracking pixels, and no external CDNs.
3. **Strict Content Security Policy (CSP)**: `default-src 'none'; script-src 'self'; style-src 'self'; font-src 'self'; img-src 'self' blob:;`
4. **Atomic Task Identity**: Tasks receive permanent, human-readable prefix keys (e.g. `WEB-42`, `CORE-101`) that link boards, commits, and activity logs.
5. **Complete Data Portability**: Full JSON data export for individual projects and entire workspaces—you own your data at all times.

---

## 🚀 Quick Reference Links

| Resource | Description | Link |
|---|---|---|
| **Live Docs Site** | Full interactive documentation with global `⌘K` search | [tresstle.vercel.app](https://tresstle.vercel.app) |
| **Docker Hub** | Official production container images | [hub.docker.com/r/marufsarker/trestle](https://hub.docker.com/r/marufsarker/trestle) |
| **System Architecture** | Technical architecture specifications | [`docs/architecture.md`](https://github.com/blackstart-labs/trestle/blob/main/docs/architecture.md) |
| **REST API Reference** | Comprehensive HTTP API contracts & CSRF defense | [`docs/api.md`](https://github.com/blackstart-labs/trestle/blob/main/docs/api.md) |
| **Database Schema** | PostgreSQL schema, indices, and migrations | [`docs/database.md`](https://github.com/blackstart-labs/trestle/blob/main/docs/database.md) |
| **Production Runbook** | Self-hosting, backups, and reverse proxies | [`docs/operations.md`](https://github.com/blackstart-labs/trestle/blob/main/docs/operations.md) |
| **Design Rules** | Design tokens, typography, and accessibility rules | [`AGENTS.md`](https://github.com/blackstart-labs/trestle/blob/main/AGENTS.md) |

## 🛠️ Essential Operator Commands

When operating a self-hosted Trestle instance:

```bash
# Run pending PostgreSQL migrations
./trestle migrate

# Initial operator setup & admin provisioning
./trestle bootstrap

# Provision a new user with a workspace role
./trestle adduser

# Reset a user's password via interactive prompt
./trestle resetpassword

# Deactivate or reactivate an account
./trestle disableuser
./trestle enableuser
```

## 💡 Contributing to the Wiki

Wiki pages can be edited by contributors. When adding new pages:
- Use standard Markdown formatting.
- Keep technical details grounded in actual code contracts.
- Link back to this `Home` page in headers or footers.