# Database Design

## Fee Management SaaS — MVP

**Database:** PostgreSQL  
**ORM:** Prisma  
**Version:** 0.1

## 1. Design rules

- Shared database and schema; institute-owned records carry `institute_id`.
- Validate tenant membership before any data access.
- Use `Decimal @db.Decimal(12, 2)` for amounts.
- Use UTC timestamps; store institute timezone for billing and reminder scheduling.
- Use enums for stable lifecycle/status fields; use lookup tables if values need admin editing.
- Prefer archival/status changes over hard deletion for financial/student records.
- Audit important financial and administrative actions.
- Use idempotency keys for invoice generation, payment gateway events and message sends.

## 2. Entity groups

### Identity and tenancy

- `User`
- `Institute`
- `InstituteMember`
- `AuditLog`

### Student operations

- `Student`
- `Guardian`
- `StudentGuardian`
- `Batch`
- `BatchEnrollment`

### Fees and payments

- `FeePlan`
- `FeePlanItem` (optional if fee is a single amount initially)
- `StudentFeeAssignment`
- `Invoice`
- `InvoiceItem`
- `Payment`
- `PaymentAllocation`
- `Receipt`
- `Adjustment` (or credit note model)

### Messaging

- `CommunicationPreference`
- `ConsentRecord`
- `ReminderRule`
- `ReminderJob`
- `MessageLog`
- `WhatsAppAccount` (for provider account/number per institute, if supported)

### SaaS operations

- `SaaSPlan`
- `SaaSSubscription`
- `UsageRecord`

## 3. Relationship summary

```mermaid
erDiagram
    USER ||--o{ INSTITUTE_MEMBER : membership
    INSTITUTE ||--o{ INSTITUTE_MEMBER : has
    INSTITUTE ||--o{ STUDENT : owns
    STUDENT ||--o{ STUDENT_GUARDIAN : linked
    GUARDIAN ||--o{ STUDENT_GUARDIAN : linked
    INSTITUTE ||--o{ BATCH : owns
    STUDENT ||--o{ BATCH_ENROLLMENT : enrolls
    BATCH ||--o{ BATCH_ENROLLMENT : contains
    FEE_PLAN ||--o{ STUDENT_FEE_ASSIGNMENT : assigned
    STUDENT ||--o{ STUDENT_FEE_ASSIGNMENT : has
    STUDENT ||--o{ INVOICE : billed
    INVOICE ||--o{ INVOICE_ITEM : contains
    PAYMENT ||--o{ PAYMENT_ALLOCATION : allocates
    INVOICE ||--o{ PAYMENT_ALLOCATION : receives
    GUARDIAN ||--o{ MESSAGE_LOG : receives
    INVOICE ||--o{ REMINDER_JOB : reminder
    INSTITUTE ||--o{ SAAS_SUBSCRIPTION : subscribes
    SAAS_PLAN ||--o{ SAAS_SUBSCRIPTION : plan
```

## 4. Prisma schema starter

The maintained Prisma schema is [`packages/db/prisma/schema.prisma`](../packages/db/prisma/schema.prisma). It uses Prisma ORM 7 and PostgreSQL; connection and migration settings live in `packages/db/prisma.config.ts`. This is a core starter schema, not a complete production migration. Add validation and provider-specific fields as the implementation evolves.

## 5. Important implementation notes

1. The schema is a starting point. Validate relation consistency with `pnpm --filter @repo/db exec prisma validate` before creating migrations.
2. Add tenant IDs to related entities where needed for stronger composite tenant constraints, and validate that linked student, batch, invoice, guardian and payment all belong to the same institute.
3. The simple unique invoice constraint assumes one invoice per student per billing period. If students can have multiple fee assignments/batches billed separately, add an invoice-generation key or assignment-level billing model.
4. For payment allocation, enforce amount limits in a transaction and add reconciliation logic.
5. Invoice status and balance should be recalculated from successful allocations and adjustments; `OVERDUE` is a derived condition.
6. `PaymentStatus.SUCCEEDED` should be set for manual payments only after authorized staff confirmation; keep a record of who recorded it.
7. Add `Receipt` as a dedicated model if receipt numbering, reprints, voids or external receipt references need formal tracking.
8. Store consent evidence and WhatsApp provider account/number configuration according to provider requirements.
9. Consider PostgreSQL Row-Level Security after the application tenant context and connection strategy are stable.

## 6. Indexing priorities

- `Student(instituteId, status, fullName)`
- `Invoice(instituteId, status, dueDate)`
- `Invoice(instituteId, studentId, billingPeriod)`
- `Payment(instituteId, receivedAt, status)`
- `ReminderJob(status, scheduledAt)`
- `MessageLog(instituteId, status, createdAt)`
- `InstituteMember(userId, status)`

## 7. Data retention and privacy

- Collect only data needed to operate the service.
- Restrict student and guardian contact data to authorized institute users.
- Avoid Aadhaar and unnecessary sensitive information.
- Define backup, retention, export and deletion policies.
- Do not log full payment credentials, access tokens or message content unnecessarily.
- Establish appropriate privacy notices, processor/vendor agreements and applicable legal compliance before commercial launch.
