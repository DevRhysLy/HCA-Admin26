# HCA Admin

Staff administration system for **Hapkido College of Australia (KYK Martial Arts)** — Croydon (HQ), Ermington, and Belrose.

The first live version is a desktop staff app plus a reception tablet for check-in. It covers students, families, profile photos, printable curriculum, guest-aware attendance, monthly and private grading, and a manual payment ledger.

Parents do not get logins. Digital enrolment, trial waivers, bulk email, letters, and the kanban board come after the studio has run a real Saturday grading on the app.

**This repository currently holds the development plan, not application source.**

## Documents

| Document | What it is |
| --- | --- |
| [docs/DEVELOPMENT_PLAN.md](docs/DEVELOPMENT_PLAN.md) | Confirmed product rules, architecture, screens, phases |
| [docs/STAKEHOLDER_QUESTIONS.md](docs/STAKEHOLDER_QUESTIONS.md) | Kickoff questions and HCA answers |
| [docs/DATA_MODEL.md](docs/DATA_MODEL.md) | Draft Postgres schema |

## Stack

- Next.js + TypeScript
- Tailwind CSS + shadcn/ui (Korean flag colours: white, red, blue, black)
- Supabase in `ap-southeast-2` (Postgres, Auth, Storage)
- Vercel
- Resend later, from `train@hapkidocollege.com.au`
- React PDF for curriculum sheets
- React Hook Form + Zod
- Manual payment ledger first; gateway later

## First live version

0. Foundation — auth, three dojangs, belt ladders and fees
1. Students, families, photos
2. Curriculum templates and printable sheets (photo required to issue)
3. Timetable, tablet name-search check-in, guest training, 14-day inactivity
4. Monthly Saturday grading + private grading at 2× fee
5. Manual payments and dashboard alerts

Timetable times still need to be entered in Settings before kiosk launch.

## Locked rules worth not rediscovering

- One program per student. Guest train at another **dojang**, never another program.
- Instructors all have full access to all locations.
- Skip curriculum status “In progress”. After a fail, keep the same sheet.
- After a pass, auto-issue and print the next sheet.
- Dan promotions are annual and must not auto-enrol into monthly grading.
- Photo/video consent is required to join.
- No offline mode, no phone-specific staff UI, no payment gateway in v1.
