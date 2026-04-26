# Workspace

## Overview

pnpm workspace monorepo using TypeScript. Each package manages its own dependencies.

## Stack

- **Monorepo tool**: pnpm workspaces
- **Node.js version**: 24
- **Package manager**: pnpm
- **TypeScript version**: 5.9
- **API framework**: Express 5
- **Database**: PostgreSQL + Drizzle ORM
- **Validation**: Zod (`zod/v4`), `drizzle-zod`
- **API codegen**: Orval (from OpenAPI spec)
- **Build**: esbuild (CJS bundle)

## Key Commands

- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- `pnpm --filter @workspace/api-server run dev` — run API server locally

## Artifacts

- **elearning-site** (`/`) — marketing + lead-capture website for an e-learning consultancy ("Lumen Learning"). Visitors learn about services and submit a detailed business inquiry.
- **api-server** (`/api`) — Express API. Routes: `/api/healthz`, `POST /api/inquiries`, `GET /api/inquiries`, `GET /api/inquiries/stats`.

## Database Schema

- `inquiries` — submitted business inquiries (contact info, company details, services of interest, goals, etc.).

See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details.
