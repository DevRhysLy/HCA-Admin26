# Data model (draft)

Logical schema for Phases 0–7. This is a design document, not a migration. Table names are snake_case Postgres.

Sensitive tables are marked **PII** or **health**. Those need stricter RLS.

---

## Organisation and access

### organisations
Single row in v1.

- id, name, legal_name, timezone, currency, created_at

### locations
- id, organisation_id, name, slug, address, phone, is_active, sort_order

### staff_profiles
- id (auth.uid), organisation_id, full_name, email, role (`owner` | `admin` | `instructor` | `reception`), is_active

### staff_location_access
- staff_id, location_id

### kiosk_devices
- id, location_id, label, pin_hash, last_unlocked_at, is_active

---

## Programs and ranks

### programs
- id, code (`little_tigers` | `children` | `youth` | `adults`), name, grading_group (`junior` | `senior`), min_age, max_age, sort_order

### belt_ranks
- id, program_id, name, sort_order, next_belt_id (nullable for terminal rank), default_grading_fee_cents, is_active

### membership_products
- id, name, billing_period, default_amount_cents, is_active

### class_templates
- id, location_id, program_id, weekday, start_time, end_time, label, instructor_staff_id, is_active

### class_occurrences
- id, class_template_id, location_id, program_id, starts_at, ends_at

---

## Families and people

### families
- id, label, notes, billing_contact_id, default_emergency_contact_id

### contacts **PII**
Guardians, billing payers, emergency contacts. A person may fill more than one role.

- id, family_id, first_name, last_name, email, phone, relationship, is_guardian, is_billing

### students **PII**
- id, family_id, location_id, program_id, current_belt_id, next_belt_id
- first_name, last_name, preferred_name, dob, email, phone
- photo_path, start_date
- membership_status (`active` | `on_leave` | `cancelled`)
- membership_product_id, payment_type (`direct_debit` | `cash_upfront` | `other`)
- leave_started_on, leave_expected_return_on, cancelled_on, cancellation_reason
- photo_consent (`granted` | `denied`)
- created_from_application_id

### student_emergency_contacts **PII**
- student_id, name, phone, relationship, is_override_of_family_default

### student_prior_experience
- student_id, style, time_practised, level_achieved

### student_health **health**
- student_id, medication, conditions, recent_or_ongoing_injury, has_alert

### student_exclusions **health**
- student_id, excluded (bool), source (`medical_practitioner` | `club` | `other`), details

---

## Curriculum

### curriculum_templates
- id, program_id, from_belt_id, to_belt_id, grading_fee_cents, version, is_published

### curriculum_sections
- id, template_id, title, sort_order

### curriculum_items
- id, section_id, label, is_signature_row, sort_order

### student_curricula
Issued snapshot. Item copy stored as JSONB so template edits do not rewrite history.

- id, student_id, template_id, status (`not_issued` | `issued` | `in_progress` | `ready_for_grading` | `archived`)
- issued_at, issued_by, reissued_from_id, snapshot jsonb, pdf_path, last_grading_date

---

## Attendance

### attendance_records
- id, student_id, occurrence_id, location_id, program_id, checked_in_at, source (`kiosk` | `staff`), recorded_by

Unique (student_id, occurrence_id).

---

## Grading

### grading_events
- id, grading_group, event_date, title, location_id (nullable = all dojangs), status (`draft` | `open` | `committed` | `cancelled`)

### grading_candidates
- id, event_id, student_id, from_belt_id, to_belt_id, grading_fee_cents, payment_id
- result (`pending` | `pass` | `fail` | `absent` | `withdrawn`)
- notes

### grading_results (history, immutable after commit)
- id, student_id, event_id, from_belt_id, to_belt_id, result, committed_at, committed_by

---

## Payments

### payments
- id, family_id, student_id (nullable), kind (`membership` | `grading` | `merchandise` | `other`)
- amount_cents, due_on, paid_on, method (`cash` | `transfer` | `direct_debit` | `card` | `other`)
- status (`due` | `paid` | `overdue` | `waived`)
- memo, created_by

Overdue can be computed (`status != paid` and `due_on < today`) rather than stored, then written back by a daily job if convenient for indexes.

---

## Onboarding and waivers

### waiver_versions
- id, code (`liability` | `medical` | `photo` | `guardian`), version, body_markdown, effective_from, is_current

### applications
- id, status (`submitted` | `under_review` | `approved` | `rejected` | `withdrawn`)
- payload jsonb (form snapshot)
- location_id, program_id, membership_product_id
- submitted_at, reviewed_by, reviewed_at, review_notes
- resulting_student_id, resulting_family_id

### waivers
- id, application_id, student_id (filled on approval)
- signer_name, signer_role (`adult_student` | `guardian`), signed_at, ip, user_agent
- photo_consent, pdf_path

### waiver_signatures
- waiver_id, waiver_version_id, accepted (bool)

---

## Work management

### tasks
- id, title, description, priority (`low` | `medium` | `high` | `urgent`)
- status (`backlog` | `in_progress` | `completed` | `archived`)
- assignee_id, due_on, location_id, related_student_id, created_by, sort_order

### notifications
- id, type, severity, title, body, student_id, payment_id, application_id
- is_read, snoozed_until, created_at

---

## Communications

### email_templates
- id, slug, name, subject, body_html, merge_fields

### email_sends
- id, template_id, audience_query jsonb, created_by, created_at, status

### email_recipients
- id, send_id, contact_email, student_id, family_id, status (`queued` | `sent` | `failed` | `bounced`)

### letter_templates
- id, slug, name, body, merge_fields

### letter_documents
- id, template_id, student_id, family_id, pdf_path, created_by, created_at, emailed_in_send_id

---

## Audit

### audit_events
- id, actor_id, entity_type, entity_id, action, before jsonb, after jsonb, created_at

Use for belt changes, membership status, grading commit, payment edits, application decisions, waiver views if required.

---

## Index and rule notes

- Student search: trigram index on `lower(first_name || ' ' || last_name)`
- Inactivity job: active students whose `max(attendance.checked_in_at)` is null or older than 14 days, excluding new students with `start_date` within 14 days unless the studio wants those flagged too (confirm)
- Grading auto-add: `student_curricula.status = ready_for_grading` and `students.membership_status != cancelled` and `programs.grading_group = event.grading_group`
- Next belt is stored for display but should be recomputed from `belt_ranks.next_belt_id` when a promotion commits
- Never put `student_health` into PDF curriculum render queries
