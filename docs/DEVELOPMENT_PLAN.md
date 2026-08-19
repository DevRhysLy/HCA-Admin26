# Hapkido College of Australia — Administration App

**Development Plan**  
**Document status:** Confirmed from stakeholder answers  
**Organisation:** Hapkido College of Australia (KYK Martial Arts)  
**Audience:** Instructors and the delivery team  
**Stack:** Next.js, TypeScript, Tailwind CSS, shadcn/ui, Supabase, Vercel, Resend

This plan replaces the earlier assumption-led draft. Answers in `docs/STAKEHOLDER_QUESTIONS.md` are the source of truth. Remaining blanks are listed in section 5 and do not block the operational core.

---

## 1. Studio profile

| Item | Decision |
| --- | --- |
| Legal / trading name | Hapkido College of Australia (KYK Martial Arts) |
| Country | Australia |
| Currency | AUD |
| Timezone | Australia/Sydney |
| Privacy | Australian Privacy Principles; children’s data and health records |
| Language | Australian English |
| Starting data | Clean start. No spreadsheet import in the first live version. |
| Staff at launch | 5 instructors, all with full operational access, all dojangs |
| Product owner | Not decided |
| Go-live date | Not decided |
| From address | `train@hapkidocollege.com.au` (today they use Outlook for mail) |

### Locations (dojangs)

| Location | Role | Address |
| --- | --- | --- |
| Croydon | Headquarters | 146 Parramatta Rd, Croydon |
| Ermington | Branch | Vignes St, Ermington |
| Belrose | Branch | Lionel Watts Sports and Community Centre, Blackbutts Rd, Frenchs Forest NSW 2086 / Belrose NSW 2085 |

Every location has at least one reception tablet and a printer.

---

## 2. Purpose

Build a **staff-operated, three-dojang web application** that is the daily operations system for HCA: students, families, curriculum sheets, attendance (including guest training), monthly grading, membership status, and a manual payment ledger.

Parents and students do **not** get logins. In later phases they only touch:

- a public enrolment form (website and reception QR / tablet)
- a reception tablet for check-in, new enrolment, and trial waivers
- email and printable letters sent by staff

The first live version does **not** need digital enrolment, bulk email, letters, or a kanban. It must be good enough that Saturday grading and weeknight check-in no longer live in Excel.

---

## 3. Product principles

1. **Paper still wins on the mat.** The app stores curriculum and prints sheets. Instructors sign paper. Staff mark a student ready for grading in the app.
2. **Families bill. Students train.** A training parent is a student in the same family, not a second person.
3. **One program per student.** Guest training is across **dojangs**, not across programs. A Croydon Children student may check into Ermington Children. They may not check into Adults.
4. **All instructors see everything.** Five staff, three sites, no location lock, no reception-only role in v1.
5. **Photos are operational, not optional.** A curriculum sheet cannot be issued until a profile photo is on file.
6. **Photo/video consent is a join condition.** If they will not consent, they cannot join. Do not build a “hide photo / exclude from marketing” path.
7. **Manual money first.** Track what is owed and paid. Do not integrate Stripe, Ezidebit, or any gateway in the first live version.
8. **Auto-enrolment helps; staff override.** Unpaid grading fees stay on the list and are flagged. Private gradings and Dan applications do not go through the same door as a normal Saturday.

---

## 4. Confirmed decisions

These override the original assumption table.

| Area | Decision |
| --- | --- |
| Access | Staff-only app. No parent/student portal. Public enrolment comes after first live use. |
| Roles | Single **Instructor** role with full access. Kiosk is a device session, not a person. |
| Location scope | Instructors are not limited to their own dojang. |
| Tablet | Check-in now; onboarding and trial waiver on the same tablet later. Name search only. No PIN, QR card, or photo grid. |
| Guest training | Required on day one. Same program, other dojang. Used often. |
| Programs | Little Tigers 3–6, Children 6–11, Youth 12–17, Adults 18+. One program only. |
| Age 6 overlap | Age 6 sits in both Little Tigers and Children. Staff choose. The form may suggest, never auto-force. |
| Belts and fees | Seeded from the tables in Appendix A. Fees are per belt, same at every dojang. |
| Private grading | Allowed. Fee is **double**. Organised with an instructor, not the monthly combined event. |
| Dan promotions | Moving between Dans is a **separate application** and a **special grading day once per year**. Monthly Saturday grading is for colour / gup steps. |
| Billing | Generally one payer per family. |
| Emergency contact | Family-level is enough. One contact unless later asked for a second. |
| Payment gateway | Out of the first live version. |
| Grading fees | Collected before the event or on the day. Before is preferred. Unpaid candidates **appear flagged**. |
| Check-in rules | Presence only (no absences). Late check-in allowed **30 minutes after class ends**. Cancelled members searchable in staff app, **hidden from kiosk**. |
| Other-program check-in | Not allowed. |
| Inactivity | Active students with no check-in for **14 days**, all programs including Little Tigers. On Leave and Cancelled are excluded. |
| Curriculum statuses | `Not issued` → `Issued` → `Ready for grading`. Skip “In progress”. |
| After a pass | Update belt, **auto-issue the next sheet**, generate PDF, ready to print. |
| After a fail | **Keep the same issued sheet.** Staff may still reissue manually. Medical details never print on the sheet. |
| Gradings | Once a month, **Saturday, daytime**, always **all dojangs combined**. Two session groups: Little Tigers & Children; Youth & Adults. Pass/Fail only. |
| Pass all | Skips Absent and Withdrawn. Requires typed confirmation. |
| Enrolment (later) | Website and reception QR. **Multiple children on one form.** Drawn signatures. Guardian consent under 18. Studio supplies waiver text. |
| Trials (later) | No trial membership product. There **is** a trial waiver that must be signed. |
| Email (later) | From `train@hapkidocollege.com.au`. All staff may send to all members. |
| Kanban (later) | Whole organisation. Assignees and due dates. All instructors. |
| Devices | Staff on laptop/desktop. Tablet for kiosk (and later onboarding). **No phone layout work.** No offline mode. Wait for wifi. |
| Brand | Korean flag colours: white, red, blue, black. Professional studio UI, not a novelty flag theme. |
| Photos | Must-have for first live use. |
| Clean start | No CSV import in the first live version. Family merge can wait. |

---

## 5. Still open — does not block build

Keep these configurable rather than hardcoded. Seed sensible defaults.

| Topic | Default until answered |
| --- | --- |
| Membership products (weekly, family plan, etc.) | Staff-editable list. Seed “Standard membership”. |
| Family discounts | No discount engine. Staff type the amount they actually collect. |
| Cash receipts | Ledger tick-box and note. No printed tax invoice in v1. |
| On Leave and billing | Status only. No auto-invoice run, so nothing to pause yet. |
| Overdue rule | Unpaid and due date in the past (next calendar day). |
| Weekly timetable | Staff enter in Settings. **Required before kiosk can go live.** Croydon / Ermington / Belrose times were not supplied. |
| Curriculum sheet layout | Structured sections + signature rows. Swap in the sample image when it arrives. |
| Camp / black belt letter files | Build merge-field letters later; paste supplied copy then. |
| Product owner / go-live date | Delivery stays phased so either can be decided later. |

---

## 6. Architecture

```text
                    ┌──────────────────────────────┐
                    │          Vercel              │
                    │  Next.js App Router + TS     │
                    │  Tailwind + shadcn/ui        │
                    │  Desktop staff / tablet kiosk│
                    └──────────────┬───────────────┘
                                   │
           ┌───────────────────────┼───────────────────────┐
           │                       │                       │
           ▼                       ▼                       ▼
   Public routes            Staff app                 Kiosk route
   /apply (phase 2)         /app/*                    /kiosk
   /trial (phase 2)         Instructor session        location device
           │                       │                       │
           └───────────────────────┼───────────────────────┘
                                   │
                                   ▼
                    Supabase (ap-southeast-2)
              ┌────────────┬────────────┬────────────┐
              │  Postgres  │    Auth    │  Storage   │
              │  + RLS     │  staff     │ photos,    │
              │            │            │ PDFs, sigs │
              └────────────┴────────────┴────────────┘
                                   │
                    ┌──────────────┼──────────────┐
                    ▼              ▼              ▼
                 Resend      @react-pdf/renderer   Later:
                 from HCA    curriculum + letters  payments,
                 domain                            Sentry
```

### 6.1 Surfaces

| Surface | When | Auth | Purpose |
| --- | --- | --- | --- |
| Staff app | First live version | Supabase Auth, Instructor | All administration |
| Kiosk | First live version | Location device PIN to unlock, then open check-in | Name-search check-in for today’s classes at that dojang, including guests |
| Enrolment / trial | After first live use | None, rate-limited | Family signup, drawn waivers, trial waiver |
| Print | First live version | Instructor session | Curriculum PDFs at reception printers |

Kiosk search returns **name + program + photo + home dojang**. It never returns medical notes, payments, or the rest of the student file. Cancelled and On Leave students are omitted.

### 6.2 Authorisation

v1 is deliberately flat.

| Role | Access |
| --- | --- |
| Instructor | All staff features, all dojangs, including bulk email when that ships |
| Kiosk device | Check-in for one location. Unlock PIN. Cannot open staff routes |

Row Level Security still applies. A stolen kiosk session must not be able to read `student_health`, payments, or other families’ contact details. Do not skip RLS because “everyone is an instructor”.

Invite the five staff by email. No self-serve signup.

---

## 7. Domain model (rules that matter)

Full tables: `docs/DATA_MODEL.md`.

### 7.1 Student

- One family, one primary dojang, one program, one current belt.
- Next belt is derived from the program’s ladder.
- Membership status: Active / On Leave / Cancelled.
- Payment type: Direct Debit / Cash Upfront (extensible).
- Profile photo required before curriculum issue.
- Photo consent must be granted to become an active member.
- Age is stored as DOB. Program is **not** recalculated automatically on birthdays. A later “age suggests a program change” notification is optional.

### 7.2 Family

- Multiple students (siblings and training parents).
- One billing contact (generally).
- One family emergency contact, used on every child’s curriculum sheet.
- Family notes and linked payments.

### 7.3 Programs and belts

Two ladders, four programs:

- **Junior ladder** — Little Tigers and Children share the same 15 colour ranks through Junior Black, including Advanced ranks (Orange Adv., Yellow Adv., …).
- **Senior ladder** — Youth and Adults share the longer ladder: fewer early Advanced ranks, then Junior Black, then Dan / gup ranks through Junior 4th Dan.

Grading fees live on the **from → to** step, not on the belt colour alone.

Some steps are **Dan promotions** (`requires_dan_application`):

- Junior Black → 1st Dan (this step is not in the fee table; it is the annual application)
- 1st Dan 1st Gup → Junior 2nd Dan ($280)
- 2nd Dan 1st Gup → Junior 3rd Dan ($370)
- 3rd Dan 1st Gup → Junior 4th Dan ($470)

Those steps **do not** auto-enrol into the monthly Saturday event. They need an approved Dan application and the annual Dan grading day.

Gup steps *inside* a Dan (e.g. 1st Dan → 1st Dan 6th Gup) are normal monthly gradings.

**Program change** (Children → Youth, or Little Tigers → Children) is a staff action. Map belts by name where they exist; if the senior ladder has no matching Advanced rank, staff pick the landing belt. Log the change.

### 7.4 Curriculum

- Templates are organisation-wide, not per dojang.
- Issue snapshots the template so later edits do not rewrite old sheets.
- Statuses: Not issued, Issued, Ready for grading, Archived.
- Reissue archives the previous copy and creates a new Issued copy from the current template.
- Floor PDF includes identity, emergency contact, membership type, program, belts, dojang, dates, requirements table. **No medical, medication, injury, or exclusion fields.**

### 7.5 Attendance and guest training

- Staff maintain a weekly timetable per dojang (day, start, end, program).
- Occurrences are generated from templates.
- Kiosk at a dojang shows classes for **today** that have not been over for more than 30 minutes.
- Student picks the class, searches **by name**, confirms.
- Eligible kiosk rows: `membership_status = active`, `program = class.program`, any home dojang.
- If `student.location_id != kiosk.location_id`, store `is_guest = true`.
- Duplicate check-in for the same occurrence is blocked.
- Staff can add or undo a check-in from the desktop app (including after the 30-minute window).

### 7.6 Grading

Three event kinds:

| Kind | When | Who is added | Fee |
| --- | --- | --- | --- |
| Monthly | Saturday, all dojangs, two session groups | Auto: Ready for grading, not Cancelled, step does **not** require Dan application | Standard step fee |
| Private | Organised with an instructor | Staff-selected | **2 ×** standard fee |
| Dan | Once per year | Students with an approved Dan application | Fee on that Dan step |

Candidate table: full name, current belt, next belt, grading fee, dojang, program, **payment flag**, result.

Results: Pass / Fail / Absent / Withdrawn.

On **commit**:

- Pass: history row, promote belt, auto-issue next curriculum, generate PDF, queue for print.
- Fail: history row, belt unchanged, **same curriculum stays Issued** (not Ready for grading). Staff can set Ready again later.
- Absent / Withdrawn: no promotion.
- Pass all: only Pending rows; skips Absent/Withdrawn; typed phrase to confirm (e.g. type `PASS ALL`).

Commit is one explicit action. Clicking Pass on a row does not write belts until commit, or each save is immediately applied with undo until commit — pick **deferred commit** so a mis-tap on Saturday is recoverable.

### 7.7 Payments (ledger only)

- Belong to a family, optionally a student.
- Kinds: membership, grading, private grading, merchandise, other.
- Creating a grading candidate should create or link a grading payment at the step fee (or 2× for private).
- Status: due / paid / overdue / waived.
- Dashboard uses overdue membership and unpaid grading payments.

No gateway, no family-discount calculator, no receipt printer in v1.

### 7.8 Onboarding and waivers (phase 2)

Applications are not students until approved.

- One form, multiple children, one family.
- Drawn signature (tablet/phone canvas), stored as image + PDF snapshot.
- Under 18: guardian name and signature required.
- Photo consent must be accepted or the application cannot be submitted.
- Separate **trial waiver** flow: not a membership, not auto-converted to a student. Staff may convert a trial to an enrolment later.
- Studio supplies legal wording. Engineering versions it.

---

## 8. Module specifications

### 8.1 Students — first live version

- Search by name, belt, program, dojang, status.
- Create / edit student and family in one flow.
- Upload photo (must-have).
- Health, prior experience, exclusion as structured fields.
- Place on leave / return / cancel.
- Change dojang, program, or belt (belt change outside grading is an audited **private grading** or a correction with reason).
- Student page: attendance strip (guest visits labelled), current sheet status, unpaid items.

Validation: DOB required; family emergency contact required; guardian email required if the student has no email; warn on same name + DOB.

### 8.2 Families — first live version

- Family page: students, belts, programs, home dojang, balance, notes, billing contact, emergency contact.
- Add another training student (parent or sibling) to an existing family.
- Merge tools later (clean start).

### 8.3 Curriculum — first live version

- Template editor per program/step: sections, technique rows, signature rows.
- Preview PDF.
- Issue blocked without a profile photo.
- Print at reception.
- Staff mark Issued → Ready for grading.
- Reissue at any time except while the student is locked on a committed-in-progress grading event.

### 8.4 Kiosk and attendance — first live version

Desktop-out, tablet-in. Large type, name search, confirm.

1. Instructor unlocks kiosk for this dojang.
2. Today’s classes listed (program + time). Classes remain until end + 30 minutes.
3. Student selects class, types name, sees matching **active** students in that program (all dojangs).
4. Guest rows show home dojang, e.g. “Guest · Croydon”.
5. Confirm. Reset to search.

Staff register on desktop for corrections and late arrivals.

Dashboard: Active, last check-in older than 14 days, grouped by home dojang.

### 8.5 Grading — first live version

- Create Monthly event: date (Saturday), session group, auto-fill list.
- Create Private event: pick student(s), double fees.
- Payment flag from ledger.
- Pass / Fail / Absent / Withdrawn.
- Pass all with typed confirm.
- Commit → promotions + auto-issue + print queue of next sheets.
- Student grading history.

Dan events and Dan applications wait until letters/onboarding unless needed sooner. The belt table must already mark which steps are Dan-gated so monthly auto-enrol cannot promote someone to the next Dan by mistake.

### 8.6 Payments and membership status — first live version

- Membership status on the student.
- Editable membership product list (even if only one product at first).
- Manual payment entry.
- Grading fee rows created with the event.
- Overdue = unpaid + due date past.

### 8.7 Dashboard — first live version

Not a kanban yet.

- Counts: active / on leave / cancelled, by dojang and program.
- Notifications: 14-day inactive, overdue membership, unpaid grading fees, missing photos on students who should have a sheet, ready-for-grading count.
- Print queue after a grading commit.
- Dismiss / snooze notifications.

Kanban (backlog / in progress / completed / archived, title, description, priority, assignee, due date) ships after the floor workflows are in use.

### 8.8 Settings — first live version

- Locations (seed the three dojangs).
- Staff invites.
- Programs and belt ladder (seeded, editable).
- Class timetable.
- Membership products.
- Organisation name, timezone, from-email (later).

### 8.9 Later modules (explicitly can wait)

- Digital enrolment, drawn waivers, multi-child form, trial waiver.
- Bulk email audiences and templates via Resend.
- Letter templates and stored PDFs.
- Kanban.
- Statistics charts (keep the simple counts from day one).
- Family merge, CSV import.
- Stripe / direct debit.

---

## 9. First live version vs later

Stakeholder scope cuts, applied.

| Capability | First live version | Later |
| --- | --- | --- |
| Staff login, 3 dojangs, 5 instructors | Yes | |
| Students, families, photos, medical | Yes | |
| Curriculum templates, issue, print | Yes | |
| Guest-aware kiosk check-in | Yes | |
| 14-day inactivity list | Yes | |
| Monthly + private grading, pass/fail, auto next sheet | Yes | |
| Manual payment ledger, grading fee flags | Yes | |
| Simple membership counts | Yes | |
| Kanban | | Yes |
| Digital enrolment / waivers / trials | | Yes |
| Bulk email | | Yes |
| Letter templates | | Yes |
| Charts | | Yes |
| Payment gateway | | Yes |
| CSV import / family merge | | Yes |
| Phone-specific UI | | Not required |
| Offline kiosk | | No |

---

## 10. Delivery plan

One developer, vertical slices. Dates flex until a go-live is chosen. Order does not.

### Phase 0 — Foundation (week 1–2)

- Next.js App Router, TypeScript strict, Tailwind, shadcn/ui
- Korean-flag token set (white / red / blue / black)
- Supabase in `ap-southeast-2`
- Instructor auth and invites
- Seed organisation, three locations, four programs, both belt ladders and fees
- App shell (desktop)
- Private storage for photos and PDFs

**Exit:** an instructor signs in and sees HCA with Croydon, Ermington, Belrose.

### Phase 1 — Students and families (week 3–5)

- Family + student CRUD
- Photo upload
- Health / experience / exclusion
- Membership status and payment type
- Search and filters
- Dashboard counts

**Exit:** staff can file a family of three, with photos, without Excel.

### Phase 2 — Curriculum PDFs (week 6–8)

- Template editor
- Issue / reissue / ready for grading
- Photo gate
- Printable sheet (no medical fields)

**Exit:** reception prints a correct Croydon Children sheet with family emergency contact.

### Phase 3 — Timetable, kiosk, guests (week 9–10)

- Class templates / occurrences
- Tablet kiosk, name search, 30-minute late window
- Guest flag when home dojang differs
- Staff corrections
- 14-day inactivity notifications

**Exit:** an Ermington tablet can check in a Croydon student to the matching program.

### Phase 4 — Grading (week 11–12)

- Monthly combined event, auto-enrol, flags for unpaid
- Private grading at 2× fee
- Dan-gated steps excluded from monthly auto-enrol
- Pass/Fail/Absent/Withdrawn, Pass all + typed confirm
- Commit: promote, auto-issue next sheet, print queue
- Fail keeps the same sheet

**Exit:** one Saturday cycle runs without a spreadsheet.

### Phase 5 — Ledger and dashboard polish (week 13–14)

- Payment entry and overdue
- Grading payments linked to candidates
- Notification centre
- Print queue and missing-photo list

**Exit:** Monday, staff can see who has not trained and who has not paid.

This is **first live use** at Croydon HQ, then the other two tablets.

### Phase 6 — Onboarding, trials, waivers (after live)

- Multi-child public form
- Drawn signatures
- Staff review / approve / photo / issue sheet
- Trial waiver on tablet
- QR and website link

### Phase 7 — Email and letters

- Resend + DNS (SPF/DKIM) for `train@hapkidocollege.com.au`
- Audiences, templates, send log
- Letter PDFs, including Dan application / camp permission when copy is supplied
- Outlook remains the inbox; this app only sends

### Phase 8 — Kanban, charts, gateway, hardening

- Organisation kanban with assignees and due dates
- Richer statistics
- Stripe or AU direct debit against the same `payments` table
- Sentry / PostHog
- Dan application workflow if letters are not enough

---

## 11. Screen inventory (first live version)

**Staff (desktop)**

- Sign in
- Dashboard (counts + notifications)
- Students list / student file
- Families list / family file
- Attendance register (by date and dojang)
- Curriculum templates / student sheet
- Grading events / candidate table / print queue
- Payments
- Settings: locations, staff, belts, timetable, membership products

**Kiosk (tablet)**

- Unlock
- Today’s classes
- Name search
- Confirm check-in

Do not build a hamburger of twelve modules on a phone.

---

## 12. Brand and UX

- Australian English (`organisation`, `dojang`, `enrolment`).
- Colour: white surfaces, black text, blue for primary actions, red for destructive / urgent (overdue, 14-day inactive). Taegeuk as a mark in the header if a logo is supplied; do not paint every table red and blue.
- Curriculum PDF: clean A4, printable on the reception printer, photo top-right if it still leaves the requirements table readable.
- Kiosk: landscape-tolerant, huge search field, no staff navigation chrome.
- Staff tables: filters first, then rows. Saturday grading table must be usable with 50+ names.

---

## 13. Privacy and records

This system will hold children’s photos, medical declarations, and guardian contacts.

- Host in Australia (`ap-southeast-2`).
- Private buckets; signed URLs; kiosk queries cannot select health columns.
- Audit: belt changes, private grading, membership status, payment edits, grading commit.
- Waiver PDFs (when they exist) outlive cancellation.
- Document a parent access/deletion request path.
- Legal waiver text is supplied by HCA, not invented in code.

---

## 14. Engineering standards

- TypeScript strict; Zod on every mutation.
- Server-side mutations; RLS on every table.
- Money as integer cents.
- Dates as `date` + `timestamptz` with `Australia/Sydney` displayed.
- PDF generation on the server (`@react-pdf/renderer`).
- Photos: type/size limits, staff-only read.
- Seed: 3 locations, 4 programs, full junior and senior ladders, sample family (training parent + two children, two dojangs) so guest check-in can be demoed.
- No medical fields in analytics.

Tests that must exist before grading ships:

1. Monthly auto-enrol skips Dan-gated steps and Cancelled students.
2. Private grading stores 2× fee.
3. Pass commit promotes, issues next sheet, writes history.
4. Fail commit does not promote and does not reissue.
5. Pass all ignores Absent/Withdrawn and requires confirmation.
6. Kiosk hides Cancelled / On Leave and other programs.
7. Guest check-in sets `is_guest` when dojangs differ.
8. Curriculum PDF query does not load health tables.
9. Issue blocked without photo.
10. Late kiosk window is end + 30 minutes.

---

## 15. Risks

| Risk | Mitigation |
| --- | --- |
| Timetable never supplied | Make Settings → Classes the first thing Croydon fills; kiosk cannot launch without at least one template |
| Age 6 / program-change belt mapping | Staff-picked landing belt + audit; no silent auto-move |
| Junior Black → 1st Dan missing from the fee table | Mark as Dan-gated with fee 0 until HCA gives the annual fee |
| Auto-print after a large Saturday | Batch PDF + print queue, not 80 popup tabs |
| Kiosk name search too noisy (“Lee”) | Require 2+ characters, show program + home dojang + photo |
| All five instructors have god-mode | Audit log; still worth it at this size |
| Outlook vs Resend | Don’t touch mail until Phase 7; keep Outlook as inbox |
| Scope creep back into enrolment/email | Those modules are scheduled after first Saturday on the app |

---

## 16. Success metrics

First live version is successful when:

- Each dojang checks in class on a tablet, including guests.
- A curriculum sheet prints with the right emergency contact and no medical data.
- A Saturday grading updates belts and queues the next sheets without Excel.
- The dashboard lists every Active student who has not trained in 14 days.
- Staff are not maintaining a parallel student spreadsheet.

Phase 2 is successful when a parent can enrol two children on a phone, draw signatures, and appear in the instructor queue the same day.

---

## 17. Immediate next steps

1. Enter the weekly timetable for Croydon, Ermington, and Belrose.
2. Confirm the fail-sheet rule (this plan keeps the same sheet).
3. Confirm Junior Black → 1st Dan annual fee when known.
4. Supply curriculum sample image and waiver text when Phase 2 / PDF polish starts.
5. Scaffold the Next.js + Supabase app and seed Phase 0 data.

Do not start Resend, Stripe, kanban, or the public form until Phase 5 has been used on a real Saturday.

---

## Appendix A — Belt ladders and fees

Fees are AUD. Same at every dojang.

### Little Tigers & Children (junior ladder)

| # | From | To | Fee |
| --- | --- | --- | --- |
| 1 | White | Orange | $45 |
| 2 | Orange | Orange Adv. | $45 |
| 3 | Orange Adv. | Yellow | $45 |
| 4 | Yellow | Yellow Adv. | $45 |
| 5 | Yellow Adv. | Green | $45 |
| 6 | Green | Green Adv. | $45 |
| 7 | Green Adv. | Blue | $65 |
| 8 | Blue | Blue Adv. | $65 |
| 9 | Blue Adv. | Purple | $65 |
| 10 | Purple | Purple Adv. | $65 |
| 11 | Purple Adv. | Red | $85 |
| 12 | Red | Red Adv. | $85 |
| 13 | Red Adv. | Brown | $85 |
| 14 | Brown | Brown Adv. | $85 |
| 15 | Brown Adv. | Junior Black | $180 |

Dan conversion after Junior Black is **not** a monthly step.

### Youth & Adults (senior ladder)

| # | From | To | Fee | Monthly auto-enrol? |
| --- | --- | --- | --- | --- |
| 1 | White | Orange | $45 | Yes |
| 2 | Orange | Yellow | $45 | Yes |
| 3 | Yellow | Green | $45 | Yes |
| 4 | Green | Green Adv. | $45 | Yes |
| 5 | Green Adv. | Blue | $65 | Yes |
| 6 | Blue | Blue Adv. | $65 | Yes |
| 7 | Blue Adv. | Purple | $65 | Yes |
| 8 | Purple | Purple Adv. | $65 | Yes |
| 9 | Purple Adv. | Red | $85 | Yes |
| 10 | Red | Red Adv. | $85 | Yes |
| 11 | Red Adv. | Brown | $85 | Yes |
| 12 | Brown | Brown Adv. | $85 | Yes |
| 13 | Brown Adv. | Junior Black | $180 | Yes |
| — | Junior Black | 1st Dan | TBD | **No — annual Dan application** |
| 14 | 1st Dan | 1st Dan 6th Gup | $110 | Yes |
| 15 | 1st Dan 6th Gup | 1st Dan 5th Gup | $110 | Yes |
| 16 | 1st Dan 5th Gup | 1st Dan 4th Gup | $110 | Yes |
| 17 | 1st Dan 4th Gup | 1st Dan 3rd Gup | $110 | Yes |
| 18 | 1st Dan 3rd Gup | 1st Dan 2nd Gup | $110 | Yes |
| 19 | 1st Dan 2nd Gup | 1st Dan 1st Gup | $110 | Yes |
| 20 | 1st Dan 1st Gup | Junior 2nd Dan | $280 | **No — annual Dan application** |
| 21 | 2nd Dan | 2nd Dan 6th Gup | $120 | Yes |
| 22 | 2nd Dan 6th Gup | 2nd Dan 5th Gup | $120 | Yes |
| 23 | 2nd Dan 5th Gup | 2nd Dan 4th Gup | $120 | Yes |
| 24 | 2nd Dan 4th Gup | 2nd Dan 3rd Gup | $120 | Yes |
| 25 | 2nd Dan 3rd Gup | 2nd Dan 2nd Gup | $120 | Yes |
| 26 | 2nd Dan 2nd Gup | 2nd Dan 1st Gup | $120 | Yes |
| 27 | 2nd Dan 1st Gup | Junior 3rd Dan | $370 | **No — annual Dan application** |
| 28 | 3rd Dan | 3rd Dan 5th Gup | $135 | Yes |
| 29 | 3rd Dan 5th Gup | 3rd Dan 4th Gup | $135 | Yes |
| 30 | 3rd Dan 4th Gup | 3rd Dan 3rd Gup | $135 | Yes |
| 31 | 3rd Dan 3rd Gup | 3rd Dan 2nd Gup | $135 | Yes |
| 32 | 3rd Dan 2nd Gup | 3rd Dan 1st Gup | $135 | Yes |
| 33 | 3rd Dan 1st Gup | Junior 4th Dan | $470 | **No — annual Dan application** |

Private grading fee = twice the monthly fee for that step.

---

## Appendix B — State machines

### Curriculum and monthly grading

```text
Student created
    → curriculum Not issued (issue blocked without photo)
    → staff issues PDF
    → Issued
    → staff marks Ready for grading
    → eligible for next Monthly event (if step is not Dan-gated)
    → Commit Pass → belt++, next curriculum auto-issued, PDF in print queue
    → Commit Fail → same sheet remains Issued
Staff may reissue at any time (archives previous copy).
Private grading uses the same pass/fail commit with 2× fee.
Dan-gated steps wait for an annual Dan event.
```

### Membership vs kiosk

```text
Active     → visible on kiosk for own program at any dojang
On Leave   → hidden from kiosk; no 14-day alert
Cancelled  → hidden from kiosk; still searchable in staff app; no 14-day alert
```

### Later: enrolment

```text
Public form (one family, many children) + drawn waivers
    → Application submitted (photo consent must be granted)
    → Instructor review
    → Approved → family + students created
    → Welcome email (when Resend is live)
    → Instructor adds photos
    → Curriculum can be issued
Trial waiver is a separate record; it does not create a membership.
```

---

## Appendix C — Staff navigation (first live version)

- Dashboard
- Students
- Families
- Attendance
- Curriculum
- Gradings
- Payments
- Settings

Add Enrolments, Emails, Letters, Tasks, Statistics when those phases start. Kiosk is a separate URL.
