# API Specification
## Fee Management SaaS — MVP

**API style:** REST  
**Base path:** `/api/v1`  
**Format:** JSON  
**Authentication:** Secure session or bearer access token; final implementation must document chosen strategy  
**Tenant context:** Selected institute membership, validated server-side

## 1. API conventions

### Headers
```http
Content-Type: application/json
Authorization: Bearer <access-token>
X-Request-Id: <optional-client-request-id>
```

If institute selection is passed in a header such as `X-Institute-Id`, the API must verify that the authenticated user is a member with the required permission. Never trust the header by itself.

### Response shape

Success:
```json
{
  "data": {},
  "meta": {
    "requestId": "req_123"
  }
}
```

List response:
```json
{
  "data": [],
  "meta": {
    "page": 1,
    "pageSize": 20,
    "total": 120,
    "requestId": "req_123"
  }
}
```

Error:
```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Please review the submitted fields.",
    "details": [],
    "requestId": "req_123"
  }
}
```

### Common error codes
- `UNAUTHENTICATED`
- `FORBIDDEN`
- `TENANT_NOT_FOUND`
- `RESOURCE_NOT_FOUND`
- `VALIDATION_ERROR`
- `CONFLICT`
- `IDEMPOTENCY_CONFLICT`
- `PAYMENT_PROVIDER_ERROR`
- `MESSAGE_PROVIDER_ERROR`
- `RATE_LIMITED`
- `INTERNAL_ERROR`

## 2. Authentication

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/auth/register` | Register user |
| POST | `/auth/login` | Login |
| POST | `/auth/logout` | Logout |
| POST | `/auth/refresh` | Refresh session/token if used |
| POST | `/auth/verify-email` | Verify email token |
| POST | `/auth/resend-verification` | Resend verification |
| POST | `/auth/forgot-password` | Request password reset |
| POST | `/auth/reset-password` | Set new password |
| GET | `/auth/me` | Current user and memberships |

Security requirements:
- Rate-limit login, verification and password reset.
- Use generic forgot-password response to avoid account enumeration.
- Hash passwords using a modern password hashing algorithm.
- Store refresh tokens securely and rotate/revoke them if using token-based auth.
- Prefer secure, HttpOnly, SameSite cookies for browser sessions where suitable.

## 3. Institute and membership

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/institutes` | Create institute; creator becomes owner |
| GET | `/institutes` | List user's institutes |
| GET | `/institutes/:instituteId` | Get institute profile |
| PATCH | `/institutes/:instituteId` | Update institute profile |
| GET | `/institutes/:instituteId/members` | List members |
| POST | `/institutes/:instituteId/members/invite` | Invite staff |
| PATCH | `/institutes/:instituteId/members/:memberId` | Update role/status |
| DELETE | `/institutes/:instituteId/members/:memberId` | Remove membership |

## 4. Students and guardians

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/students` | Create student |
| GET | `/students` | Search/list students |
| GET | `/students/:studentId` | Student details |
| PATCH | `/students/:studentId` | Update student |
| POST | `/students/:studentId/archive` | Archive student |
| POST | `/students/:studentId/reactivate` | Reactivate student |
| POST | `/students/imports` | Upload import file |
| GET | `/students/imports/:importId` | Import status/errors |
| POST | `/students/:studentId/guardians` | Link/create guardian |
| PATCH | `/guardians/:guardianId` | Update guardian |
| PATCH | `/guardians/:guardianId/preferences` | Update communication preferences |

List query parameters:
- `page`, `pageSize`
- `search`
- `status`
- `batchId`
- `sortBy`, `sortOrder`

Import workflow:
1. Upload file.
2. API validates format and creates import job.
3. Client retrieves preview/errors.
4. User confirms import.
5. API processes rows and returns summary.

## 5. Batches and enrollments

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/batches` | Create batch |
| GET | `/batches` | List batches |
| GET | `/batches/:batchId` | Batch details |
| PATCH | `/batches/:batchId` | Update batch |
| POST | `/batches/:batchId/enrollments` | Enroll student(s) |
| PATCH | `/enrollments/:enrollmentId` | Update enrollment |
| POST | `/enrollments/:enrollmentId/withdraw` | Withdraw student |

## 6. Fee plans and assignments

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/fee-plans` | Create fee plan |
| GET | `/fee-plans` | List plans |
| GET | `/fee-plans/:feePlanId` | Plan details |
| PATCH | `/fee-plans/:feePlanId` | Update plan |
| POST | `/students/:studentId/fee-assignments` | Assign fee plan |
| GET | `/students/:studentId/fee-assignments` | List assignments |
| PATCH | `/fee-assignments/:assignmentId` | Change assignment/effective date |
| POST | `/fee-assignments/:assignmentId/discounts` | Add approved discount |

Fee plan changes must not rewrite already-issued invoice snapshots.

## 7. Invoices

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/invoices/generate` | Generate invoices for period |
| POST | `/invoices` | Create manual invoice |
| GET | `/invoices` | List/filter invoices |
| GET | `/invoices/:invoiceId` | Invoice details and balance |
| POST | `/invoices/:invoiceId/issue` | Issue draft invoice |
| POST | `/invoices/:invoiceId/void` | Void invoice with reason |
| GET | `/invoices/:invoiceId/receipt` | Get receipt/payment summary |
| GET | `/invoices/:invoiceId/payment-page` | Create or retrieve secure payment page |

Generate request:
```json
{
  "billingPeriod": "2026-12-01",
  "dueDate": "2026-12-05",
  "batchIds": ["batch_1"],
  "idempotencyKey": "invoice-gen-2026-12-centre-1"
}
```

Generation must be idempotent and report created/skipped/error counts.

## 8. Payments

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/payments` | Record manual payment |
| GET | `/payments` | List payments |
| GET | `/payments/:paymentId` | Payment details |
| POST | `/payments/:paymentId/allocations` | Allocate payment to invoice(s) |
| POST | `/payments/:paymentId/reversal` | Reverse/refund with permission |
| POST | `/payments/online-link` | Create gateway payment link |
| POST | `/webhooks/payments/:provider` | Gateway webhook receiver |

Manual payment request:
```json
{
  "studentId": "student_123",
  "invoiceId": "invoice_123",
  "amount": "1000.00",
  "method": "CASH",
  "receivedAt": "2026-12-06T10:00:00+05:30",
  "reference": "cash-counter",
  "idempotencyKey": "cash-payment-unique-123"
}
```

Payment rules:
- Validate institute ownership of invoice/student/payment.
- Validate amount and currency.
- Use transaction for payment creation and allocation.
- Verify gateway webhook signature against raw request body.
- Store provider event ID and reject duplicate processing.
- Browser return URL is not proof of payment.
- Record who entered manual payments and audit changes.

## 9. Dashboard and reports

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/dashboard/summary` | Key metrics |
| GET | `/reports/collections` | Collection report |
| GET | `/reports/outstanding` | Pending/overdue fees |
| GET | `/reports/students` | Student listing/export |
| POST | `/reports/exports` | Queue export |
| GET | `/reports/exports/:exportId` | Export status/download URL |

Summary query:
- `from`
- `to`
- `batchId` (optional)

All reports must be tenant-scoped and date-range validated.

## 10. Reminders and WhatsApp

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/reminder-rules` | List reminder rules |
| POST | `/reminder-rules` | Create rule |
| PATCH | `/reminder-rules/:ruleId` | Update rule |
| POST | `/invoices/:invoiceId/reminders/preview` | Preview reminder |
| POST | `/invoices/:invoiceId/reminders/send` | Request reminder send |
| GET | `/message-logs` | List delivery logs |
| POST | `/webhooks/whatsapp/:provider` | Messaging provider webhook |
| GET | `/whatsapp/connect/status` | Institute messaging connection status |
| POST | `/whatsapp/connect/start` | Begin provider onboarding, if supported |
| DELETE | `/whatsapp/connect` | Disconnect provider account |

Reminder send endpoint should enqueue a job and return a job/message reference; it should not block while contacting WhatsApp.

Example response:
```json
{
  "data": {
    "reminderJobId": "reminder_123",
    "status": "QUEUED"
  }
}
```

Before send, worker checks:
- Invoice still has outstanding balance.
- Institute and guardian are active.
- Contact number is valid.
- Applicable opt-in/consent exists.
- Template is approved and locale is supported.
- Duplicate reminder guard passes.
- Institute plan has available messaging allowance.

## 11. SaaS plans and platform administration

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/subscription` | Institute plan/status |
| GET | `/subscription/usage` | Current usage |
| GET | `/platform-admin/institutes` | Platform admin list |
| PATCH | `/platform-admin/institutes/:id/status` | Suspend/reactivate |
| GET | `/platform-admin/plans` | List SaaS plans |
| POST | `/platform-admin/plans` | Create plan |
| PATCH | `/platform-admin/plans/:id` | Update plan |
| GET | `/platform-admin/audit-logs` | Privileged audit search |

Platform-admin routes require a separate high-privilege authorization guard and audit event.

## 12. API security checklist

- Authentication and role checks on every protected endpoint.
- Tenant ownership validation for every resource ID.
- Rate limiting and abuse protection.
- DTO validation and output serialization.
- CORS restricted to known web origins.
- CSRF protection if cookie-based auth is used.
- Webhook signature verification and replay/idempotency handling.
- Secrets kept in environment/secret manager, never in source control.
- No sensitive data in logs or error responses.
- Pagination limits and query validation.
- Upload file type/size limits, malware scanning where appropriate.
- Automated cross-tenant access tests.

## 13. MVP endpoint delivery order

1. Auth and institute setup.
2. Students, guardians, batches and import.
3. Fee plans and assignments.
4. Invoice generation and invoice list/detail.
5. Manual payment, allocation and receipt.
6. Dashboard and reports.
7. Reminder rules and job queue.
8. WhatsApp provider connection and webhook.
9. SaaS subscription and platform admin.
