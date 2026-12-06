# Product Requirements Document (PRD)
## Fee Management SaaS for Coaching Centres — MVP

**Working product name:** FeeFlow (placeholder; validate branding/domain before use)  
**Version:** 0.1  
**Status:** MVP definition  
**Initial market:** Pathankot and nearby towns, Punjab, India  
**Primary customer:** Small tuition and coaching centres with approximately 30–300 active students  
**Product format:** Responsive web application / PWA

## 1. Product vision

Help small coaching centres manage student fee records, collections, outstanding dues and parent reminders from one simple mobile-friendly system—without relying on notebooks, scattered spreadsheets or manual follow-up calls.

## 2. Problem statement

Small centres commonly:
- Record student and fee details in notebooks or Excel.
- Spend time identifying unpaid fees and contacting parents.
- Have difficulty tracking partial payments, discounts and payment history.
- Issue handwritten receipts or lack consistent receipts.
- Lack a clear month-end collection and outstanding report.

## 3. MVP goals

1. A centre owner can set up an institute and import students quickly.
2. Staff can create and track monthly fee invoices.
3. Payments can be recorded accurately, including partial and cash payments.
4. Owners can see collected, pending and overdue amounts.
5. The system can schedule reminders and send them through an approved WhatsApp provider when configured.
6. Each centre's data is isolated from every other centre.
7. The product is simple enough for a non-technical owner to use on a phone.

## 4. Non-goals for MVP

- Native Android/iOS apps.
- Full accounting, GST ledger or payroll.
- Exam management, learning management or online classes.
- Advanced CRM, marketing campaigns or bulk promotional messaging.
- Complex multi-branch analytics.
- Automated recurring SaaS subscription collection.
- Parent accounts and a full parent portal (a secure payment/receipt page may be added).
- AI prediction or chatbot functionality.

## 5. Personas and roles

### Institute Owner
- Creates and configures the institute.
- Manages staff, students, batches, fee plans and invoices.
- Records or reviews payments.
- Views reports and subscription status.
- Configures reminder preferences.

### Institute Admin / Accountant
- Manages student records and fee collection within assigned institute.
- May view reports.
- Cannot manage SaaS platform settings or other institutes.

### Teacher (optional MVP role)
- Views assigned batches and students.
- May mark attendance if attendance is included in the pilot.
- Does not view payment data unless explicitly granted.

### Parent / Guardian
- Receives fee reminders and receipts.
- Can open a secure invoice/payment page if online payment is enabled.
- Does not need an account for MVP.

### SaaS Platform Admin
- Manages institutes, support cases, plan configuration and platform status.
- Access to tenant data should be limited, audited and used only for support/operations.

## 6. MVP functional requirements

### 6.1 Authentication and institute setup
- Register and sign in with email/password; email verification and password reset should be supported.
- Create an institute with name, address/locality, timezone, contact details and currency.
- The creating user becomes the institute owner.
- Users can belong to multiple institutes in future; active institute context must be explicit.
- Institute staff invitations are optional for initial pilot but the data model should support memberships and roles.

### 6.2 Student and guardian management
- Create, view, edit, archive and search students.
- Store admission number, name, status, optional phone, joining date and notes.
- Store guardian name, phone and messaging preference separately.
- Link one or more guardians to a student; support siblings sharing a guardian.
- Prevent duplicate admission numbers within an institute.
- Import students from CSV/XLSX with preview, validation and error report.
- Do not collect Aadhaar or unnecessary sensitive student data.

### 6.3 Batch and enrollment
- Create batches with name, subject/course, teacher (optional), schedule (optional) and status.
- Enroll students into batches.
- A student may be enrolled in multiple batches.
- Record enrollment start/end dates and status.

### 6.4 Fee plans and student fee assignment
- Define monthly or custom fee amount, currency, billing day/due date, effective dates and optional description.
- Assign a fee plan to an enrollment or student.
- Allow a student-specific override, discount or scholarship with reason and audit trail.
- Changes to a fee plan must not silently alter already-issued invoices.

### 6.5 Invoice generation
- Generate invoices for a billing period from active fee assignments.
- Invoice includes unique number, student, billing period, issue date, due date, line items, total, adjustment and balance.
- Generation must be idempotent: repeated runs must not create duplicate invoices for the same student/fee assignment/period.
- Support manual invoice creation and cancellation with a reason.
- Invoice statuses: draft, issued, partially_paid, paid, overdue, void.
- Overdue is derived from due date and outstanding balance; avoid relying on a stale status alone.

### 6.6 Payment collection
- Record cash, bank transfer, UPI/manual and online gateway payments.
- Support partial payments and one payment allocated across one or more invoices if needed.
- Store amount, method, received time, reference, recorded by and status.
- Online payment status must be confirmed using verified gateway webhook events—not a browser redirect alone.
- Payment edits, reversals and refunds must be audited.
- Generate receipt number and downloadable/printable receipt after confirmed payment.

### 6.7 Dashboard and reports
- Dashboard metrics: active students, invoices issued this period, collected this period, outstanding and overdue totals.
- Pending/overdue list filterable by batch, billing period and due date.
- Monthly collection report.
- Export student, invoice and collection records to CSV/XLSX.
- All totals must respect institute scope and selected period.

### 6.8 Reminders and messaging
- Configure reminder offsets (e.g. before due date, on due date, after due date).
- Queue reminder jobs rather than sending from a request handler.
- Before sending, re-check invoice balance, guardian contact, consent/opt-in, institute status and duplicate-send guard.
- Use approved WhatsApp templates and the official WhatsApp Business Platform or a compliant provider.
- Track queued, sent, delivered, read (when available), failed and cancelled statuses.
- Support retry with backoff for transient errors; do not endlessly retry permanent failures.
- Record provider message ID and cost when available.
- Provide manual reminder preview/send action subject to provider rules.
- Email or in-app reminder fallback can be added later.

### 6.9 SaaS administration and plans
- Platform admin can view and suspend institutes, configure plans and support onboarding.
- Plans may limit active students, staff seats or monthly messages.
- Track plan, subscription status, trial dates and usage.
- Student fee invoices and SaaS subscription invoices are separate concepts.

## 7. Business rules

- All tenant-owned records belong to exactly one institute.
- A user can access institute data only through an active membership and permission.
- Monetary values use decimal precision, never floating point.
- Invoice totals are snapshots of the fee configuration at issue time.
- Payment allocation cannot exceed available payment amount or invoice balance unless an explicit credit/refund flow exists.
- A paid invoice cannot receive another allocation without a controlled adjustment.
- Invoice generation and webhook processing are idempotent.
- Soft-deleted/archived students are excluded from future billing unless reactivated.
- Reminder messages must not reveal sensitive information to an unverified or wrong phone number.
- Parent phone numbers and consent are managed per guardian/contact, not just per student.

## 8. MVP acceptance criteria

- Owner can create an institute and add a student manually.
- Owner can import a sample spreadsheet and see row-level validation errors.
- Owner can create a batch, enroll a student and assign a fee plan.
- A monthly invoice can be generated once, with duplicate generation prevented.
- Owner can record full and partial cash payments and view remaining balance.
- Receipt is generated with a unique receipt number.
- Dashboard totals reconcile with invoice/payment records.
- A tenant user cannot access another institute's student, invoice or payment by changing an ID.
- Reminder job is queued, checks current balance before sending, and stores provider result.
- Failed reminder and webhook events can be inspected and safely retried.
- Data export is scoped to the institute.
- Basic audit events exist for important financial changes.

## 9. Suggested launch pricing (to validate)

- Starter: ₹499/month, up to 100 active students.
- Growth: ₹999/month, up to 300 active students.
- Pro: ₹1,499/month, up to 500 active students.

These are hypotheses, not confirmed market prices. Define message allowances and provider fees clearly; validate willingness to pay through pilots.

## 10. Success metrics

- Number of centres onboarded.
- Trial-to-paid conversion.
- Weekly active institute owners.
- Percentage of active students with fee records.
- Invoices generated and payments recorded per centre.
- Reminder delivery/failure rate.
- Time taken to onboard a centre.
- Monthly recurring revenue (MRR), churn and support time per customer.

## 11. Risks and mitigations

| Risk | Mitigation |
|---|---|
| Owners do not adopt another tool | Interview and pilot before building advanced features |
| Data import is difficult | Offer assisted onboarding and import preview |
| WhatsApp onboarding/template approval takes time | Keep manual collection usable; integrate messaging behind provider interface |
| Messaging costs reduce margin | Add plan quotas, usage tracking and cost transparency |
| Tenant data leakage | Tenant-aware authorization, tests and database constraints |
| Payment disputes or incorrect records | Immutable transaction history, allocations, audit and reconciliation |
| Scope expands to many business types | Focus on coaching centres for initial launch |

## 12. MVP release plan

1. Discovery: interview 10–15 centres; secure 2–3 pilot commitments.
2. Core: authentication, institute, students, guardians, batches and import.
3. Finance: fee plans, invoices, payments, allocations and receipts.
4. Operations: dashboard, reports, audit and exports.
5. Messaging: scheduler, provider integration, templates and delivery logs.
6. Pilot: onboard centres, observe usage, fix workflow issues and validate pricing.
