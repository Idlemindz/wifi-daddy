# Wifi Daddy

A Uganda-focused MikroTik Hotspot Billing & ISP Management Platform.

## Overview

pnpm workspace monorepo using TypeScript. Each package manages its own dependencies.

## Application

**Wifi Daddy** is a professional admin dashboard for Ugandan WiFi operators to:
- Manage MikroTik routers (add, test connections, monitor status)
- Manage hotspot users (captive portal / voucher-based) — with email, search, pending status
- Manage PPPoE subscribers (monthly broadband) — with full name, billing cycle day, next billing date
- Generate and track vouchers by plan
- Sell internet plans (hotspot + PPPoE)
- Record transactions (MTN MoMo, Airtel Money, Cash, PesaPal, Flutterwave) — with search, auto-completed status
- Monitor live sessions — with type (hotspot/pppoe), status (active/disconnected), search
- Track revenue (UGX currency)
- Manage deployment locations (with country field)
- **Captive Portal + Mobile Money Payments**: Customer-facing portal (`/portal?uid={userId}` or `/portal?rid={routerId}`) where customers browse hotspot plans and pay via MTN MoMo or Airtel Money to the operator's registered numbers. Operator manages incoming payments in the "Portal Payments" admin page with Activate/Reject controls.

## Demo Credentials
- Email: `demo@wifidaddy.ug`
- Password: `demo1234`

## Stack

- **Monorepo tool**: pnpm workspaces
- **Node.js version**: 24
- **Package manager**: pnpm
- **TypeScript version**: 5.9
- **Frontend**: React + Vite (artifacts/wifi-daddy)
- **API framework**: Express 5 (artifacts/api-server)
- **Database**: PostgreSQL + Drizzle ORM
- **Auth**: Custom JWT (HS256), token stored as `wifidaddy_token` in localStorage
- **Validation**: Zod (`zod/v4`), `drizzle-zod`
- **API codegen**: Orval (from OpenAPI spec in lib/api-spec/openapi.yaml)
- **Build**: esbuild (CJS bundle)
- **UI**: Tailwind v4 + shadcn/ui, dark mode, amber/orange primary, teal secondary

## DB Schema (9 tables)

- `users` — operator accounts (email, passwordHash, businessName, role, phone)
- `routers` — MikroTik router configs (ip, port, username, status)
- `hotspot_users` — captive portal users (email, planId optional, routerId optional, status: active/expired/suspended/pending)
- `pppoe_users` — PPPoE subscribers (fullName, billingCycleDay, planId optional, routerId optional, status: active/expired/suspended/terminated)
- `plans` — internet plans (hotspot/pppoe, priceUgx, durationHours, dataLimitMb)
- `sessions` — connection sessions (connectedAt, disconnectedAt)
- `vouchers` — prepaid vouchers (code, status: unused/active/used/expired/depleted)
- `transactions` — payment records (amount, paymentMethod, status: pending/completed/failed/refunded)
- `locations` — deployment sites (city, country, latitude, longitude)

## Key Files

- `lib/api-spec/openapi.yaml` — Full API contract (source of truth for codegen)
- `lib/db/src/schema/` — Drizzle DB schema (9 tables)
- `artifacts/api-server/src/routes/` — Express routes
- `artifacts/wifi-daddy/src/App.tsx` — React router
- `artifacts/wifi-daddy/src/pages/` — All page components (10+ pages)
- `artifacts/wifi-daddy/src/contexts/auth-context.tsx` — Auth state
- `lib/api-client-react/` — Generated React Query hooks + custom-fetch
- `lib/api-zod/src/index.ts` — Zod schemas (exports only from ./generated/api)

## Key Commands

- `pnpm run typecheck` — full typecheck across all packages (must be 0 errors)
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from OpenAPI spec (after running, fix lib/api-zod/src/index.ts to only export from ./generated/api)
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- `pnpm --filter @workspace/api-server run dev` — run API server locally

## Important Notes

- After running codegen, `lib/api-zod/src/index.ts` may need manual fix: only export from `./generated/api` (no `./generated/api.schemas`)
- All monetary values are in UGX (Ugandan Shillings)
- Sessions endpoint computes `status` (active/disconnected) and `type` (hardcoded "hotspot") dynamically from the DB row
- Transactions default to `completed` status when manually recorded (cash payments)
- PPPoE users get `nextBillingDate` computed from `billingCycleDay` and `balanceUgx` always returns 0 (billing integration TODO)
