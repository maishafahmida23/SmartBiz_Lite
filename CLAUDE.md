# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm run dev          # Start Next.js dev server (http://localhost:3000)
npm run build        # Production build
npm run lint         # ESLint
npm run typecheck    # TypeScript check (tsc --noEmit)
npm run genkit:dev   # Start Genkit local dev UI
npm run genkit:watch # Genkit in watch mode
```

TypeScript errors and ESLint warnings are intentionally ignored during `next build` (configured in `next.config.js`). Always run `typecheck` and `lint` manually.

## Architecture

**SmartBiz Lite** is an AI-powered business intelligence dashboard for Bangladeshi SMEs. It uses Google Sheets as its database, Genkit + Gemini 2.5 Flash for AI features, and supports bilingual UI (English & Bengali).

### Data Layer: Google Sheets as Database

All persistent data lives in a Google Sheets spreadsheet. `src/lib/sheets.ts` is the data access layer — it wraps the Google Sheets API v4 with functions for each entity (`getInventory`, `getSales`, `getCustomers`, `getPendingPayments`, `getCredentials`, etc.). Authentication uses a Google service account (JWT). Required env vars:

```
GEMINI_API_KEY
GOOGLE_SHEET_ID
GOOGLE_SERVICE_ACCOUNT_EMAIL
GOOGLE_PRIVATE_KEY
```

Sheet tabs: `Inventory`, `Customers`, `Sales`, `pendingPayments`, `credentials`.

### AI Layer: Genkit Flows

All AI logic lives in `src/ai/flows/`. Each file exports a Genkit flow marked `'use server'` that calls Gemini 2.5 Flash (`googleai/gemini-2.5-flash`). Flows receive business data, construct prompts framed for Bangladeshi SMEs, and return structured Zod-validated output. The six flows are:

- `sales-forecasting.ts` — 30-day product forecasts with confidence/trend
- `business-agent.ts` — conversational Q&A chatbot (responds in Bengali)
- `customer-segmentation.ts` — classifies customers into high-value/regular/at-risk/lost
- `inventory-recommendations.ts` — reorder alerts and stock optimization
- `cash-flow-tracking.ts` — 30-day cash projections
- `automated-reports.ts` — full weekly/monthly reports in Bengali

Zod schemas for all flow inputs and outputs are in `src/lib/schemas.ts`.

### Routing

Next.js 15 App Router. The `(dashboard)` route group wraps all authenticated pages with a shared layout (`src/app/(dashboard)/layout.tsx`) that includes the sidebar and header. The root `src/app/page.tsx` is the login page.

| Route | Page |
|---|---|
| `/` | Login |
| `/dashboard` | KPI overview |
| `/forecast` | Sales forecasting |
| `/inventory` | Inventory CRUD |
| `/customers` | Customer segmentation |
| `/cashflow` | Cash flow analysis |
| `/reports` | Report generation |
| `/agent` | AI chatbot |
| `/search` | Global search |
| `/settings` | Password management |

### Authentication

Minimal session-based auth: user email is stored in `localStorage` as `userEmail`. Credentials are stored in the Google Sheets `credentials` tab. There is a hardcoded admin account (`admin@gmail.com` / `admin`) that bypasses the sheet lookup. No JWTs or session cookies — all auth checks are client-side.

### Internationalization

`src/context/language-context.tsx` provides an `useLanguage()` hook used throughout the app. It supports English (`en`) and Bengali (`bn`), with a translations object, `formatCurrency()` (formats as Taka ৳), `formatNumber()`, and `toBengaliNumber()` for digit conversion. The language toggle is in the header component.

### UI Components

All UI primitives are ShadCN components in `src/components/ui/`. Domain-specific components live in `src/components/dashboard/` (stat cards, charts, tables) and `src/components/layout/` (sidebar, header). Charts use Recharts via the `chart.tsx` ShadCN wrapper.

### Path Aliases

`@/*` maps to `./src/*` (configured in `tsconfig.json`).
