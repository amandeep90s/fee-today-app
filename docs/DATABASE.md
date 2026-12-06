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

This is a core starter schema, not a complete production migration. Add indexes, relation names, validation and provider-specific fields as the implementation evolves.

```prisma
generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

enum UserStatus {
  ACTIVE
  INVITED
  SUSPENDED
}

enum InstituteStatus {
  ACTIVE
  TRIAL
  SUSPENDED
  CLOSED
}

enum MemberRole {
  OWNER
  ADMIN
  ACCOUNTANT
  TEACHER
}

enum StudentStatus {
  ACTIVE
  INACTIVE
  ARCHIVED
}

enum EnrollmentStatus {
  ACTIVE
  PAUSED
  COMPLETED
  WITHDRAWN
}

enum FeeFrequency {
  MONTHLY
  QUARTERLY
  YEARLY
  ONE_TIME
  CUSTOM
}

enum InvoiceStatus {
  DRAFT
  ISSUED
  PARTIALLY_PAID
  PAID
  OVERDUE
  VOID
}

enum PaymentMethod {
  CASH
  UPI_MANUAL
  BANK_TRANSFER
  ONLINE_GATEWAY
  OTHER
}

enum PaymentStatus {
  PENDING
  SUCCEEDED
  FAILED
  CANCELLED
  REFUNDED
  PARTIALLY_REFUNDED
}

enum ReminderStatus {
  SCHEDULED
  QUEUED
  SENT
  CANCELLED
  FAILED
}

enum MessageStatus {
  ACCEPTED
  SENT
  DELIVERED
  READ
  FAILED
}

enum SubscriptionStatus {
  TRIAL
  ACTIVE
  PAST_DUE
  CANCELLED
  EXPIRED
}

model User {
  id            String           @id @default(uuid())
  email         String           @unique
  passwordHash  String?
  fullName      String
  status        UserStatus       @default(ACTIVE)
  emailVerifiedAt DateTime?
  createdAt     DateTime         @default(now())
  updatedAt     DateTime         @updatedAt

  memberships   InstituteMember[]
  auditLogs     AuditLog[]       @relation("AuditActor")
}

model Institute {
  id            String           @id @default(uuid())
  name          String
  slug          String           @unique
  status        InstituteStatus  @default(TRIAL)
  phone         String?
  email         String?
  address       String?
  city          String?
  state         String?
  country       String           @default("IN")
  timezone      String           @default("Asia/Kolkata")
  currency      String           @default("INR")
  createdAt     DateTime         @default(now())
  updatedAt     DateTime         @updatedAt

  members       InstituteMember[]
  students      Student[]
  guardians     Guardian[]
  batches       Batch[]
  feePlans      FeePlan[]
  feeAssignments StudentFeeAssignment[]
  invoices      Invoice[]
  payments      Payment[]
  reminderRules ReminderRule[]
  reminderJobs  ReminderJob[]
  messageLogs   MessageLog[]
  auditLogs     AuditLog[]
  subscription  SaaSSubscription?

  @@index([status])
}

model InstituteMember {
  id            String       @id @default(uuid())
  instituteId   String
  userId        String
  role          MemberRole   @default(ADMIN)
  status        UserStatus   @default(ACTIVE)
  createdAt     DateTime     @default(now())

  institute     Institute    @relation(fields: [instituteId], references: [id], onDelete: Restrict)
  user          User         @relation(fields: [userId], references: [id], onDelete: Restrict)

  @@unique([instituteId, userId])
  @@index([userId, status])
}

model Student {
  id              String        @id @default(uuid())
  instituteId     String
  admissionNumber String
  fullName        String
  phone           String?
  email           String?
  joinedAt        DateTime?
  status          StudentStatus @default(ACTIVE)
  notes           String?
  createdAt       DateTime      @default(now())
  updatedAt       DateTime      @updatedAt
  archivedAt      DateTime?

  institute       Institute     @relation(fields: [instituteId], references: [id], onDelete: Restrict)
  guardians       StudentGuardian[]
  enrollments     BatchEnrollment[]
  feeAssignments StudentFeeAssignment[]
  invoices        Invoice[]

  @@unique([instituteId, admissionNumber])
  @@index([instituteId, fullName])
  @@index([instituteId, status])
}

model Guardian {
  id            String       @id @default(uuid())
  instituteId   String
  fullName      String
  phone         String
  email         String?
  createdAt     DateTime     @default(now())
  updatedAt     DateTime     @updatedAt

  institute     Institute    @relation(fields: [instituteId], references: [id], onDelete: Restrict)
  students      StudentGuardian[]
  preferences   CommunicationPreference?
  consent       ConsentRecord[]
  messageLogs   MessageLog[]

  @@index([instituteId, phone])
}

model StudentGuardian {
  id            String    @id @default(uuid())
  studentId     String
  guardianId    String
  relationship  String?
  isPrimary     Boolean   @default(false)

  student       Student   @relation(fields: [studentId], references: [id], onDelete: Restrict)
  guardian      Guardian  @relation(fields: [guardianId], references: [id], onDelete: Restrict)

  @@unique([studentId, guardianId])
  @@index([guardianId])
}

model Batch {
  id            String       @id @default(uuid())
  instituteId   String
  name          String
  subject       String?
  status        StudentStatus @default(ACTIVE)
  createdAt     DateTime     @default(now())
  updatedAt     DateTime     @updatedAt

  institute     Institute    @relation(fields: [instituteId], references: [id], onDelete: Restrict)
  enrollments   BatchEnrollment[]

  @@unique([instituteId, name])
  @@index([instituteId, status])
}

model BatchEnrollment {
  id            String           @id @default(uuid())
  studentId     String
  batchId       String
  startDate     DateTime         @default(now())
  endDate       DateTime?
  status        EnrollmentStatus  @default(ACTIVE)

  student       Student          @relation(fields: [studentId], references: [id], onDelete: Restrict)
  batch         Batch            @relation(fields: [batchId], references: [id], onDelete: Restrict)
  feeAssignments StudentFeeAssignment[]

  @@unique([studentId, batchId, startDate])
  @@index([batchId, status])
}

model FeePlan {
  id            String        @id @default(uuid())
  instituteId   String
  name          String
  amount        Decimal       @db.Decimal(12, 2)
  frequency     FeeFrequency  @default(MONTHLY)
  dueDay        Int           @default(5)
  currency      String        @default("INR")
  active        Boolean       @default(true)
  createdAt     DateTime      @default(now())
  updatedAt     DateTime      @updatedAt

  institute     Institute     @relation(fields: [instituteId], references: [id], onDelete: Restrict)
  assignments   StudentFeeAssignment[]

  @@unique([instituteId, name])
  @@index([instituteId, active])
}

model StudentFeeAssignment {
  id              String       @id @default(uuid())
  instituteId     String
  studentId       String
  batchEnrollmentId String?
  feePlanId       String
  customAmount    Decimal?     @db.Decimal(12, 2)
  discountAmount  Decimal      @default(0) @db.Decimal(12, 2)
  effectiveFrom   DateTime
  effectiveTo     DateTime?
  active          Boolean      @default(true)
  createdAt       DateTime     @default(now())

  institute       Institute    @relation(fields: [instituteId], references: [id], onDelete: Restrict)
  student         Student      @relation(fields: [studentId], references: [id], onDelete: Restrict)
  enrollment      BatchEnrollment? @relation(fields: [batchEnrollmentId], references: [id], onDelete: Restrict)
  feePlan         FeePlan      @relation(fields: [feePlanId], references: [id], onDelete: Restrict)

  @@index([instituteId, active, effectiveFrom])
  @@index([studentId, active])
}

model Invoice {
  id              String        @id @default(uuid())
  instituteId     String
  studentId       String
  invoiceNumber   String
  billingPeriod   DateTime
  issueDate       DateTime      @default(now())
  dueDate         DateTime
  subtotal        Decimal       @db.Decimal(12, 2)
  discountAmount  Decimal       @default(0) @db.Decimal(12, 2)
  totalAmount     Decimal       @db.Decimal(12, 2)
  status          InvoiceStatus @default(ISSUED)
  notes           String?
  createdAt       DateTime      @default(now())
  updatedAt       DateTime      @updatedAt

  institute       Institute     @relation(fields: [instituteId], references: [id], onDelete: Restrict)
  student         Student       @relation(fields: [studentId], references: [id], onDelete: Restrict)
  items           InvoiceItem[]
  allocations     PaymentAllocation[]
  reminderJobs    ReminderJob[]

  @@unique([instituteId, invoiceNumber])
  @@unique([instituteId, studentId, billingPeriod])
  @@index([instituteId, status, dueDate])
  @@index([studentId, billingPeriod])
}

model InvoiceItem {
  id            String   @id @default(uuid())
  invoiceId     String
  description   String
  quantity      Decimal  @default(1) @db.Decimal(10, 2)
  unitAmount    Decimal  @db.Decimal(12, 2)
  totalAmount   Decimal  @db.Decimal(12, 2)

  invoice       Invoice  @relation(fields: [invoiceId], references: [id], onDelete: Restrict)

  @@index([invoiceId])
}

model Payment {
  id              String        @id @default(uuid())
  instituteId     String
  paymentNumber   String
  amount          Decimal       @db.Decimal(12, 2)
  currency        String        @default("INR")
  method          PaymentMethod
  status          PaymentStatus @default(SUCCEEDED)
  receivedAt      DateTime      @default(now())
  reference       String?
  provider        String?
  providerPaymentId String?
  idempotencyKey String?
  recordedByUserId String?
  notes           String?
  createdAt       DateTime      @default(now())
  updatedAt       DateTime      @updatedAt

  institute       Institute    @relation(fields: [instituteId], references: [id], onDelete: Restrict)
  allocations     PaymentAllocation[]

  @@unique([instituteId, paymentNumber])
  @@unique([provider, providerPaymentId])
  @@unique([instituteId, idempotencyKey])
  @@index([instituteId, receivedAt, status])
}

model PaymentAllocation {
  id            String   @id @default(uuid())
  paymentId     String
  invoiceId     String
  amount        Decimal  @db.Decimal(12, 2)
  createdAt     DateTime @default(now())

  payment       Payment  @relation(fields: [paymentId], references: [id], onDelete: Restrict)
  invoice       Invoice  @relation(fields: [invoiceId], references: [id], onDelete: Restrict)

  @@unique([paymentId, invoiceId])
  @@index([invoiceId])
}

model ReminderRule {
  id            String    @id @default(uuid())
  instituteId   String
  name          String
  daysOffset    Int
  enabled       Boolean   @default(true)
  templateName  String
  channel       String    @default("WHATSAPP")
  createdAt     DateTime  @default(now())

  institute     Institute @relation(fields: [instituteId], references: [id], onDelete: Restrict)

  @@index([instituteId, enabled])
}

model ReminderJob {
  id            String         @id @default(uuid())
  instituteId   String
  invoiceId     String
  guardianId    String?
  scheduledAt   DateTime
  status        ReminderStatus @default(SCHEDULED)
  idempotencyKey String        @unique
  attempts      Int            @default(0)
  lastError     String?
  createdAt     DateTime       @default(now())
  updatedAt     DateTime       @updatedAt

  institute     Institute      @relation(fields: [instituteId], references: [id], onDelete: Restrict)
  invoice       Invoice        @relation(fields: [invoiceId], references: [id], onDelete: Restrict)

  @@index([status, scheduledAt])
  @@index([instituteId, invoiceId])
}

model CommunicationPreference {
  id            String   @id @default(uuid())
  guardianId    String   @unique
  whatsappOptIn Boolean  @default(false)
  emailOptIn    Boolean  @default(false)
  optedInAt     DateTime?
  optedOutAt    DateTime?
  source         String?
  updatedAt      DateTime @updatedAt

  guardian      Guardian @relation(fields: [guardianId], references: [id], onDelete: Restrict)
}

model ConsentRecord {
  id            String   @id @default(uuid())
  guardianId    String
  channel       String
  action        String
  source        String?
  recordedAt    DateTime @default(now())
  notes         String?

  guardian      Guardian @relation(fields: [guardianId], references: [id], onDelete: Restrict)

  @@index([guardianId, channel, recordedAt])
}

model MessageLog {
  id              String        @id @default(uuid())
  instituteId     String
  guardianId      String?
  invoiceId       String?
  channel         String
  templateName    String?
  provider        String?
  providerMessageId String?
  status          MessageStatus  @default(ACCEPTED)
  cost            Decimal?       @db.Decimal(12, 4)
  currency        String         @default("INR")
  sentAt          DateTime?
  deliveredAt     DateTime?
  readAt          DateTime?
  failedAt        DateTime?
  failureReason   String?
  createdAt       DateTime       @default(now())

  institute       Institute      @relation(fields: [instituteId], references: [id], onDelete: Restrict)
  guardian        Guardian?      @relation(fields: [guardianId], references: [id], onDelete: Restrict)

  @@unique([provider, providerMessageId])
  @@index([instituteId, status, createdAt])
  @@index([invoiceId])
}

model SaaSPlan {
  id              String   @id @default(uuid())
  name            String   @unique
  monthlyPrice    Decimal  @db.Decimal(12, 2)
  maxStudents     Int
  maxStaff        Int
  monthlyMessages Int
  active          Boolean  @default(true)
  createdAt       DateTime @default(now())

  subscriptions   SaaSSubscription[]
}

model SaaSSubscription {
  id            String             @id @default(uuid())
  instituteId   String             @unique
  planId        String
  status        SubscriptionStatus @default(TRIAL)
  trialEndsAt   DateTime?
  currentPeriodStart DateTime?
  currentPeriodEnd   DateTime?
  cancelledAt   DateTime?
  createdAt     DateTime           @default(now())
  updatedAt     DateTime           @updatedAt

  institute     Institute          @relation(fields: [instituteId], references: [id], onDelete: Restrict)
  plan          SaaSPlan           @relation(fields: [planId], references: [id], onDelete: Restrict)
}

model AuditLog {
  id            String   @id @default(uuid())
  instituteId   String?
  actorUserId   String?
  action        String
  entityType    String
  entityId      String?
  metadata      Json?
  ipAddress     String?
  createdAt     DateTime @default(now())

  institute     Institute? @relation(fields: [instituteId], references: [id], onDelete: Restrict)
  actor         User?      @relation("AuditActor", fields: [actorUserId], references: [id], onDelete: Restrict)

  @@index([instituteId, createdAt])
  @@index([entityType, entityId])
}
```

## 5. Important implementation notes

1. The schema above is a starting point. Validate relation consistency and run `prisma validate` before using it in migrations.
2. `Batch.status` should ideally have its own `BatchStatus` enum instead of reusing `StudentStatus`.
3. Add tenant IDs to related entities where needed for stronger composite tenant constraints, and validate that linked student, batch, invoice, guardian and payment all belong to the same institute.
4. The simple unique invoice constraint assumes one invoice per student per billing period. If students can have multiple fee assignments/batches billed separately, add an invoice-generation key or assignment-level billing model.
5. For payment allocation, enforce amount limits in a transaction and add reconciliation logic.
6. Invoice status and balance should be recalculated from successful allocations and adjustments; `OVERDUE` is a derived condition.
7. `PaymentStatus.SUCCEEDED` should be set for manual payments only after authorized staff confirmation; keep a record of who recorded it.
8. Add `Receipt` as a dedicated model if receipt numbering, reprints, voids or external receipt references need formal tracking.
9. Store consent evidence and WhatsApp provider account/number configuration according to provider requirements.
10. Consider PostgreSQL Row-Level Security after the application tenant context and connection strategy are stable.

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
