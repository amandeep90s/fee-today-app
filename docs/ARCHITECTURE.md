# Application Architecture
## Fee Management SaaS — MVP

**Version:** 0.1  
**Architecture style:** Modular monolith + background worker  
**Deployment target:** Cost-conscious cloud deployment; managed services where practical

## 1. Architecture principles

- Build a modular monolith first; avoid premature microservices.
- Multi-tenancy and tenant isolation are foundational.
- Keep payment and messaging providers behind interfaces/adapters.
- Use asynchronous jobs for reminders, reports and other slow work.
- Financial events must be auditable and idempotent.
- Prefer managed PostgreSQL and object storage to reduce operations burden.
- Design responsive/PWA-first; no native mobile app for MVP.

## 2. Technology stack

| Layer | Technology | Rationale |
|---|---|---|
| Monorepo | Turborepo + pnpm | Shared tooling and packages |
| Web | Next.js App Router + TypeScript | Responsive owner/staff portal |
| UI | Tailwind CSS + shadcn/ui | Accessible, consistent UI |
| Forms | React Hook Form + Zod | Client validation and typed schemas |
| API | NestJS + TypeScript | Modular REST backend |
| API docs | Swagger / OpenAPI | API discovery and integration |
| ORM | Prisma | Typed database access and migrations |
| Database | PostgreSQL | Relational integrity and transactions |
| Jobs | Redis + BullMQ | Scheduled and retryable work |
| Authentication | Secure session or JWT/refresh-token strategy | Choose one consistent approach |
| Payments | Razorpay or another RBI-compliant gateway partner | UPI/card/netbanking support as available |
| Messaging | Meta WhatsApp Cloud API or approved BSP | Official WhatsApp business messaging |
| Email | Transactional email provider | Verification, reset and system notices |
| Files | S3-compatible object storage | Imports, exports and generated reports |
| Monitoring | Structured logs + error monitoring | Production visibility |
| CI/CD | GitHub Actions | Test, build and deployment automation |

## 3. System context

```mermaid
flowchart LR
    Owner[Institute Owner / Staff] --> Web[Next.js PWA]
    Parent[Parent / Guardian] --> Public[Secure Invoice / Receipt Page]
    Web --> API[NestJS REST API]
    Public --> API
    API --> DB[(PostgreSQL)]
    API --> Queue[Redis / BullMQ]
    Worker[Worker Process] --> Queue
    Worker --> WhatsApp[WhatsApp Provider]
    Worker --> Email[Email Provider]
    API --> Pay[Payment Gateway]
    Pay --> Webhook[Payment Webhook]
    Webhook --> API
    WhatsApp --> MsgHook[Messaging Webhook]
    MsgHook --> API
    API --> Storage[Object Storage]
```

## 4. Application modules

### Identity & Access
- User registration, login, logout, email verification and password reset.
- Institute memberships and roles.
- Permission checks and active tenant selection.
- Session/token lifecycle and security events.

### Institutes
- Institute profile, timezone, locale and preferences.
- Onboarding state and subscription linkage.
- Institute-specific settings and numbering sequences.

### Students & Guardians
- Student profile, archive/reactivation and search.
- Guardian contacts, relationships and communication preferences.
- CSV/XLSX import with validation and import history.

### Academics
- Batches, courses/subjects and enrollment.
- Optional attendance in MVP; isolate it as a module so it can be deferred.

### Fees
- Fee plans, assignments, discounts and effective dates.
- Invoice generation and snapshots.
- Invoice status and outstanding balance calculation.

### Payments
- Manual payment recording.
- Gateway order/payment creation and webhook processing.
- Payment allocations, receipts, reversals and reconciliation.

### Notifications
- Reminder rules, scheduling and cancellation.
- Provider abstraction, template management and delivery tracking.
- Consent and message usage/cost tracking.

### Reports
- Dashboard aggregates, period reports and exports.
- Long-running exports may be queued.

### SaaS Administration
- Institute support, plan configuration, trials, subscription status and usage limits.
- Admin actions audited.

## 5. Request flow

1. Client sends request with authenticated identity.
2. API authentication guard validates session/token.
3. Tenant resolver obtains active institute context from trusted membership selection—not an arbitrary unvalidated header.
4. Authorization guard checks membership and role/permission.
5. DTO/schema validation runs.
6. Module service performs business rules.
7. Prisma query applies institute scope and transaction where needed.
8. API returns response DTO; sensitive fields are omitted.
9. Important changes emit audit events and/or queue asynchronous tasks.

## 6. Multi-tenant security

MVP uses shared database/shared schema with `institute_id` on tenant-owned tables.

Required controls:
- Every tenant-scoped query must be scoped by institute.
- Never trust `institute_id` supplied by the browser without membership validation.
- Prefer service/repository methods requiring a tenant context.
- Add composite unique constraints and indexes that include `institute_id`.
- Test cross-tenant access for every resource type.
- Consider PostgreSQL Row-Level Security as an additional defense-in-depth measure after carefully designing connection/session context.
- Platform admin access must be privileged, limited and audited.

## 7. Financial consistency

- Use PostgreSQL transactions for invoice generation, payment allocation and webhook processing.
- Use decimal database types and integer minor units at provider boundaries as appropriate.
- Store provider event IDs and enforce unique constraints for idempotency.
- Keep payment records immutable where practical; use reversal/refund records rather than destructive edits.
- Derive invoice balance from invoice total, successful allocations and approved adjustments.
- Keep invoice line items and fee values as issued snapshots.
- Use an outbox pattern if reliable event-to-job delivery becomes necessary; for MVP, transactional job creation and reconciliation may suffice.

## 8. Background job architecture

BullMQ queues:
- `invoice-generation`
- `fee-reminders`
- `message-send`
- `message-status-reconcile`
- `report-export`
- `subscription-usage`

Job requirements:
- Idempotency key.
- Retry policy with exponential backoff and max attempts.
- Dead-letter/failed-job visibility.
- Job payload contains identifiers, not unnecessary personal data.
- Worker re-checks current invoice balance, institute state and consent before sending.
- Rate limiting and provider throttling.
- Graceful shutdown and job recovery.

## 9. Provider abstraction

Example contracts:

```ts
interface WhatsAppProvider {
  sendTemplate(input: {
    to: string;
    templateName: string;
    language: string;
    parameters: string[];
    idempotencyKey: string;
  }): Promise<{
    providerMessageId: string;
    status: "accepted" | "failed";
  }>;
}

interface PaymentProvider {
  createPaymentLink(input: {
    amountMinor: number;
    currency: string;
    referenceId: string;
    customer: { name?: string; phone?: string; email?: string };
  }): Promise<{ providerReference: string; url: string }>;

  verifyWebhook(rawBody: Buffer, signature: string): boolean;
}
```

Do not assume every provider supports the same features. Keep provider-specific capabilities and error mapping inside adapters.

## 10. Suggested repository structure

```text
fee-saas/
├── apps/
│   ├── web/
│   │   ├── app/
│   │   ├── components/
│   │   ├── features/
│   │   ├── lib/
│   │   └── middleware.ts
│   ├── api/
│   │   └── src/
│   │       ├── common/
│   │       ├── config/
│   │       ├── modules/
│   │       │   ├── auth/
│   │       │   ├── institutes/
│   │       │   ├── memberships/
│   │       │   ├── students/
│   │       │   ├── guardians/
│   │       │   ├── batches/
│   │       │   ├── fee-plans/
│   │       │   ├── invoices/
│   │       │   ├── payments/
│   │       │   ├── notifications/
│   │       │   ├── reports/
│   │       │   └── saas-admin/
│   │       └── main.ts
│   └── worker/
│       └── src/
│           ├── processors/
│           ├── providers/
│           └── main.ts
├── packages/
│   ├── ui/
│   ├── validation/
│   ├── types/
│   ├── eslint-config/
│   └── tsconfig/
├── prisma/
│   ├── schema.prisma
│   ├── migrations/
│   └── seed.ts
├── docs/
│   ├── PRD.md
│   ├── ARCHITECTURE.md
│   ├── DATABASE.md
│   └── API.md
├── turbo.json
├── pnpm-workspace.yaml
└── package.json
```

## 11. Environments and deployment

Environments:
- Local development.
- Staging/demo.
- Production.

Recommended MVP deployment:
- Next.js web app on a managed web host.
- NestJS API as a managed container/app service.
- Worker as a separate process/container using same codebase.
- Managed PostgreSQL.
- Managed Redis or compatible service.
- S3-compatible object storage.
- HTTPS, managed secrets and automated backups.

Avoid Kubernetes and multiple microservices for MVP.

## 12. Observability and operations

- Structured JSON logs with request ID and institute ID; never log passwords, tokens, payment secrets or full message content unnecessarily.
- Error tracking and alerting.
- Health endpoints for API and worker.
- Database backup and restore test.
- Queue depth, failed jobs and provider error monitoring.
- Payment webhook reconciliation.
- Audit log for financial changes and privileged admin access.
- Data export and deletion workflow consistent with applicable privacy/legal obligations.

## 13. Key architecture decisions

| Decision | MVP choice |
|---|---|
| Architecture | Modular monolith |
| Tenancy | Shared PostgreSQL schema, tenant-scoped rows |
| API | REST |
| Web | Next.js PWA |
| Jobs | Redis + BullMQ |
| Payments | Provider adapter; gateway integration optional in pilot |
| WhatsApp | Official API / approved BSP |
| Native app | No |
| Microservices | No |
| Attendance | Optional; do not block fee MVP |
