# HCA Admin

Staff administration system for a multi-location Hapkido studio.

The app is intended to manage students, families, attendance, curriculum, gradings, memberships, payments, onboarding, waivers, email, and printable letters.

**This repository currently contains the professional development plan, not the application source.** Implementation starts after the plan is confirmed.

## Documents

| Document | What it is |
| --- | --- |
| [docs/DEVELOPMENT_PLAN.md](docs/DEVELOPMENT_PLAN.md) | Product principles, architecture, module specs, phased delivery, risks |
| [docs/STAKEHOLDER_QUESTIONS.md](docs/STAKEHOLDER_QUESTIONS.md) | Kickoff questions that still need studio answers |
| [docs/DATA_MODEL.md](docs/DATA_MODEL.md) | Draft Postgres schema for the modules above |

## Intended stack

- Next.js + TypeScript
- Tailwind CSS + shadcn/ui
- Supabase (Postgres, Auth, Storage)
- Vercel
- Resend for email
- React PDF (Puppeteer only if print fidelity requires it)
- React Hook Form + Zod
- Manual payment ledger first; Stripe or direct debit later
- PostHog / Sentry after the operational core is live

## Recommended first build

Ship Phases 0–5 from the development plan before bulk email and letter templates:

0. Foundation (auth, roles, locations)
1. Students, families, membership status
2. Curriculum templates and printable sheets
3. Class timetable and tablet check-in
4. Grading events and belt promotion
5. Manual payments, dashboard tasks, inactivity/overdue alerts

Digital enrolment, waivers, email, and letters follow as Phases 6–7.

## How to read this as a studio owner

1. Read the purpose and principles in the development plan.
2. Answer the stakeholder questions. “Not decided yet” is fine.
3. Confirm whether the first live version is the short MVP (Phases 0–5) or the full communications suite.
4. Supply belt lists, timetable, membership products, logo, and waiver wording.

## How to read this as an engineer

The important constraints are already decided in the brief:

- Staff app, not a parent social product
- Hybrid paper curriculum, digital administration
- Families as the billing unit
- Grading in two organisation-wide sessions
- Kiosk check-in at reception
- Payments are a ledger until a provider is chosen

Do not start payment-gateway work, a mobile app, or live digital technique tick-off in v1.
