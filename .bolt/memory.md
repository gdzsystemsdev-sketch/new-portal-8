# Project memory

## Product intent & audience

- "Mini Cookies" Agency Admin Portal — internal admin dashboard for a talent/creator agency; not public-facing.
- All 9 Admin sections complete: Dashboard, Statistics, Payouts, Schedule, Staff, Onboarding, Competitions, Library, Tasks.
- Model Portal now scaffolded in `Model` mode: 9 placeholder routes (`/model/onboarding`, `/streaming`, `/off-platform`, `/subscriptions`, `/statistics`, `/credentials`, `/competitions`, `/library`, `/settings`) each rendering title, subtitle, and a clean "Ready to build" empty card — no fake data. Each page to be built out one by one.
- Model drawer includes a "Viewing as" creator selector pill (from `/dashboard` roster, defaults to Guest empty state) plus a `Meetings` entry opening the persistent slide-over from any Model page.
- Strictly no fabricated data — all states start zero/empty until real entries/uploads/CSVs occur; derived figures come from real data, never hardcoded.

## Brand personality & voice

- Minimalist, modern dark-mode SaaS aesthetic; crisp and understated rather than decorative.
- Wordmark "Mini Cookies." with the trailing period accented in pink.

## Visual design & UX direction

- Palette: pure black (#000000) canvas; elevated cards #0A0A0A / #111111 with thin subtle borders; deep pink (#FF1493) accent for active states, primary actions, highlights, pills, progress bars; white primary text; muted gray (#888888) secondary labels.
- Box-based card layout, generous spacing, rounded corners; uppercase small labels for KPI/table headers.
- Top header: left — Menu toggle (hamburger + "Menu" label) beside brand wordmark; right — `Admin`/`Model` role switcher pill (active = pink) + Logout. Switcher smoothly navigates between `/dashboard` and `/model/onboarding`.
- Left slide-out drawer: same shell in both modes; model mode swaps contents for creator selector + model page list; X close, backdrop click-to-close, smooth slide animation, pink active highlight, page icons.
- Established Admin page pattern (reuse): header with pink primary action + secondary config action → filter bar card → KPI box row → main breakdown/ledger cards → detail drawer/modal editor.
- Tasks page pattern: header → create modal → creator pills + status tabs → 3 KPIs → board/list cards with badges, priority, due date, status selector, expandable checklist, edit/delete.
- Meetings slide-over opens from drawer in either mode; Upcoming/Completed lists with status toggle + delete.
- Modal pattern reused across configurators/importers/booking: clean dark modal, immediate label updates on save, drag-and-drop multi-CSV + manual entry side by side; per-row delete + CSV export in ledger.
- Platform rosters: Streaming = Stripchat, Chaturbate, MyFreeCams + 2 optional; Off-Platform = WhatsApp, Telegram, Snapchat + 2 optional; Subscription = OnlyFans, Fansly + 2 optional; optional names sync from Statistics config.

## Decisions, constraints & rationale

- Stack: Vite + React, Tailwind classes, lucide-react icons, `@/` path alias (per `.bolt/prompt` global instructions).
- React Router; Admin pages each in `src/pages/`; Model pages in their own files with a shared placeholder shell and a model pages registry. `/` → `/dashboard`; mode gating: Model mode redirects non-model routes to model onboarding and vice versa (keeps Admin URLs unreachable in Model mode and vice versa).
- Dashboard (`Dashboard.tsx`) is locked — do not alter; its creator roster (Sara, Amy) drives model pills/filters/assignments/leaderboards across pages, Tasks assignee picker, Meetings participants, and the Model drawer creator selector.
- Never modify completed Admin pages when building new ones — Model Portal built entirely via new files + drawer/router updates.
- Role switcher and creator preview pill are interface-level only (no auth); role gating is route-based navigation, not access control.
- Tasks, meetings, and existing data persist in Supabase (dedicated tables via migrations): statistics entries, platform names, CSV audit files, payouts, shifts, staff, onboarding, competitions, library resources; all computed figures come from DB records, never hardcoded.
- Competitions progress table: added missing `created_at` timestamp column via migration.
- Optional platform names are admin-editable and persist; saved labels propagate to filters, breakdowns, forms, staff platform pickers.
- Agency split percentage is editable; splits calculated at entry/CSV ingest; Payouts derives Net Payout from Statistics; competitions apply a uniform split badge.
- Payout statuses default to "Funds Processing"; payment cards show "No payment details saved yet" until configured.
- Onboarding "Approve & Activate on Roster" adds the applicant to the Dashboard roster as Active at 100% via callback.

## Open questions & assumptions

- Logout is a placeholder; no authentication flow — role switcher and creator preview pill are UI-only, not auth-backed.
- All 9 Model pages are empty placeholders awaiting build direction one by one; Model statistics/payout visibility scope (what a model may see vs admin data) is undefined.
- Creator selector only lists Dashboard roster names; no per-model data segregation yet.
- Payment proof verification is manual; no automated payout processing.
- Shift status lifecycle beyond Scheduled/Completed/Missed is undefined; coverage-gap heuristics may need refinement.
- Competition reward fulfillment is manual; no vendor integration.
- Onboarding verification file uploads are checklist toggles only; actual file storage/verification workflow undefined.
- Library file size limit (10 MB) and preview/download behavior for non-PDF files may need user confirmation.
- Watch: transient browser error re: missing Supabase address seen once at startup (config verified present).