# PG Rental Management SaaS

A multi-tenant Paying Guest (PG), hostel, and co-living rental management SaaS platform.

## Technology Stack

- **Frontend:** React + Vite + TypeScript + Tailwind CSS (`apps/web`)
- **Backend:** Cloudflare Workers + Hono + TypeScript (`apps/api`)
- **Database:** Cloudflare D1 + Drizzle ORM (`database/`, `apps/api/drizzle/`)
- **Storage:** Cloudflare R2
- **Validation:** Zod (`packages/shared`)
- **Payments:** UPI QR integration
- **Notifications:** Official Meta WhatsApp Cloud API

## Repository Layout

- `apps/web` — React + Vite frontend application
- `apps/api` — Cloudflare Workers + Hono backend API
- `packages/shared` — Shared types, Zod schemas, enums, constants, and utilities
- `database` — Migrations, seeds, schema definitions, and test factories
- `tests` — Unit, integration, E2E, security, tenant-isolation, and payment test suites
- `infrastructure` — Cloudflare environment configs and GitHub Actions workflows
- `scripts` — PowerShell helper scripts for setup, local dev, migrations, seeding, and deployment
- `docs` — Product, architecture, database, API, security, and roadmap documentation
- `.github` — Repository templates and contribution workflows
