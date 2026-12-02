# PG Rental Management SaaS

A production-ready multi-tenant SaaS platform for Paying Guest (PG), hostel, and co-living operators to manage properties, rooms, beds, tenant onboarding & KYC, monthly rent billing, UPI QR payments, maintenance complaints, and automated Meta WhatsApp Cloud API notifications.

## Technology Stack

- **Frontend:** React + Vite + TypeScript + Tailwind CSS (`apps/web`)
- **Backend:** Cloudflare Workers + Hono + TypeScript (`apps/api`)
- **Database:** Cloudflare D1 + Drizzle ORM (`database/`)
- **Storage:** Cloudflare R2 (KYC documents, receipts, property media)
- **Validation:** Zod (`packages/shared`)
- **Payments:** UPI QR integration
- **Notifications:** Official Meta WhatsApp Cloud API

## Repository Structure

```text
.
├── apps/
│   ├── web/                # React + Vite + TypeScript + Tailwind CSS frontend
│   └── api/                # Cloudflare Workers + Hono + TypeScript backend
├── packages/
│   └── shared/             # Shared Zod schemas, TypeScript types, constants & utilities
├── database/
│   ├── config/             # Drizzle ORM & Cloudflare D1 configuration
│   ├── schema/             # Drizzle table definitions & relations
│   ├── migrations/         # Cloudflare D1 SQL migrations
│   └── seeds/              # Development & staging seed scripts
├── docs/                   # Architecture, API, database, and integration documentation
├── scripts/                # Setup, database, and deployment helper scripts
├── tests/                  # Unit, integration, E2E tests and fixtures
├── .env.example            # Example environment variables (no real secrets)
├── .gitignore              # Git ignore rules
└── README.md               # Project overview
```

## Getting Started

1. Copy `.env.example` to `.env` (and `.dev.vars` for local Cloudflare Workers development) and fill in your credentials.
2. Refer to `docs/` for architecture, database setup, UPI QR configuration, and Meta WhatsApp Cloud API webhook setup.
3. Application code will be implemented in subsequent feature branches.
