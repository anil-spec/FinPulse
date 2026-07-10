# FinPulse

**AI-powered budget tracker** for students, young professionals, families, and small & medium business owners juggling daily expenses across cards, cash, and UPI.

> Log spends and income in seconds — AI auto-categorizes everything — and instantly see if you're on budget, before the money's already gone.

PRD source of truth: Notion doc **"FinPulse — PRD v1"** (linked in team Drive). This file mirrors that PRD for anyone working in the repo.

---

## Goal

Build a working MVP that lets students, young professionals, families, and SMB owners log expenses and income in seconds — across cards, cash, and UPI — with AI auto-categorization, and instantly see budget status against a monthly plan, instead of finding out only after the money's gone.

## Users

Students, young professionals (22–35), families, and small & medium business owners managing personal and/or business day-to-day finances across multiple payment methods. They use the product on their phone right after a purchase, or during a daily/weekly/monthly budget check-in at home or office.

## Top 3 Pains

1. Spend and income are scattered across cards, cash, and UPI, so no one has a single, real-time picture of their money.
2. Manual expense and income logging is high-friction, so tracking is abandoned within days.
3. Budget status is only visible after the money's already spent — never in the moment that matters, since budget allocation is never actually done.

## Scope

**Must-haves (v1):**
- Sign Up / Login (Supabase email + password auth)
- Add Transaction (expense or income): manual entry or AI-parsed from a typed note / pasted receipt / SMS line, auto-categorized, with confirm/edit before save
- Monthly budgets per category, with visual progress tracking (income vs. spend)
- Dashboard: total income, total spend, category breakdown, budget-vs-actual bars

**Chosen Should-have:**
- AI-generated one-line budget-pace insight/nudge on the dashboard (e.g. "You've used 40% of your Bills budget with 10 days left")

## Out of Scope (v1)

- Live bank/UPI account auto-sync (Plaid-style import)
- True multi-user, real-time shared household/business budgets (v1 = one login per family/business)
- Notifications/push alerts, recurring transactions, multi-currency, receipt image OCR (text-only for now)

## Core User Flows

**Flow 1 — Log a transaction**
User taps "Add" → picks Expense or Income → enters amount + date (default today) → types a note or pastes a receipt/SMS line → AI suggests a category → user confirms or overrides → saves → monthly totals recalculate.

**Flow 2 — Check budget status**
User opens Dashboard → sees total income vs. total spend for the month, a category breakdown chart, budget-vs-actual progress bars per category, and a one-line AI insight on pace.

**Flow 3 — Set/adjust a budget**
User opens Budgets → sets or edits a monthly limit per category → saves → dashboard bars update immediately.

## Data Model (Supabase Postgres)

### `transactions`
| Field | Type | Notes |
|---|---|---|
| id | uuid | PK |
| user_id | uuid | FK → auth.users, RLS scoped |
| type | enum | `expense` \| `income` |
| amount | numeric | |
| note | text | raw input (note/receipt/SMS text) |
| category | text | AI-suggested, user-confirmed |
| date | date | default today |
| created_at | timestamp | default now() |

### `budgets`
| Field | Type | Notes |
|---|---|---|
| id | uuid | PK |
| user_id | uuid | FK → auth.users, RLS scoped |
| category | text | |
| monthly_limit | numeric | |
| updated_at | timestamp | |

Both tables: Row-Level Security scoped to `auth.uid()`.

## Non-Functional Constraints

- Must run on mobile browsers (mobile-first, single-column layout)
- AI categorization round-trip must feel near-instant in the demo (<2–3 sec) — use `gpt-4o-mini` for latency/cost
- OpenAI API key never exposed client-side — all AI calls routed through a Supabase Edge Function
- No bank credentials or account linking — all financial data stays within Supabase, entered by the user
- Must survive a live demo with no debugging time: prioritize the must-have flow working twice in a row over any extra polish

---

## Tech Stack

- **Frontend:** Bolt.new (React + Tailwind CSS)
- **Backend:** Supabase (Auth + Postgres + Edge Functions, RLS on all tables)
- **AI:** OpenAI API (`gpt-4o-mini`) for transaction categorization + dashboard insight generation

## Build Plan

1. **Scaffold in Bolt** — paste the starting prompt (see `/docs/starting-prompt.md` or Step 7.3 of the playbook), let Bolt generate all 5 screens and wire up Supabase.
2. **Set up Supabase** — create `transactions` and `budgets` tables, enable RLS scoped to `auth.uid()`, enable email/password auth.
3. **Wire up Add Transaction (manual path first)** — get manual entry saving to `transactions` and showing in history before touching AI.
4. **Add the AI categorization Edge Function** — call OpenAI with the categorization system prompt on submit; pre-fill suggested category, let user confirm/override.
5. **Build the Dashboard** — query monthly totals (income, spend, per-category), render budget-vs-actual bars, add a second AI call for the one-line insight.
6. **Build Budgets screen** — form to set/edit `monthly_limit` per category, upserting so each category has one active row.
7. **Run the test scenario end-to-end** — twice in a row, fixing only what breaks the must-have flow.
8. **Rehearse the demo** — problem → what you built → live walkthrough → close with next steps.

## Roadmap (Post-MVP)

- Live bank/UPI auto-sync
- True multi-user shared household/business budgets
- Proactive AI alerts before users overspend

---

*Last updated to reflect the finalized FinPulse one-liner and MoSCoW scope.*
