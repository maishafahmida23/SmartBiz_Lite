# SmartBiz Lite — Improvement Plan

> Generated: 2026-05-02  
> Status: Phase 5 (Priority 5) Complete, Phase 6 Planning in Progress  
> Confidence: 100% on Priority 5 (Technical debt resolved, build errors enabled)

---

## Priority 1 — Bugs & Broken Behavior

These are objectively wrong right now. Fix these first.

| # | Issue | File | Line(s) | Fix |
|---|-------|------|---------|-----|
| 1 | ~~Korean character (`여기`) embedded in Bengali translation string~~ | `src/context/language-context.tsx` | 246 | **DONE** |
| 2 | ~~Logout only navigates to `/` — never clears `localStorage`~~ | `src/components/layout/app-sidebar.tsx` | 129–134 | **DONE** |
| 3 | ~~Language preference always resets to English on page refresh~~ | `src/context/language-context.tsx` | 258–259 | **DONE** |
| 4 | ~~Cash flow page injects 3 hardcoded fake expenses~~ | `src/app/(dashboard)/cashflow/page.tsx` | 26–50 | **DONE** |
| 5 | ~~Inventory delete uses Sheets `.clear()` — wipes values but leaves blank rows~~ | `src/lib/sheets.ts` | 146–149 | **DONE** |
| 6 | ~~Settings page: email field has an `onChange` handler~~ | `src/app/(dashboard)/settings/page.tsx` | 67 | **DONE** |

---

## Priority 2 — Security Gaps

| # | Issue | File | Line(s) | Fix |
|---|-------|------|---------|-----|
| 7 | ~~No route protection — dashboard pages load with no auth check (anyone can navigate directly to `/dashboard`)~~ | `src/app/(dashboard)/layout.tsx` | whole file | **DONE** |
| 8 | ~~Admin credentials hardcoded in source (`admin@gmail.com` / `admin`)~~ | `src/app/page.tsx` | 58–60 | **DONE** |
| 9 | ~~Passwords stored in plaintext in the Google Sheets `credentials` tab~~ | `src/lib/sheets.ts` | 293–354 | **DONE** |
| 10 | ~~No password strength enforcement on the Settings page~~ | `src/app/(dashboard)/settings/page.tsx` | form | **DONE** |

---

## Priority 3 — UX & Polish

| # | Issue | File | Fix |
|---|-------|------|-----|
| 11 | ~~No confirmation before deleting an inventory item — destructive with no undo~~ | `src/app/(dashboard)/inventory/page.tsx` | `handleDelete` | **DONE** |
| 12 | ~~AI Agent is stateless — model has no memory of previous messages~~ | `src/ai/flows/business-agent.ts` | prompt | **DONE** |
| 13 | ~~Chat history cleared on page refresh~~ | `src/app/(dashboard)/agent/page.tsx` | state | **DONE** |
| 14 | ~~Notification bell in header is a placeholder~~ | `src/components/layout/header.tsx` | icon | **DONE** |
| 15 | ~~Reports page has no way to save/share the AI summary~~ | `src/app/(dashboard)/reports/page.tsx` | result view | **DONE** |
| 16 | ~~Several pages have hardcoded English strings instead of using the `useLanguage` hook~~ | `inventory/page.tsx`, `settings/page.tsx`, `search/page.tsx` | multiple | **DONE** |
| 17 | ~~Breadcrumb page titles are hardcoded in a switch statement in `header.tsx`~~ | `src/components/layout/header.tsx` | 36–59 | **DONE** |
| 18 | ~~Error states (alerts) have no "Retry" action~~ | all dashboard pages | error handling | **DONE** |
| 19 | ~~Inventory form allows selling price to be lower than cost price with no warning~~ | `src/app/(dashboard)/inventory/page.tsx` | zod schema | **DONE** |

---

## Priority 4 — Performance

| # | Issue | File | Fix |
|---|-------|------|-----|
| 20 | ~~No data caching — every page visit is a cold Google Sheets API call~~ | `src/lib/sheets.ts` | **DONE** |
| 21 | ~~AI calls re-run from scratch on every button click — no result caching~~ | `forecast/page.tsx`, `reports/page.tsx` | **DONE** |
| 22 | ~~Business agent re-fetches all business data on every single message~~ | `src/app/(dashboard)/agent/page.tsx` | **DONE** |
| 23 | ~~No pagination — full dataset loaded at once~~ | `src/app/(dashboard)/inventory/page.tsx` | **DONE** |

---

## Priority 5 — Code Quality / Tech Debt

| # | Issue | File | Fix |
|---|-------|------|-----|
| 24 | ~~`next.config.js` suppresses build errors — masks real bugs~~ | `next.config.js` | **DONE** |
| 25 | ~~`customerDataSchema` nullability issues in agent~~ | `src/lib/schemas.ts` | **DONE** |
| 26 | ~~Inventory item IDs use `Date.now()` (collision-prone)~~ | `src/lib/sheets.ts` | **DONE** |
| 27 | ~~Sheet configuration scattered throughout `sheets.ts`~~ | `src/lib/sheets.ts` | **DONE** |
| 28 | ~~React 19 RC stability check~~ | `package.json` | **DONE** |

---

## Phase 2 — Advanced AI & Integrations

These are the next-level features to make SmartBiz Lite truly premium.

| # | Feature | Description |
|---|---------|-------------|
| 29 | Invoice & Receipt AI Automation | Auto-scan and extract data from uploaded invoices/receipts using AI to automate record-keeping |
| 30 | WhatsApp / Messenger Integration | Send automated reports, low-stock alerts, and receipt summaries via WhatsApp or Messenger |
| 31 | SME Credit Risk & Loan Readiness Score | AI-driven scoring model based on cash flow health and inventory turnover to help SMEs prepare for bank loans |
| 32 | Download PDF, Excel option | Add export buttons across all reports and inventory tables for physical record keeping |
| 33 | More animated UI | Implement advanced Framer Motion transitions and micro-interactions for a premium, high-end feel |

---

## Out of Scope

- Replacing Google Sheets with a real database — intentional architecture choice for SME accessibility
- Full OAuth2/JWT session auth — overkill for this internal tool use case
- `.env` secret rotation — handled separately by the developer outside this codebase

---

## New Page: `/expenses`

Required to resolve Priority 1 item #4. Spec:

**Google Sheet tab:** `Expenses`  
**Columns:** `id | date | amount | category | description | status`  
**Status values:** `completed | scheduled`

**`sheets.ts` functions to add:**
- `getExpenses(): Promise<Expense[]>`
- `addExpense(data): Promise<void>`
- `deleteExpense(id): Promise<void>`

**Page (`src/app/(dashboard)/expenses/page.tsx`):**
- Table of all expenses (mirrors inventory page layout)
- Add expense dialog (date, amount, category, description, status)
- Delete with confirmation dialog
- Sidebar link added to `app-sidebar.tsx`

**Cash flow integration:**
- `cashflow/page.tsx` calls both `getSales()` and `getExpenses()` in parallel
- Remove `transformSalesToPayments` mock expense injection (lines 26–50)
- Build payments array from real income + real expenses

---

## Development Order

1. **Priority 1** (6 items + new `/expenses` page) — **COMPLETED** ✅
2. **Priority 2** (4 items) — **COMPLETED** ✅
3. **Priority 3** (9 items) — **COMPLETED** ✅
4. **Priority 4** (4 items) — **COMPLETED** ✅
5. **Priority 5** (5 items) — **COMPLETED** ✅
6. **Phase 2** (5 advanced features) — scaling & automation

**Total: 33 improvements + 1 new feature page**
