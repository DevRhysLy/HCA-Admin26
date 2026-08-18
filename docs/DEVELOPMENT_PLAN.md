# Hapkido Studio Administration App

**Development Plan**  
**Document status:** Draft for review  
**Audience:** Studio owners, instructors, and the delivery team  
**Stack:** Next.js, TypeScript, Tailwind CSS, shadcn/ui, Supabase, Vercel, Resend

---

## 1. Purpose

Build a **staff-operated, multi-location web application** for a Hapkido studio. The system is the operational backbone for student records, family billing, curriculum, attendance, grading, memberships, onboarding, waivers, and communications.

This is not a consumer social app. Parents and students do not get a general login in the first release. They interact only through:

- a **public digital enrolment form**
- a **reception tablet check-in screen**
- **emails and printable letters** sent by staff

Everything else lives behind staff authentication.

---

## 2. Product principles

These rules will keep the build honest.

1. **Paper still wins in class.** Curriculum is digital for administration and printable for the mat. Instructors will not be asked to tap techniques on a phone mid-class.
2. **Families are the billing unit. Students are the training unit.** One parent can have three children in three programs. Design around that from day one.
3. **Staff time is the scarce resource.** Reception should complete common jobs in under 30 seconds: find a student, take a payment note, issue a sheet, check someone in.
4. **Locations share curriculum, not day-to-day operations.** Technique sheets are standard. Attendance, class lists, and reception workflows are per dojang.
5. **Sensitive data is medical and about children.** Treat health declarations, exclusions, photos of minors, and guardian details as restricted records, not ordinary profile fields.
6. **Manual first, automate second.** Membership payments start as a ledger staff already understand. Stripe or direct debit comes after the studio is actually using the app.
7. **Do not block grading on perfect data.** Staff must be able to add, remove, and override students on a grading list. Auto-enrolment is a helper, not a gate.

---

## 3. What this plan assumes

The brief is strong on modules and weak on operating details. The plan proceeds on the assumptions below so work can start. Each assumption is tagged so it can be changed without rewriting the whole design.

| ID | Assumption | Why it is reasonable |
| --- | --- | --- |
| A1 | Single organisation, multiple dojangs. Not a multi-tenant SaaS in v1. | This is an internal studio tool. |
| A2 | Staff-only app plus two public surfaces: `/apply` and `/kiosk`. | Matches “staff-only” plus enrolment and tablet check-in. |
| A3 | No parent portal, student portal, or mobile app in MVP. | Out of scope until admin workflows are stable. |
| A4 | Belt ranks, membership products, and class timetable are configurable by staff, not hardcoded. | Studios change these. |
| A5 | A student belongs to one primary program and one primary dojang. They may guest-train elsewhere with a staff override. | Keeps reporting clean. |
| A6 | Eligibility for grading = curriculum status `Ready for grading` and membership not `Cancelled`. Payment can be outstanding and still appear on the list. | Matches “review payment status” as a separate step. |
| A7 | Grading events are organisation-wide sessions, split into Junior (Little Tigers + Children) and Senior (Youth + Adults). Candidates from all dojangs appear in one table. | Matches the brief. |
| A8 | Attendance check-in is against a **scheduled class occurrence** (location + program + date/time), not a free-floating “I trained today” button. | Otherwise 14-day inactivity and class counts become guesswork. |
| A9 | Medical and exclusion answers are stored, visible to authorised staff, and included on waiver PDFs. They are not printed on the standard curriculum sheet. | Curriculum sheets get handled on the floor. |
| A10 | Profile photo is required before curriculum can be issued, as stated. Enrolment can still be approved without a photo. | Matches the onboarding workflow. |
| A11 | MVP payments are a staff ledger: amount, method, period, paid/unpaid/overdue. No payment-gateway charges in phase 1. | Explicit in the brief. |
| A12 | Email is one-way from the studio. No inbound helpdesk in MVP. | Keep Resend as a sending tool, not a mailbox. |
| A13 | Letter templates are studio-branded PDFs that can be downloaded, printed, or attached to email. Merge fields pull live student/family data. | Covers physical and digital send. |
| A14 | English UI. Dates, currency, and timezone configured per organisation (likely Australia). | “Organisation” spelling and direct debit are typical of AU studios. |
| A15 | Existing paper/spreadsheet records will be migrated later. v1 can start clean or with a CSV import of students. | Migration is its own project. |

If any of these are wrong, they should be corrected before schema work is locked.

---

## 4. Recommended architecture

```text
                    ┌──────────────────────────────┐
                    │          Vercel              │
                    │  Next.js App Router + TS     │
                    │  Tailwind + shadcn/ui        │
                    └──────────────┬───────────────┘
                                   │
           ┌───────────────────────┼───────────────────────┐
           │                       │                       │
           ▼                       ▼                       ▼
   Public routes            Staff app                 Kiosk route
   /apply                   /app/*                    /kiosk
   waiver signing           RLS via staff session     device token
           │                       │                       │
           └───────────────────────┼───────────────────────┘
                                   │
                                   ▼
                          Supabase project
              ┌────────────┬────────────┬────────────┐
              │  Postgres  │    Auth    │  Storage   │
              │  + RLS     │  (staff)   │ photos,    │
              │            │            │ PDFs       │
              └────────────┴────────────┴────────────┘
                                   │
                    ┌──────────────┼──────────────┐
                    ▼              ▼              ▼
                 Resend      React PDF /      Later:
                 emails      Puppeteer        Stripe,
                                              PostHog,
                                              Sentry
```

### 4.1 Why this stack is the right call

- **Next.js** gives one codebase for staff UI, public enrolment, kiosk, and PDF/email rendering.
- **Supabase** covers auth, Postgres, file storage, and row-level security without standing up a custom backend on day one.
- **Vercel** is the least-friction host for this stack.
- **React Hook Form + Zod** belong on enrolment, waivers, and staff record forms. Those screens are long and must not save half-valid medical data.
- **Resend** is enough for transactional and bulk studio email. Do not introduce a CRM until templates and audiences work.
- **Payments stay TBD.** Building Stripe now would delay the modules the studio cannot operate without.

### 4.2 Application surfaces

| Surface | Who | Auth | Purpose |
| --- | --- | --- | --- |
| Staff app | Owners, admins, instructors, reception | Supabase Auth (email/password or magic link) | All administration |
| Enrolment | Prospective student or parent | None. Rate-limited public form | Digital signup + waiver |
| Kiosk | Students at reception | Location device PIN / paired tablet | Self check-in only |
| Print/PDF | Staff | Staff session | Curriculum sheets, waivers, letters |

The kiosk must not expose student medical data, billing, or the staff dashboard. Search should be constrained (name + photo + program) and should not allow browsing the full database.

### 4.3 Authorisation model

Role-based access, assigned per staff user. A user may be limited to one or more dojangs.

| Role | Typical access |
| --- | --- |
| Owner | Everything, including staff accounts, locations, billing config |
| Admin | Students, families, curriculum, grading, payments, emails, letters, applications |
| Instructor | Students (limited), attendance, curriculum progress, grading results. No bulk email, no payment edits unless granted |
| Reception | Check-in support, student lookup, take payment notes, issue/print sheets, process applications |
| Kiosk device | Check-in only |

Row Level Security in Postgres is mandatory. Application checks are not enough once kiosk and public forms exist.

Health fields, exclusion answers, waiver PDFs, and payment records should have a tighter policy than name/belt/program.

---

## 5. Domain model

This is the shape of the database. Names can change; relationships should not.

### 5.1 Core entities

```text
Organisation
  ├── Location (dojang)
  ├── StaffUser ── Location access
  ├── Program (Little Tigers / Children / Youth / Adults)
  ├── BeltRank (per program, ordered, with next belt + default grading fee)
  ├── MembershipProduct
  ├── ClassTemplate ── ClassOccurrence (date/time at a location)
  ├── CurriculumTemplate ── Sections ── Items
  ├── Family
  │     ├── Guardian / billing contact
  │     ├── Emergency contact (family default)
  │     └── Students
  ├── Student
  │     ├── Medical / experience / exclusion records
  │     ├── Membership
  │     ├── StudentCurriculum (issued instance)
  │     ├── Attendance
  │     └── GradingResult
  ├── Application (pre-student)
  ├── Waiver
  ├── Payment
  ├── GradingEvent ── GradingCandidate
  ├── Task (kanban)
  ├── EmailTemplate / EmailSend
  └── LetterTemplate / LetterDocument
```

### 5.2 Student record

Stored fields match the brief. Implementation note: do **not** dump “extra information” into one notes blob. Keep structured columns so staff can filter “students with ongoing injury” or “previous exclusion”.

**Identity**

- First name, last name, preferred name (optional but useful on the floor)
- Date of birth
- Email, phone
- Profile photo (Storage)
- Start date
- Primary location, primary program
- Current belt, next belt (next belt is derived from the belt ladder, staff-overridable)

**Family**

- Family group
- Relationship in family (student / sibling / parent-who-also-trains)
- Use family emergency and billing contacts by default, with per-student override

**Emergency contact**

- Name, number, relationship
- Copied from family default unless overridden

**Previous martial arts experience**

- Style, time practised, level achieved
- Allow multiple rows. People transfer in with more than one art.

**Health declaration**

- Medication
- Medical conditions
- Recent or ongoing injury
- Staff-only alert flag if anything is present (“see medical notes”)

**Exclusion**

- Excluded: yes/no
- Source: medical practitioner / martial arts club / other
- Details, date recorded

**Membership**

- Status: Active / On Leave / Cancelled
- Product (membership type)
- Payment type: Direct Debit / Cash Upfront / Other (extensible)
- Leave start/return dates
- Cancellation date and reason

### 5.3 Family record

- Family label (e.g. “Nguyen family”)
- Parent/guardian contacts (one or more)
- Shared billing contact
- Default emergency contact
- Family notes
- Linked students
- Linked payments

A parent who also trains is both a **student** and a **guardian** on the same family. Do not clone them into two unrelated people.

### 5.4 Curriculum

Curriculum is **standard across locations**. There are two layers:

1. **Template** — program + current belt + next belt + grading fee + technique sections + signature lines. Edited rarely.
2. **Issued copy** — belongs to one student, frozen at issue date, with status and PDF.

Statuses: `Not issued` → `Issued` → `In progress` → `Ready for grading`.

Staff may **reissue** at any time. Reissue archives the previous copy and creates a new issued copy from the current template. History is kept.

Physical sign-off on paper is the source of truth for technique ticks. The app does **not** try to capture each instructor initial digitally in MVP. Staff update the issued-copy status when they look at the sheet.

After a pass, the student belt is updated and the next template is assigned as `Not issued` (or auto-issued if the studio prefers; default is assign but do not print until staff ask).

### 5.5 Attendance

- Weekly class timetable per location: weekday, time, program, instructor (optional), capacity (optional).
- Each scheduled slot generates occurrences.
- Kiosk shows today’s classes for that tablet’s location.
- Student searches, confirms their class, and is marked present.
- Duplicate check-in for the same occurrence is blocked.
- Active students with **no attendance in 14 days** appear on the dashboard.

Cancelled and On Leave students do not trigger the 14-day alert.

### 5.6 Grading

Two session types:

- Little Tigers & Children
- Youth & Adults

Creating an event auto-adds students who are `Ready for grading` and in those programs, across all dojangs.

Table columns: full name, current belt, next belt, grading fee, dojang, program, plus payment status and result (staff need these even if not listed in the original bullet list).

Results: Pass / Fail / Absent / Withdrawn.

- Pass: store history, update belt, assign next curriculum, mark grading fee payment if collected.
- Fail: store history, curriculum can remain or be reissued. Do not promote.
- Pass all: same as pass, for the filtered list, with a confirm dialog.

Staff can add a student who is not auto-eligible, and remove someone who should not grade.

### 5.7 Payments (MVP)

Manual ledger only.

- Belongs to a family, optionally allocated to a student
- Kind: membership, grading, merchandise, other
- Amount, due date, paid date, method, status
- Overdue = unpaid and due date in the past

This is enough to drive dashboard alerts and grading payment review. Stripe (or an AU direct-debit provider) is a later phase and should attach to the same `payments` table so history stays intact.

### 5.8 Onboarding and waivers

Applications are **not students**. Staff approve them, then a student record is created.

Waiver bundle on signup:

- Liability waiver
- Medical declaration
- Photo/video consent
- Parent/guardian consent when the student is a minor
- Signed-at timestamp, signer name, signer role
- Stored PDF snapshot

A minor cannot legally self-consent. The form must branch on date of birth and require a guardian name and signature.

---

## 6. Module specifications

### 6.1 Student management

**Staff can**

- Search by name, belt, program, location, membership status
- Create / edit student
- Upload and replace profile photo
- Link/unlink family
- Change program, location, belt (with audit)
- Place on leave / return / cancel
- See attendance strip, current curriculum status, unpaid items, waiver status
- Print curriculum PDF and letters for that student

**Validation**

- DOB required
- At least one emergency contact required
- Email optional for young children, but family/guardian email required
- Duplicate warning on same name + DOB

### 6.2 Family management

- Create family from a student, or create family first
- Merge families (common after messy paper records)
- One billing contact
- Shared notes and payment history
- Family page lists every linked student with belt, program, status, and balance

### 6.3 Curriculum management

- CRUD templates per program/belt
- Section editor: heading, ordered technique rows, signature row flag
- Preview PDF before publishing a template
- Issuing a sheet snapshots the template so later edits do not rewrite historical sheets
- Bulk issue for a class/program is a nice-to-have after single issue works

### 6.4 Printable curriculum PDFs

One page or two at most if the requirements table is long. Include:

- Student name, DOB, email, phone
- Emergency contact name and number
- Start date, membership type
- Program, current belt, next belt, dojang
- Date issued, last grading date
- Requirements table with signature columns

Do **not** print medication, conditions, injuries, or exclusion details on the floor sheet.

PDF engine: start with **@react-pdf/renderer** for deterministic layouts. Move to Puppeteer only if print fidelity of a specific letterhead cannot be achieved. Pick one engine per document type and keep it.

### 6.5 Attendance / kiosk

Tablet at reception, likely landscape, large tap targets, high-contrast names and photos.

Flow:

1. Staff unlocks kiosk for a location (PIN, daily).
2. Student taps their class (Little Tigers 4:00pm, Adults 7:30pm, etc.).
3. Student finds themselves (search by last name or visible grid for small classes).
4. Confirm check-in. Show “You’re checked in” and reset.

Staff override: mark present/absent from the staff app, undo mistaken taps.

Dashboard widget: active members with last training date older than 14 days, grouped by location.

### 6.6 Grading management

- Create event: date, session group, notes, optional venue
- Auto-populate eligible list
- Filter by dojang/program/belt
- Payment column from grading-fee payment records
- Mark individual results or Pass all
- Commit results is a single explicit action so belts are not updated by accidental clicks
- History tab per student: date, from belt, to belt, result, examiner notes

### 6.7 Dashboard

Home screen for staff. Not a dumping ground.

**Kanban**

Columns: Backlog, In progress, Completed, Archived  
Task fields: title, description, priority (low/medium/high/urgent)  
Recommended extras that cost little and make it usable: assignee, due date, linked student/family, created-by.

**Notifications (system-generated, not tasks unless staff convert them)**

- Active student, no train in 14 days
- Overdue membership payment
- Outstanding grading payment
- New enrolment awaiting review
- Approved student missing profile photo
- Ready-for-grading count ahead of the next event

Notifications should be dismissible or snoozable. They must not pile up forever.

### 6.8 Statistics

Simple operational counts, filterable by location and as-at date:

- Active / on leave / cancelled
- Active by program
- Active by dojang
- New starts this month
- Check-ins this week vs last week
- Ready for grading
- Overdue accounts
- Applications pending

Charts can wait. Accurate numbers cannot.

### 6.9 Memberships and payments

- Membership product list (name, default fee, billing period)
- Status changes with dates
- Payment entry: who, what, how much, when due, when paid
- Student and family balances
- CSV export for the accountant later, not in MVP unless requested

### 6.10 Digital onboarding

Public form, mobile-friendly. Parents will fill this on a phone.

Workflow:

1. Submit application + waiver signatures
2. Staff notification
3. Staff review (including medical/exclusion flags)
4. Approve or request changes
5. Create family (or attach to existing family) and student
6. Send welcome email
7. Staff uploads photo
8. Curriculum becomes issuable

Duplicate detection on name + DOB + email before creating a second student.

### 6.11 Digital waivers

- Versioned waiver text. If legal wording changes, new signups sign the new version. Old PDFs remain.
- Typed name + checkbox is the MVP signature. Drawn signature is better if time allows.
- Store IP, user agent, timestamp, and a PDF snapshot.
- Re-sign flow for returning members after a policy change (phase 2).

### 6.12 Email system

Audiences:

- All members
- Parents / guardians
- Students (where email exists)
- Staff
- Location
- Program
- Belt level
- Grading candidates (by event)
- Inactive (14+ days)
- Overdue payments

Templates from the brief, plus a blank custom email.

Requirements:

- Preview audience count before send
- Merge fields: first name, program, dojang, belt, grading date, amount due
- Send log per recipient (sent / bounced / failed)
- Never email Cancelled members unless staff explicitly include them
- Confirm dialog on any audience larger than a threshold (e.g. 20)

### 6.13 Letter templates

Same merge-field engine as email, output to PDF.

Starter set:

- Welcome info pack
- Grading reminder
- Payment reminder
- Event announcement
- Holiday/closure notice
- Camp permission slip
- Black belt eligibility notice and application form

Staff open a student or family, choose a letter, preview, then print or email.

---

## 7. Delivery plan

Build in vertical slices that the studio can actually use. Do not implement all twelve modules as empty shells.

### Phase 0 — Foundation (week 1–2)

- Next.js App Router, TypeScript, Tailwind, shadcn/ui
- Supabase project, environments (dev / prod)
- Auth, roles, RLS skeleton
- Location and staff admin
- App shell, navigation, design tokens, studio branding
- Storage buckets: photos (private), documents (private)

**Exit criteria:** a staff user can sign in and see an empty dashboard scoped to their locations.

### Phase 1 — Students, families, membership status (week 3–5)

- Programs, belt ranks, membership products
- Student CRUD, photos, medical/experience/exclusion
- Families, guardians, emergency contacts
- Search and filters
- Statistics page (counts only)
- CSV import of basic student fields if legacy data exists

**Exit criteria:** reception can find any student and see who they train with.

### Phase 2 — Curriculum and PDFs (week 6–8)

- Template editor
- Issue / reissue / status changes
- Printable student curriculum PDF
- “Ready for grading” as a first-class status

**Exit criteria:** staff can print a correct sheet for a real student.

### Phase 3 — Timetable, kiosk, inactivity (week 9–10)

- Class templates and occurrences
- Kiosk check-in
- Staff attendance register
- 14-day inactivity notifications

**Exit criteria:** a tablet at reception records tonight’s class.

### Phase 4 — Grading (week 11–12)

- Grading events, auto-enrolment, manual add/remove
- Payment status column (even if payments are still crude)
- Pass / fail / pass all
- Belt update, next curriculum, history

**Exit criteria:** one full grading cycle can be run without a spreadsheet.

### Phase 5 — Manual payments and dashboard (week 13–14)

- Payment ledger
- Overdue flags
- Kanban tasks
- Notification centre tying inactivity + overdue + pending applications

**Exit criteria:** Monday morning, staff know who has not trained and who has not paid.

### Phase 6 — Onboarding and waivers (week 15–17)

- Public application form
- Waiver versions and PDF snapshot
- Staff review/approve
- Welcome email
- Photo gate before curriculum issue

**Exit criteria:** a new family can enrol on a phone and appear in the staff queue.

### Phase 7 — Email and letters (week 18–20)

- Template management
- Audience builder
- Send log
- Letter PDFs with merge fields
- Black belt and camp permission templates

**Exit criteria:** staff can email one class and print a permission slip without Word.

### Phase 8 — Hardening and later integrations

- Sentry, PostHog
- Stripe or direct-debit provider
- Waiver re-sign campaigns
- Bulk curriculum issue
- Accountant export
- Optional parent portal (only if still wanted)

---

## 8. Suggested MVP for first studio use

If the studio wants to go live before the full twenty weeks, ship **Phases 0–5** plus a simplified paper onboarding fallback.

That MVP already replaces the painful daily tools: student book, attendance clipboard, grading spreadsheet, and “who hasn’t trained?” memory.

Digital enrolment, waivers, bulk email, and letter templates are high value, but the studio can keep using current paper/email for a short overlap.

---

## 9. Engineering standards

- TypeScript strict mode
- Zod schemas shared between UI and server actions
- Server-side mutations; do not trust the browser for role checks
- Postgres RLS on every table
- Audit log for belt changes, membership status, grading commits, waiver approval, and payment edits
- No medical data in client-side analytics
- Image uploads constrained by type and size; staff-only read via signed URLs
- PDF generation on the server
- Email sends queued, not in the HTTP request if the audience is large
- Seed data: 2 locations, 4 programs, full belt ladders, sample family of 3, one grading event

Testing priority:

1. Belt promotion side-effects (history + next curriculum)
2. Family billing links
3. Kiosk cannot read medical/payment tables
4. Minor waiver requires guardian
5. 14-day inactivity rule (Active only)
6. Grading auto-enrolment query

---

## 10. Information design and privacy

This app will hold children’s names, photos, medical information, and home contact details. That is the real risk, not the kanban board.

Minimum bar:

- Least-privilege roles
- Private storage buckets
- Session timeout on staff and kiosk
- Kiosk auto-reset after check-in
- Staff acknowledgement when viewing medical notes (simple audit is enough in v1)
- Waiver PDFs retained even if a student is cancelled
- Export/delete process documented for a parent access request
- Backups via Supabase; confirm retention with the owner

Legal copy for waivers is **not** a software deliverable. The studio’s solicitor supplies the text. Engineering versions and stores it.

---

## 11. Risks

| Risk | Impact | Mitigation |
| --- | --- | --- |
| Scope is 12 products, not one | Never reaches “used every night at reception” | Phased MVP; paper overlap for email/letters |
| Kiosk UX is slow or embarrassing | Students skip check-in, data dies | Large targets, photo + name, class-first flow, staff override |
| Curriculum editor becomes a mini Word | Weeks lost | Structured sections only, no freeform page layout in v1 |
| Payment integration too early | Auth, webhooks, failed charges, refunds | Ledger first |
| Unclear belt ladder per program | Grading automation is wrong | Configure belts before writing promotion code |
| No class timetable in the brief | Attendance cannot be accurate | Add ClassTemplate / ClassOccurrence in phase 3 |
| Public form spam | Junk applications | Rate limit, honeypot, optional captcha |
| Duplicate families | Split billing, missed emergency contacts | Duplicate warnings + family merge |
| Instructors want live digital tick-off | Conflicts with hybrid paper rule | Defer; status change only in MVP |

---

## 12. Success metrics

The app is working when:

- Reception checks in a class without a paper roll
- A curriculum sheet prints with the right emergency contact
- A grading night updates belts without a spreadsheet
- The dashboard names every active student who has not trained in 14 days
- A new enrolment appears in the staff queue the same evening
- Staff stop keeping a parallel Excel file

---

## 13. Immediate next steps after this document

1. Answer the stakeholder questions in `docs/STAKEHOLDER_QUESTIONS.md`
2. Confirm MVP = Phases 0–5 or full Phases 0–7
3. Supply belt lists, membership products, class timetable, locations, and waiver text
4. Confirm branding (logo, colours, letterhead)
5. Scaffold the Next.js + Supabase project and lock the schema for Phase 0–1

No production UI work should start until belts, locations, and roles are confirmed. Everything else can be adjusted.

---

## Appendix A — Proposed staff navigation

- Dashboard
- Students
- Families
- Attendance
- Curriculum
- Gradings
- Payments
- Enrolments
- Emails
- Letters
- Statistics
- Settings (locations, staff, programs, belts, classes, memberships, waiver versions, templates)

Kiosk is a separate URL, not a nav item.

## Appendix B — Curriculum and grading state machine

```text
Student joins
    → curriculum Not issued
    → staff issues PDF
    → Issued
    → staff marks In progress (optional; may skip)
    → staff marks Ready for grading
    → student appears on next matching GradingEvent
    → Pass → belt++, history row, next curriculum Not issued
    → Fail → history row, remains on current belt; staff may reissue
Staff may reissue from any status except during a locked in-progress grading commit.
```

## Appendix C — Onboarding state machine

```text
Public form submitted
    → Application: submitted (waiver PDF stored)
    → Staff: under review
    → Approved → Student + Family created, welcome email queued, photo outstanding
    → Rejected / withdrawn (reason stored)
Curriculum issue blocked until photo uploaded (per brief).
```
