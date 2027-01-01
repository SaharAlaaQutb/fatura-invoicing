# Fatura: Invoicing and Inventory Manager for Small Businesses

**Software Requirements Specification (SRS)**

| | |
|---|---|
| Product | Fatura (فاتورة), repository `fatura-invoicing` |
| Version | 1.0 |
| Baseline | `main` at `890e555`, plus the unmerged branches listed in section 2.4 |
| Languages | Arabic (RTL) and English (LTR) |

**How to read this document.** "Must" marks an MVP requirement, "should" a strong preference, "may" an option. Every requirement has a stable ID (for example `FR-INV-04`) that issues, pull requests and tests refer to. Work items are referenced by the ID at the start of the GitHub issue title, such as `FAT-15`.

---

## 1. Introduction

### 1.1 Purpose
This document defines what Fatura must do, how it is structured, and how each requirement is verified. It is the reference for implementation, review and acceptance.

### 1.2 Product summary
Fatura is a back-office web application for small shops and service companies. It manages customers, products and stock, issues professional PDF invoices in Arabic or English, tracks payments, and reports on sales, low stock and outstanding balances.

### 1.3 Goals
Fatura answers four questions for a business owner:
1. Who owes me money, and how late are they?
2. What did I sell this month, and is it growing?
3. What stock is running low?
4. Can I send a professional invoice in Arabic or English right now?

### 1.4 Scope
**In scope:** customers, products, stock movements, invoices with discounts and tax, partial and full payments, voiding, PDF and email, reports, CSV export, three roles, Arabic/English with RTL, demo data, deployment to one server.

**Out of scope (future work):** e-invoicing authority integration, credit notes and refunds, several warehouses, purchase orders, recurring invoices, full accounting ledger, several companies or currencies in one deployment.

### 1.5 Definitions
| Term | Meaning |
|---|---|
| Minor units | Smallest currency unit, for example piastres; 27360 means EGP 273.60 |
| Basis point (bp) | One hundredth of a percent; 1400 bp is 14% |
| Draft | Editable invoice without a number |
| Issue | Turn a draft into a numbered, immutable invoice and deduct stock |
| Void | Cancel an issued, unpaid invoice and restore stock |
| Snapshot | Copy of product, customer and company data stored on the invoice |
| Outstanding balance | Invoice total minus recorded payments |

---

## 2. Overall Description

### 2.1 Users and permissions
| Capability | Owner | Accountant | Cashier |
|---|---|---|---|
| Manage users and company settings | Yes | No | No |
| Manage customers and products | Yes | Yes | Read only |
| Adjust stock | Yes | Yes | No |
| Create, edit and issue invoices | Yes | Yes | Yes |
| Record payments | Yes | Yes | Yes |
| Void invoices | Yes | Yes | No |
| Download and email invoices | Yes | Yes | Yes |
| View reports and exports | Yes | Yes | Low stock only |

Permissions are enforced on the server and reflected in the interface.

### 2.2 Operating environment
- Browsers: latest two versions of Chrome, Edge, Firefox and Safari.
- Server: Linux host with Docker Compose, nginx, PostgreSQL 16 and Redis 7.

### 2.3 Technology
| Area | Choice |
|---|---|
| Backend | Python 3.12, Django 5, Django REST Framework, SimpleJWT, django-filter, drf-spectacular |
| Async | Celery worker and beat, Redis |
| Database | PostgreSQL 16 |
| PDF | WeasyPrint with embedded IBM Plex Sans Arabic |
| Frontend | React 18, TypeScript, Vite, TanStack Query and Table, React Hook Form, Zod, Recharts, i18next |
| UI | Tailwind CSS, shadcn/ui on Radix primitives |
| Infrastructure | Docker Compose, nginx, GitHub Actions, GHCR |
| Quality | ruff, mypy, import-linter, pytest, factory_boy, ESLint, Prettier, Vitest, Testing Library, Playwright |

### 2.4 Implementation status
| Area | Status | Notes |
|---|---|---|
| Repository skeleton | Done | On `main` |
| Docker Compose, Dockerfiles, nginx | Partial | On `main`, but cannot start: there is no application code, a dependency range cannot be satisfied, and nginx strips `/api` (`FAT-01`, `FAT-03`) |
| Django project, user model, domain errors, `LocalizedText` | In review | Branch `feat/django-settings-user`; needs fixes before merging (`FAT-01`) |
| React shell, tokens, API client | In review | Branch `feat/frontend-shell`; pages and login are placeholders (`FAT-02`) |
| CI | Not started | |
| All business features | Not started | |

Unless stated otherwise, every requirement below is **Planned**. Where this document and the README differ, this document applies, and `FAT-36` brings the README in line.

### 2.5 Assumptions and constraints
- One company, one currency and one company time zone per deployment.
- Money is never a float, in Python, JSON or TypeScript.
- The server is authoritative for totals; the browser mirrors the rules for display only.

---

## 3. Functional Requirements

### 3.1 Authentication and users (AUTH)
| ID | Requirement |
|---|---|
| FR-AUTH-01 | Users must sign in with email and password. The API returns a short-lived access token and keeps a rotating refresh token in an HttpOnly cookie. |
| FR-AUTH-02 | Each user must have one role: `owner`, `accountant` or `cashier`. Every endpoint enforces section 2.1. |
| FR-AUTH-03 | Owners must be able to create users, change roles, and deactivate users. The last active owner cannot be deactivated or demoted. |
| FR-AUTH-04 | Users must be able to save a preferred language that applies on every device. |

### 3.2 Company settings (CMP)
| ID | Requirement |
|---|---|
| FR-CMP-01 | Owners must be able to edit legal name, address and invoice footer in both languages, tax ID, phone, email, logo, default tax rate, and payment terms in days. |
| FR-CMP-02 | The currency cannot change after the first invoice is issued. |

### 3.3 Customers (CUS)
| ID | Requirement |
|---|---|
| FR-CUS-01 | Users with permission must be able to create, edit, deactivate, search and page through customers with names in both languages, email, phone, address, tax ID and preferred language. |
| FR-CUS-02 | At least one language name is required; the other falls back. |
| FR-CUS-03 | The customer page must show invoices and the outstanding balance. |

### 3.4 Products and stock (STK)
| ID | Requirement |
|---|---|
| FR-STK-01 | Users with permission must be able to create, edit, deactivate, search and page through products with SKU, names, unit price, tax rate and reorder level. SKUs are unique regardless of letter case. |
| FR-STK-02 | A product may be marked as a service, which has no stock. |
| FR-STK-03 | Stock must be derived from append-only movements. Movements are never edited or deleted; mistakes are corrected with a new movement. |
| FR-STK-04 | Manual movements (`in`, `out`, `adjust`) require a quantity and a reason. Issuing and voiding create `sale` and `void` movements automatically. |
| FR-STK-05 | Stock must not go negative, even under concurrent requests, unless `INVOICE_ALLOW_NEGATIVE_STOCK` is enabled. |
| FR-STK-06 | Each product must show its movement history with the running balance. |

### 3.5 Invoices (INV)
| ID | Requirement |
|---|---|
| FR-INV-01 | Users must be able to create and edit drafts with a customer, due date, language, notes and lines (product, quantity, discount). |
| FR-INV-02 | Totals must follow section 5.3. |
| FR-INV-03 | Only drafts can be edited or deleted. |
| FR-INV-04 | Issuing must, in one transaction, assign the next number, deduct stock, store snapshots, freeze the language and set the status to `issued`. If any step fails, nothing changes. |
| FR-INV-05 | Numbers must have the form `INV-2026-000042`, and be sequential and gap-free per calendar year in the company time zone, including under concurrency. |
| FR-INV-06 | An issued invoice must store snapshots of the company, the customer and every line, so that a later download is always the same document. |
| FR-INV-07 | An invoice with at least one line is required to issue. Missing stock returns `stock.insufficient` listing every affected product. |
| FR-INV-08 | Owners and accountants must be able to void an issued invoice without payments, with a reason. Stock is restored by new movements, and the number stays used. |
| FR-INV-09 | Users must be able to filter invoices by status, customer, date range and overdue, search by number or customer, and sort. |
| FR-INV-10 | "Void and re-issue" should create a new draft copied from the voided invoice. |

### 3.6 Payments (PAY)
| ID | Requirement |
|---|---|
| FR-PAY-01 | Users must be able to record a payment (amount, method, date, optional reference) on an issued or partially paid invoice. Methods are cash, card, bank transfer and other. |
| FR-PAY-02 | A payment must be positive and not exceed the outstanding balance, even under concurrency. |
| FR-PAY-03 | The status becomes `partially_paid` or `paid` automatically. |
| FR-PAY-04 | `Idempotency-Key` is required, so that a double click records one payment. |
| FR-PAY-05 | Payments are permanent in the MVP. An invoice with any payment cannot be voided. |

### 3.7 Documents and email (DOC)
| ID | Requirement |
|---|---|
| FR-DOC-01 | Users must be able to download an A4 PDF of an issued invoice in its own language, with correct Arabic shaping and RTL layout. |
| FR-DOC-02 | A draft PDF must carry a "Draft" watermark, and a voided one a "Void" watermark. |
| FR-DOC-03 | Users must be able to email an issued invoice. Subject, body and PDF use the invoice language. The request returns at once and a worker sends the email. |
| FR-DOC-04 | Each delivery must be recorded with recipient, status and attempts, and shown on the invoice. Repeated tasks never send twice. Failures retry with backoff and are then marked `failed`. |

### 3.8 Reports and export (REP)
| ID | Requirement |
|---|---|
| FR-REP-01 | Sales by day or month for a period, with totals and growth against the previous period. Sales are counted at issue date, excluding voided invoices. |
| FR-REP-02 | Outstanding balance per customer, in buckets by days past due: not due, 1 to 30, 31 to 60, 61 to 90, and over 90. |
| FR-REP-03 | Low stock: active stocked products at or below their reorder level. |
| FR-REP-04 | Top customers by revenue for a period, with rank. |
| FR-REP-05 | CSV export of invoices must honour the current filters, stream without loading everything into memory, use headers in the user's language, keep values machine-readable, and open correctly in Excel with Arabic text. |
| FR-REP-06 | The dashboard must show sales this month, outstanding, overdue and low-stock figures, a sales chart, and a "Needs attention" list, limited to what the role may see. |

### 3.9 Internationalization (I18N)
| ID | Requirement |
|---|---|
| FR-I18N-01 | Every screen, message, PDF, email and export must be available in Arabic and English. |
| FR-I18N-02 | The interface language is chosen in this order: user profile, saved choice, browser, default (`ar`). |
| FR-I18N-03 | Switching language must not reload the page or discard an unsaved invoice. |
| FR-I18N-04 | The invoice language is independent of the user's language. It defaults to the customer's preference and is frozen on issue. |
| FR-I18N-05 | Translation files must have identical keys and plural forms; CI fails on differences and on hard-coded text. |

---

## 4. Interface Requirements

### 4.1 REST API
The OpenAPI schema is served at `/api/schema/`, with documentation at `/api/docs/`.

| Method | Path | Purpose |
|---|---|---|
| GET | `/health/live`, `/health/ready` | Process is up; dependencies are reachable |
| POST | `/api/auth/token/`, `/api/auth/token/refresh/`, `/api/auth/logout/` | Session |
| GET, PATCH | `/api/auth/me/` | Profile and language |
| GET, POST | `/api/users/` | List or create users |
| PATCH | `/api/users/{id}/` | Change role or active state |
| GET, PATCH | `/api/settings/company/` | Company settings |
| GET, POST | `/api/customers/` | List or create |
| GET, PATCH, DELETE | `/api/customers/{id}/` | One customer; DELETE deactivates |
| GET, POST | `/api/products/` | List or create |
| GET, PATCH, DELETE | `/api/products/{id}/` | One product; DELETE deactivates |
| GET, POST | `/api/products/{id}/stock-movements/` | History or manual movement |
| GET, POST | `/api/invoices/` | List or create draft |
| GET, PATCH, DELETE | `/api/invoices/{id}/` | Detail; edit or delete a draft |
| POST | `/api/invoices/{id}/issue/` | Issue |
| POST | `/api/invoices/{id}/void/` | Void with a reason |
| POST | `/api/invoices/{id}/duplicate/` | New draft from an existing invoice |
| GET, POST | `/api/invoices/{id}/payments/` | List or record payments |
| GET | `/api/invoices/{id}/pdf/` | PDF |
| GET, POST | `/api/invoices/{id}/email/` | Delivery history, or send |
| GET | `/api/reports/sales/`, `/outstanding/`, `/low-stock/`, `/top-customers/`, `/summary/` | Reports |
| GET | `/api/exports/invoices.csv` | CSV export |

Lists use `page` and `page_size` (default 25, maximum 100) and return `count`, `next`, `previous` and `results`. Money is returned as `{"amount": 27360, "currency": "EGP", "formatted": "273.60"}`, where `formatted` is for display only.

### 4.2 Errors
```json
{ "error": { "code": "stock.insufficient", "message": "…", "details": { "items": [] }, "request_id": "…" } }
```
| Code | HTTP | Meaning |
|---|---|---|
| `validation.invalid`, `money.invalid`, `tax.invalid_rate`, `void.reason_required` | 400 | Invalid input |
| `auth.required` | 401 | Sign-in needed |
| `auth.forbidden` | 403 | Role does not allow the action |
| `resource.not_found` | 404 | Not found |
| `invoice.invalid_state`, `invoice.not_editable`, `invoice.not_payable`, `invoice.empty`, `payment.cannot_void_paid`, `idempotency.conflict`, `user.last_owner`, `settings.currency_locked` | 409 | Not allowed in the current state |
| `stock.insufficient`, `payment.overpayment` | 422 | Business rule violated |
| `request.throttled` | 429 | Rate limit reached |
| `server.error` | 500 | Unexpected failure |

Codes are stable; messages are translated. The `invoice.*`, `stock.*`, `payment.*`, `money.*`, `tax.*` and `void.*` codes already exist in `backend/fatura/domain/errors.py` on `feat/django-settings-user`.

### 4.3 External interfaces
SMTP for email, with console output in development. CSV is UTF-8 with a byte-order mark.

---

## 5. Data Requirements

### 5.1 Entities
```mermaid
erDiagram
    USER ||--o{ INVOICE : creates
    USER ||--o{ PAYMENT : records
    CUSTOMER ||--o{ INVOICE : receives
    PRODUCT ||--o{ INVOICE_LINE : "referenced by"
    PRODUCT ||--o{ STOCK_MOVEMENT : has
    INVOICE ||--|{ INVOICE_LINE : contains
    INVOICE ||--o{ PAYMENT : receives
    INVOICE ||--o{ EMAIL_DELIVERY : "sent as"
    INVOICE ||--o{ STOCK_MOVEMENT : causes
    COMPANY { string name_ar string name_en string tax_id string currency string timezone int default_tax_rate_bp int payment_terms_days image logo }
    USER { uuid id string email string role string preferred_language }
    CUSTOMER { uuid id string name_ar string name_en string email string phone string tax_id string preferred_language bool is_active }
    PRODUCT { uuid id string sku string name_ar string name_en int unit_price_minor int tax_rate_bp int reorder_level bool is_stocked bool is_active }
    STOCK_MOVEMENT { uuid id int quantity_delta string movement_type string reason datetime occurred_at }
    INVOICE { uuid id string number int year int sequence string status string language int subtotal_minor int tax_minor int total_minor datetime issued_at date due_at json company_snapshot json customer_snapshot string void_reason }
    INVOICE_LINE { uuid id string sku_snapshot string description_ar string description_en int quantity int unit_price_minor int discount_bp int tax_rate_bp int line_net_minor int line_tax_minor }
    PAYMENT { uuid id int amount_minor string method datetime paid_at string reference string idempotency_key }
    INVOICE_SEQUENCE { int year int next_value }
    EMAIL_DELIVERY { uuid id string recipient string language string status int attempts string idempotency_key }
    OUTBOX_EVENT { uuid id string type json payload datetime created_at datetime processed_at }
```

### 5.2 Integrity rules
| Rule | Enforced by |
|---|---|
| Unique SKU (case-insensitive) and invoice number | Unique constraints |
| Gap-free numbers | `INVOICE_SEQUENCE` row locked inside the issue transaction |
| No negative stock under concurrency | Product rows locked in ID order before stock is summed |
| No overpayment under concurrency | Invoice row locked before the balance is calculated |
| One payment per idempotency key and invoice | Unique constraint |
| Movements and payments are append-only | No update or delete path, plus an application guard |

### 5.3 Calculation rules
For each line, in minor units and basis points, rounding half up:
```text
gross    = unit_price × quantity
discount = round(gross × discount_bp / 10000)
net      = gross − discount
tax      = round(net × tax_rate_bp / 10000)

subtotal = Σ net      tax_total = Σ tax      total = subtotal + tax_total
```
Rounding happens once for the discount and once for the tax of each line. Example: 2 × 120.00 at 14% gives 240.00 + 33.60 = 273.60. The backend and frontend share one JSON file of test cases.

### 5.4 Invoice states
```mermaid
stateDiagram-v2
    [*] --> draft
    draft --> issued
    draft --> [*]: delete
    issued --> partially_paid
    issued --> paid
    partially_paid --> paid
    issued --> void
    paid --> [*]
    void --> [*]
```
"Overdue" is not stored. It means `issued` or `partially_paid` with a due date before today in the company time zone.

---

## 6. Architecture

### 6.1 Layers
```text
backend/fatura/
  domain/          Money, TaxRate, LocalizedText, Invoice, policies, errors, ports (standard library only)
  application/     CreateInvoice, IssueInvoice, RecordPayment, VoidInvoice, AdjustStock, ...
  infrastructure/  ORM repositories, WeasyPrint, SMTP, CSV, clock, Celery tasks
  presentation/    DRF views, serializers, permissions, error mapping, middleware
  container.py     composition root
```
`presentation -> application -> domain`, and `infrastructure` implements the ports. `import-linter` enforces this in CI. Celery tasks only call use cases from the container.

### 6.2 SOLID mapping
| Principle | Where |
|---|---|
| Single responsibility | `Invoice` computes totals, `PdfRenderer` renders, `InvoiceMailer` sends |
| Open/closed | A new tax rule is a new `TaxPolicy` (`FlatVat`, `ExemptTax`); a new format is a new `Exporter` |
| Liskov substitution | WeasyPrint and fake renderers are interchangeable |
| Interface segregation | `InvoiceRepository`, `StockRepository`, `PdfRenderer`, `Mailer`, `Clock`, `UnitOfWork` |
| Dependency inversion | Use cases depend on ports; `container.py` selects adapters from settings |

### 6.3 Runtime
```mermaid
flowchart LR
    Browser --> Nginx[nginx: TLS, SPA, proxy]
    Nginx --> API[Gunicorn: Django]
    API --> DB[(PostgreSQL)]
    API --> Redis[(Redis)]
    Worker[Celery worker and beat] --> Redis
    Worker --> DB
    Worker --> SMTP
```
Emails use a transactional outbox: the request stores an `EmailDelivery` and an outbox event in one transaction, and a worker processes them.

### 6.4 Frontend
Feature folders (`invoices`, `products`, `customers`, `reports`, `settings`, `auth`) over shared API, auth, i18n and UI modules. Forms use Zod schemas. Providers inject the API client, session and locale, so tests can replace them.

---

## 7. User Experience

### 7.1 Direction
Clean, professional and data-dense without being crowded. Users do repetitive work, so speed, clarity and keyboard use come before decoration: neutral greys, one accent colour and strong tables.

### 7.2 Screens
Login, dashboard, invoice list, invoice builder, invoice detail, customers (list, detail), products (list, detail with stock history), reports (sales, outstanding, low stock, top customers), company settings, users, profile.

### 7.3 Key flows
1. **Create an invoice:** New, choose customer, add lines, watch live totals, save draft, issue, download or email.
2. **Record a payment:** open invoice, add payment (defaults to the balance), choose method, save.
3. **Restock:** open product, add movement, give a reason, save.

### 7.4 Wireframe: invoice builder
```
+------+--------------------------------------------------+
| Nav  | New invoice                   [Save draft][Issue] |
|      |--------------------------------------------------|
|      | Customer [ Search customer v ]  Date [ ]  Due [ ] |
|      |--------------------------------------------------|
|      | Item            Qty   Price   Disc   Tax    Total |
|      | [Search item]   [2]   120.00  0%     14%   273.60 |
|      | [+ Add line]                                      |
|      |--------------------------------------------------|
|      |                      Subtotal            240.00   |
|      |                      Tax (14%)            33.60   |
|      |                      Total               273.60   |
+------+--------------------------------------------------+
```

### 7.5 Behaviour
| Topic | Rule |
|---|---|
| Keyboard | Tab moves through cells, Enter adds a line, `/` focuses search, Ctrl/Cmd+S saves the draft |
| Drafts | Autosaved, with a "Saved just now" indicator and a warning before leaving with unsaved changes |
| Issued invoices | Read-only, with a clear banner and a "Void and re-issue" action |
| Voiding | Dialog explains that stock is restored and requires a reason |
| Lists | Skeletons, an empty state with a primary action, and an error state with retry; filters are kept in the URL |
| Status | Chip with colour and label |
| Density | Comfortable by default, with a compact table option |

### 7.6 Design tokens
```css
:root {
  --color-primary: #4F46E5;  --color-primary-hover: #4338CA;
  --color-bg: #F9FAFB;       --color-surface: #FFFFFF;
  --color-text: #111827;     --color-muted: #6B7280;    --color-border: #E5E7EB;
  --status-draft: #6B7280;   --status-issued: #2563EB;  --status-partial: #B45309;
  --status-paid: #15803D;    --status-overdue: #DC2626; --status-void: #6B7280;
  --radius: 8px;
  --font-sans: "IBM Plex Sans Arabic", "Inter", system-ui, sans-serif;
  --font-mono: "IBM Plex Mono", monospace;
}
```
Amounts use tabular numerals and are end-aligned.

### 7.7 PDF layout
A4 with logo and company details at the top, then a block with invoice number and dates, customer block, lines table, totals box at the end side, and a footer with notes and payment terms. The Arabic and English templates share one layout and the same data.

### 7.8 Responsive and RTL
Desktop first. The sidebar collapses to icons at 768px. Below 640px tables become stacked cards and the builder shows one section at a time. In Arabic the sidebar moves to the right, and amounts stay in `dir="ltr"` runs. Use logical CSS properties only.

---

## 8. Non-Functional Requirements

| ID | Requirement | Verified by |
|---|---|---|
| NFR-PERF-01 | List and report endpoints respond within 500 ms (95th percentile) with 50,000 invoices | Seeded benchmark and query plans |
| NFR-PERF-02 | CSV export of 50,000 invoices keeps worker memory growth under 50 MB | Streaming test |
| NFR-PERF-03 | A one-page PDF renders within 2 seconds | Integration test |
| NFR-REL-01 | Issue, payment and void are atomic and safe under concurrency | Concurrency tests on PostgreSQL |
| NFR-REL-02 | Daily database backups with a rehearsed restore | Runbook |
| NFR-SEC-01 | HTTPS only, HSTS, secure cookies, explicit CORS; the app trusts the proxy's forwarded protocol | Settings tests, deploy check |
| NFR-SEC-02 | Every endpoint is covered by the permission matrix test; login is rate limited | API tests |
| NFR-SEC-03 | Logos are validated by content and size; PDF rendering cannot fetch arbitrary URLs; CSV cells cannot start formulas | Tests |
| NFR-OBS-01 | Structured logs with a request ID that is also returned in errors | Tests |
| NFR-A11Y-01 | WCAG 2.1 AA: contrast, labels, table header scope, `aria-sort`, focus management, full keyboard use of the builder | jest-axe, axe in Playwright, Lighthouse of at least 90 |
| NFR-MNT-01 | Coverage of at least 85% overall and 95% on `domain` and `application` | CI gate |
| NFR-MNT-02 | ruff, mypy strict on `domain` and `application`, import-linter, ESLint and `tsc` pass | CI gate |

---

## 9. Verification
| Level | Scope |
|---|---|
| Unit | Money, tax, totals, invoice states, stock policy |
| Application | Use cases with in-memory fakes and a fixed clock |
| Integration | Repositories, numbering, stock and payment concurrency, SQL reports with known results, PDF text |
| API | Validation, permission matrix, filters, localized errors |
| Component | Each screen state; builder keyboard use; language switch keeps the draft |
| End to end | Create customer, product and invoice; issue; pay; download PDF |
| Visual | Screenshots in Arabic and English at 360, 768 and 1280px |

---

## 10. Delivery

**Pipeline.** Pull requests run lint, type checks, import rules, migration check, tests, coverage and translation checks. A merge to `main` builds images, pushes them to GHCR, deploys over SSH, runs migrations and runs a smoke test, with rollback on failure.

**Configuration.** `SECRET_KEY`, `DEBUG`, `DATABASE_URL`, `REDIS_URL`, `ALLOWED_HOSTS`, `CORS_ALLOWED_ORIGINS`, `DEFAULT_CURRENCY`, `DEFAULT_LOCALE`, `TAX_POLICY`, `PDF_RENDERER`, `MAILER`, `EMAIL_*`, `INVOICE_ALLOW_NEGATIVE_STOCK`, `SENTRY_DSN` (optional), `VITE_API_URL`.

**Milestones**
| Milestone | Outcome | Issues |
|---|---|---|
| M1 Foundation | Open branches fixed and merged, stack runs, CI is green | `FAT-01` to `FAT-05` |
| M2 Domain and catalog | Tested domain, roles, customers, products, stock | `FAT-06` to `FAT-13` |
| M3 Invoicing and documents | Draft to paid, with PDF and email | `FAT-14` to `FAT-19` |
| M4 Reports | Reports and export | `FAT-20` to `FAT-22` |
| M5 User interface | Complete bilingual back office | `FAT-23` to `FAT-32` |
| M6 Quality and delivery | Public demo | `FAT-33` to `FAT-36` |

**Acceptance.** The MVP is accepted when every "must" requirement passes its tests, CI is green, a live HTTPS demo with published demo credentials exists, sample Arabic and English PDFs are committed in `docs/samples/`, and the README contains an ER diagram, screenshots and a recording of creating and paying an invoice.

---

## 11. Traceability
| Requirements | Issues |
|---|---|
| FR-AUTH | FAT-01, FAT-09, FAT-10, FAT-23, FAT-32 |
| FR-CMP | FAT-10, FAT-32 |
| FR-CUS | FAT-11, FAT-26 |
| FR-STK | FAT-12, FAT-13, FAT-27 |
| FR-INV | FAT-06, FAT-07, FAT-14, FAT-15, FAT-17, FAT-28, FAT-29, FAT-30 |
| FR-PAY | FAT-16, FAT-30 |
| FR-DOC | FAT-18, FAT-19, FAT-30 |
| FR-REP | FAT-20, FAT-21, FAT-22, FAT-31 |
| FR-I18N | FAT-02, FAT-05, FAT-15, FAT-23, FAT-34 |
| NFR | FAT-03, FAT-04, FAT-08, FAT-24, FAT-25, FAT-33 to FAT-36 |
