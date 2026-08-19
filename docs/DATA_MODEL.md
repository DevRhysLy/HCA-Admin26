# Data model

Logical schema aligned to the confirmed HCA plan. Not a migration.

Money is integer cents (AUD). Timestamps are `timestamptz`. Display timezone is `Australia/Sydney`.

Sensitive tables are marked **PII** or **health**. Kiosk roles must not be granted `SELECT` on health, payments, or full contact tables.

---

## Organisation and access

### organisations
Single row.

- id
- name (`Hapkido College of Australia`)
- trading_name (`KYK Martial Arts`)
- timezone (`Australia/Sydney`)
- currency (`AUD`)
- from_email (`train@hapkidocollege.com.au`)
- created_at

### locations
Seed: Croydon (HQ), Ermington, Belrose.

- id, organisation_id, name, slug, address, is_headquarters, is_active, sort_order

### staff_profiles
- id (`auth.uid`)
- organisation_id
- full_name
- email
- role (`instructor`) — v1 is flat; do not introduce reception/admin until asked
- is_active

All instructors see all locations. No `staff_location_access` table in v1.

### kiosk_devices
- id, location_id, label, pin_hash, last_unlocked_at, is_active

---

## Programs, belts, classes

### programs
Seed four rows.

- id
- code (`little_tigers` | `children` | `youth` | `adults`)
- name
- grading_group (`junior` | `senior`)
- min_age, max_age (Little Tigers 3–6, Children 6–11, Youth 12–17, Adults 18+; age 6 is allowed in both junior programs)
- sort_order

### belt_ranks
One row per named rank on a ladder. Little Tigers and Children share the junior ladder (same rank names, two program_id copies **or** a `ladder` enum plus program mapping). Prefer `ladder` (`junior` | `senior`) plus `program_belts` if we want one edit to update both programs. Practical v1: copy ranks per program so program-change mapping stays explicit.

- id, program_id, name, sort_order, is_active

### belt_steps
The gradable move from one rank to the next. Fees and Dan-gating live here.

- id
- program_id
- from_belt_id
- to_belt_id
- grading_fee_cents
- requires_dan_application (bool)
- is_active

Private fee is computed as `grading_fee_cents * 2`, not stored separately.

### membership_products
Staff-editable. Seed `Standard membership` until HCA provides the real list.

- id, name, billing_period, default_amount_cents, is_active

### class_templates
- id, location_id, program_id, weekday, start_time, end_time, label, is_active

### class_occurrences
- id, class_template_id, location_id, program_id, starts_at, ends_at

Kiosk eligibility window: `now <= ends_at + interval '30 minutes'`.

---

## Families and people

### families
- id, label, notes
- billing_contact_id
- emergency_name, emergency_phone, emergency_relationship  
  Family-level emergency contact is enough; no per-student override in v1.

### contacts **PII**
Guardians and billing payers.

- id, family_id, first_name, last_name, email, phone, relationship, is_guardian, is_billing

### students **PII**
- id, family_id
- location_id (home dojang)
- program_id (exactly one)
- current_belt_id
- first_name, last_name, preferred_name, dob, email, phone
- photo_path
- start_date
- membership_status (`active` | `on_leave` | `cancelled`)
- membership_product_id
- payment_type (`direct_debit` | `cash_upfront` | `other`)
- leave_started_on, leave_expected_return_on, cancelled_on, cancellation_reason
- photo_consent (`granted`) — denied applicants never become students
- created_from_application_id (nullable)

Next belt is not stored; join through `belt_steps`.

### student_prior_experience
- student_id, style, time_practised, level_achieved

### student_health **health**
- student_id, medication, conditions, recent_or_ongoing_injury, has_alert

### student_exclusions **health**
- student_id, excluded, source (`medical_practitioner` | `club` | `other`), details

Never join health/exclusion tables in curriculum PDF queries.

---

## Curriculum

### curriculum_templates
- id, program_id, belt_step_id, version, is_published

### curriculum_sections
- id, template_id, title, sort_order

### curriculum_items
- id, section_id, label, is_signature_row, sort_order

### student_curricula
Snapshot JSONB so template edits do not rewrite issued sheets.

- id, student_id, template_id, belt_step_id
- status (`not_issued` | `issued` | `ready_for_grading` | `archived`)
- issued_at, issued_by, reissued_from_id, snapshot, pdf_path

No `in_progress` status.

Issue constraint: `students.photo_path is not null`.

---

## Attendance

### attendance_records
- id
- student_id
- occurrence_id
- location_id (dojang of the class)
- program_id
- is_guest (true when `location_id != students.location_id`)
- checked_in_at
- source (`kiosk` | `staff`)
- recorded_by

Unique (`student_id`, `occurrence_id`).

Kiosk select list: `membership_status = 'active'` and `students.program_id = occurrence.program_id`. Cancelled and On Leave omitted.

---

## Grading

### grading_events
- id
- kind (`monthly` | `private` | `dan`)
- grading_group (`junior` | `senior`) — required for monthly; optional for private
- event_date
- title
- status (`draft` | `open` | `committed` | `cancelled`)
- created_by

Monthly events have no location_id; they always include all dojangs.

### grading_candidates
- id, event_id, student_id
- from_belt_id, to_belt_id, belt_step_id
- grading_fee_cents (already doubled when `event.kind = private`)
- payment_id
- result (`pending` | `pass` | `fail` | `absent` | `withdrawn`)
- notes

### grading_results
Immutable after commit.

- id, student_id, event_id, from_belt_id, to_belt_id, result, committed_at, committed_by

### dan_applications
Phase 8 / letters. Include so monthly auto-enrol has a place to look.

- id, student_id, from_belt_id, to_belt_id, status (`draft` | `submitted` | `approved` | `declined`)
- event_id (nullable until assigned)

Monthly auto-enrol SQL:

```text
student_curricula.status = ready_for_grading
AND students.membership_status != 'cancelled'
AND programs.grading_group = event.grading_group
AND belt_steps.requires_dan_application = false
```

Private events skip auto-enrol; staff add rows.

---

## Payments

### payments
- id, family_id, student_id
- kind (`membership` | `grading` | `private_grading` | `merchandise` | `other`)
- amount_cents, due_on, paid_on
- method (`cash` | `transfer` | `direct_debit` | `card` | `other`)
- status (`due` | `paid` | `overdue` | `waived`)
- memo, created_by

Overdue: `status != 'paid' AND status != 'waived' AND due_on < current_date` in Sydney.

Creating a grading candidate inserts a linked payment unless one already exists for that student+event.

---

## Onboarding and waivers (phase 6+)

### waiver_versions
- id, code (`liability` | `medical` | `photo` | `guardian` | `trial`), version, body, effective_from, is_current

### applications
- id, status (`submitted` | `under_review` | `approved` | `rejected` | `withdrawn`)
- payload jsonb (full family + children snapshot)
- submitted_at, reviewed_by, reviewed_at, review_notes
- resulting_family_id

### application_children
- id, application_id, payload jsonb, resulting_student_id, location_id, program_id

### waivers
- id, application_id, student_id, kind (`enrolment` | `trial`)
- signer_name, signer_role (`adult_student` | `guardian`)
- signature_image_path, signed_at, ip, user_agent, pdf_path

### trial_visits
Not a membership.

- id, waiver_id, location_id, program_id, first_name, last_name, visited_on, converted_student_id

---

## Work management (phase 8 for kanban; notifications in v1)

### notifications
- id, type, severity, title, body
- student_id, payment_id, grading_event_id
- is_read, snoozed_until, created_at

Types at v1: `inactive_14_days`, `overdue_payment`, `unpaid_grading`, `missing_photo`, `ready_for_grading`.

### tasks
Later.

- id, title, description
- priority (`low` | `medium` | `high` | `urgent`)
- status (`backlog` | `in_progress` | `completed` | `archived`)
- assignee_id, due_on, created_by, sort_order

---

## Communications (phase 7)

### email_templates / email_sends / email_recipients
### letter_templates / letter_documents

Same shape as the previous draft. From-address is `train@hapkidocollege.com.au`. All instructors may send.

---

## Audit

### audit_events
- id, actor_id, entity_type, entity_id, action, before jsonb, after jsonb, created_at

Required on: belt corrections, private grading, membership status, payment edits, grading commit, program/dojang changes.

---

## Index notes

- Trigram on student full name for kiosk and staff search.
- Attendance unique (`student_id`, `occurrence_id`).
- Inactivity: Active students where `coalesce(max(checked_in_at), start_date) < now() - 14 days`. New students with a start date in the last 14 days and no check-in still appear (they have not trained). If that is noisy for pre-start records, filter `start_date <= current_date`.
- Guest reporting: `is_guest = true` grouped by `location_id`.
