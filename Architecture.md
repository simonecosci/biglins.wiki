# Architecture

## Stack

- **Backend**: Laravel 13 (PHP 8.3+), Inertia.js v3, Laravel Fortify (auth, 2FA, passkeys)
- **Frontend**: Vue 3 + TypeScript, Inertia Vue, Tailwind CSS v4, reka-ui
- **Typed routing**: Laravel Wayfinder — generates TypeScript functions for routes and controllers (`resources/js/actions`, `resources/js/routes`, generated, not versioned)
- **PDF**: `barryvdh/laravel-dompdf`
- **Testing**: Pest 5 / PHPUnit 13
- **Static analysis**: Larastan / PHPStan
- **Formatting**: Laravel Pint (PHP), Prettier + ESLint (frontend)
- **Database**: SQLite by default; MySQL/PostgreSQL supported via `DB_*` env vars — no part of the schema is SQLite-specific (see [DATABASE.md](https://github.com/simonecosci/biglins/blob/main/DATABASE.md))

## Project structure

- `app/Http/Controllers` — Inertia controllers (`CustomerController`, `CompanyController`, `InvoiceController`, `EstimationController`, `EstimationAttachmentController`, `SubscriptionController`, `DashboardController`, `CountryController`, authentication/settings controllers)
- `app/Models` — `Customer`, `Company`, `Invoice`, `InvoiceRow`, `Estimation`, `EstimationRow`, `Attachment` (generic, polymorphic), `Country`, `User` (**UUID** primary keys, except `User` which uses an auto-incrementing id)
- `app/Enums` — `SubscriptionStatus` (`active`/`cancelled`, persisted on `invoice_rows`), `ExpirationUrgency` (`expired`/`expiring_soon`/`upcoming`, computed on the fly, not persisted), `ProductType`, `InvoiceType` (`invoice`/`credit_note`, persisted on `invoices`), `EstimationStatus` (`pending`/`accepted`/`rejected`, persisted on `estimations`)
- `app/Actions/Fortify` — authentication actions (Fortify)
- `resources/js/pages` — Inertia/Vue pages, organized by feature (`invoices/`, `estimations/`, `customers/`, `countries/`, `settings/`, `auth/`)
- `app/Models/Company.php` — issuing-company records (name, tax data, logo, default company), linked to `Invoice` via `company_id`
- `docs/superpowers/` — feature specs and development plans (internal workflow, not part of the app)

## Data model

Full schema in [DATABASE.md](https://github.com/simonecosci/biglins/blob/main/DATABASE.md). Relationship summary:

```
User (auth, Fortify: 2FA, passkeys)

Country (1) ──< (N) Customer
Country (1) ──< (N) Company
Customer (1) ──< (N) Invoice  [restrictOnDelete: can't delete a customer with invoices]
Company  (1) ──< (N) Invoice  [restrictOnDelete: can't delete a company with invoices]
Invoice  (1) ──< (N) InvoiceRow  [cascadeOnDelete: rows deleted with the invoice]
```

- `Invoice.number`: generated automatically, format `{year}-{4-digit sequence}`, reset every year — see [Invoices](Invoices#automatic-sequential-numbering).
- `Invoice.subtotal`, `vat_total`, `total`: **computed attributes** derived by the model from its rows, not columns.
- `InvoiceRow.expiration_date` / `subscription_status`: optional fields for [recurring services](Invoices#recurring-services-renewal-schedule); `InvoiceRow.expiration_urgency` is a computed accessor (not persisted) that derives the temporal status (`expired`/`expiring_soon`/`upcoming`) from the expiration date. `InvoiceRow` **doesn't have its own `company_id` column**: multi-company isolation for these queries always goes through the `invoice.company_id` relationship.

## Confirmation dialog

Every destructive action in the UI (deleting an invoice, company, customer, product, estimate or attachment; removing an invoice/estimate row; cancelling a recurring service) goes through a single shared confirmation modal instead of the browser's native `confirm()`:

- `resources/js/lib/confirmDialog.ts` — a small reactive singleton exposing `confirmDialog(message, title?): Promise<boolean>`, resolved when the user picks Confirm/Cancel (or dismisses the dialog).
- `resources/js/components/ConfirmDialog.vue` — the modal itself (built on the existing `Dialog` primitives), mounted once app-wide in both `AppSidebarLayout.vue` and `AppHeaderLayout.vue`, next to the toast `<Toaster />`.

Call sites just `await confirmDialog(t('...'))` where they used to call `confirm(...)`.

## Routing

Routes are split by domain into separate files under `routes/`, all required by `routes/web.php`:

| File | Content |
|---|---|
| `web.php` | Public home, dashboard |
| `settings.php` | Profile, security, appearance |
| `companies.php` | Issuing companies CRUD |
| `countries.php` | Countries CRUD |
| `customers.php` | Customers CRUD |
| `invoices.php` | Invoices CRUD + preview/PDF |
| `estimations.php` | Estimations CRUD + preview/PDF/ZIP, attachments, markdown preview, convert to invoice |
| `subscriptions.php` | Renew/cancel recurring services (renewal schedule) |

All application routes (except the public home) are protected by the `auth` middleware (+ `verified` where email verification is required).

## Deployment

See the [Quick Start](Quick-Start#docker-setup) guide for the Docker setup (PHP-FPM + nginx + queue worker on Debian trixie, supervisord).
