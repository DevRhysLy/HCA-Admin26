# Stakeholder questions

These are the questions I would ask in a kickoff before locking schema and estimates. The development plan already states assumptions where the brief was silent. Answers here override those assumptions.

Please answer in whatever form is easiest. “Not decided” is a valid answer and will be treated as a product decision to make, not as a blocker for unrelated modules.

---

## 1. Studio and rollout

1. What is the official studio name and legal entity name to put on waivers, letters, and emails?
2. How many dojangs are in scope for launch, and what are their names/addresses?
3. How many active students, on-leave students, and staff users today?
4. Is this Australia-based (currency AUD, privacy law, timezone)? If not, where?
5. Is there an existing system or spreadsheet to migrate, or is this a clean start?
6. Who is the product owner for weekly decisions — one person or a committee?
7. What is the hard date, if any, you want this live (for example, before a specific grading)?

---

## 2. Users and access

8. Confirm: parents and students do **not** get logins in v1, except the public enrolment form. Correct?
9. What staff roles exist today (owner, manager, instructor, reception)? Who may see medical notes? Who may take payments? Who may send bulk email?
10. Should instructors be limited to their own dojang?
11. For the reception tablet: is it one shared iPad/Android per location, always on, used only for check-in?
12. How should a student identify themselves at the kiosk — name search, photo grid, PIN, QR card, or a mix?
13. Do you need a “guest train at another dojang” flow on day one?

---

## 3. Programs, ages, and belts

14. What are the age ranges (or belt rules) for Little Tigers, Children, Youth, and Adults?
15. Can a student be in two programs at once, or is it always one?
16. Please list the belt / kup / dan order **per program**, including any Little Tigers stripes or unique junior ranks.
17. What is the default grading fee per belt, and does it differ by program or location?
18. Who is allowed to change a student’s belt outside a grading event?
19. Black belt: is that a normal next-belt step, or a separate application process from the start?

---

## 4. Families and contacts

20. Is billing always one payer per family, even if two parents train?
21. Should a training parent appear as a student in the same family as their children?
22. Can emergency contact differ per child, or is family-level enough?
23. Do you need a second emergency contact?
24. Are there non-parent bill payers (grandparents, split families, third-party sponsors)?

---

## 5. Memberships and money

25. What are the actual membership products (for example weekly kids, adult monthly, family plan, term prepay, trial, casual)?
26. How do family discounts work — percentage, capped, youngest-free, something else?
27. Direct debit: is a provider already in use (Ezidebit, GoCardless, Stripe, bank file)? Keep it outside the app for MVP?
28. For cash/upfront, do you need receipts, or is a staff tick-box enough for now?
29. Should On Leave pause billing, and who is responsible for recording that?
30. What makes a payment “overdue” in your current process — 1 day, 7 days, one cycle?
31. Are grading fees collected before the event, on the night, or either?

---

## 6. Classes and attendance

32. Please provide the weekly timetable per location (day, time, program, instructor if relevant).
33. Can a student check into a class that is not their primary program (for example a Youth student in Adults)?
34. Should late check-in be allowed after class ends, and for how long?
35. Do you want absences recorded, or only check-ins (presence)?
36. Is 14 days without training the correct inactivity window for all programs, including Little Tigers?
37. Should cancelled members remain searchable for history but hidden from kiosk?

---

## 7. Curriculum sheets

38. Who authors the technique lists today, and can we get one sample sheet per program?
39. How many signature columns does a sheet need (student, instructor, examiner, parent)?
40. When staff mark “In progress”, is that a real step they will use, or should Issued stay until Ready for grading?
41. After a pass, should the next sheet auto-print / auto-issue, or wait for staff?
42. After a fail, do they keep the same sheet or get a reissue by default?
43. Confirm medical details must **not** appear on the printed floor sheet.

---

## 8. Grading nights

44. How often are gradings, and are Junior and Senior always on the same day or separate days?
45. Is there one combined event for all dojangs, or do you ever run a location-only grading?
46. Who sits at the laptop on the night — one admin committing results?
47. Do you need examiner names, scores, or only pass/fail?
48. Should students with unpaid grading fees still appear, appear flagged, or be hidden until paid?
49. “Pass all” — should it skip people marked absent/withdrawn, and require a typed confirmation?

---

## 9. Onboarding, photos, waivers

50. Where will the enrolment link live — website, QR at reception, both?
51. Can one form submit multiple children in the same family, or one child per submission?
52. Trials: is there a trial membership, and should trials use the same waiver?
53. Confirm: staff **must** add a profile photo before a curriculum sheet can be issued. Is that still wanted if it delays a child’s first class sheet?
54. Photo/video consent: if declined, should the kiosk hide the photo and should marketing emails exclude them?
55. Who supplies the legal waiver wording, and is it different for adults vs minors?
56. Typed name + checkbox, or drawn signature on a phone/tablet?
57. At what age is guardian consent required? (Typically under 18.)

---

## 10. Email and letters

58. What domain should mail come from (`studio@…`)? Is DNS access available for SPF/DKIM?
59. Who is allowed to send to “all members”?
60. Do you currently use Mailchimp, Gmail, or something else we should replace rather than run in parallel?
61. For letters: do you have Word/PDF letterheads we must match?
62. Camp permission slips and black belt applications: can you attach current versions?
63. Should emailed letters also store a PDF on the student file automatically?

---

## 11. Dashboard and tasks

64. Is the kanban for the whole organisation or per dojang?
65. Do tasks need assignees and due dates, or is title/description/priority enough as specified?
66. Who uses it — managers only, or every instructor?
67. Any existing task process (whiteboard, group chat) this must replace on day one?

---

## 12. Look, devices, and operations

68. Brand colours, logo (transparent PNG), and any dojang-specific logos?
69. Devices: staff on laptop/desktop, kiosk on tablet. Any phone use expected?
70. Printer at each reception for curriculum sheets?
71. Do you need offline support if the internet drops at reception, or is “wait for wifi” acceptable?
72. Preferred language for the UI (Australian English assumed).

---

## 13. Scope cuts

If we need to hit a date, which of these can wait until after first live use?

- Digital enrolment / waivers
- Bulk email
- Letter templates
- Kanban
- Statistics charts (keep simple counts)
- Family merge tools
- Stripe / direct debit
- Profile photos
- CSV import of old students

Please mark each as **must have**, **should have**, or **can wait**.
