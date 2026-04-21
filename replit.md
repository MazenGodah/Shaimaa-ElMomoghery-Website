# Workspace

## Overview

pnpm workspace monorepo using TypeScript. Each package manages its own dependencies.

## Current App

- **Shaimaa El Moghery Atelier** (`artifacts/shaimaa-atelier`) is the main web artifact at `/`.
- It is a luxury Arabic RTL atelier ecommerce experience for `Shaimaa El Moghery / شيماء المغيري`.
- The app includes home, auth, product categories, product details, cart, checkout, order success, location/contact, account/order history, and admin dashboard flows.
- The source also includes Windows-friendly project support files: `.env.example`, `README.md`, and Prisma schema/seed files under `prisma/`.

## Stack

- **Monorepo tool**: pnpm workspaces
- **Node.js version**: 24
- **Package manager**: pnpm
- **TypeScript version**: 5.9
- **API framework**: Express 5
- **Database**: PostgreSQL + Drizzle ORM for shared API; SQLite Prisma schema included for the atelier app's Windows-ready local setup
- **Validation**: Zod (`zod/v4`), `drizzle-zod`
- **API codegen**: Orval (from OpenAPI spec)
- **Build**: esbuild (CJS bundle), Vite artifact build
- **Security overrides**: Workspace-level pnpm overrides pin `lodash@4.18.0`, `path-to-regexp@8.4.0`, `picomatch@2.3.2`, and `picomatch@4.0.4`.

## Key Commands

- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- `pnpm --filter @workspace/api-server run dev` — run API server locally
- `pnpm --filter @workspace/shaimaa-atelier run dev` — run the Shaimaa atelier web app locally inside the workspace

See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details.
