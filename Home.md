# Biglins

**Biglins** is a web-based invoicing application built for freelancers and sole proprietors: customer records, issuing-company records (multi-company, with logo), invoices with line items and VAT, credit notes to reverse a previous invoice, automatic sequential numbering, PDF preview and generation, invoice duplication, a renewal schedule for recurring services (domains, hosting, maintenance) with one-click renew/cancel, and a year-to-date revenue summary.

Built with **Laravel 13** + **Inertia.js v3** + **Vue 3** (TypeScript), **Tailwind CSS v4**, authentication with **Laravel Fortify** (2FA, passkeys).

## Guides

| Page | Content |
|---|---|
| [Quick Start](Quick-Start) | Local setup, Docker, useful commands |
| [Customers](Customers) | Managing customers and countries |
| [Companies](Companies) | Managing issuing companies, logo, default company |
| [Invoices](Invoices) | Creation, line items/VAT, credit notes, numbering, PDF, duplication, search, recurring services |
| [Dashboard](Dashboard) | Year-to-date revenue, renewal schedule for recurring services |
| [Authentication and Security](Authentication-and-Security) | Login, registration, 2FA, passkeys, password reset |
| [Settings](Settings) | User profile, security, appearance |
| [Architecture](Architecture) | Technology stack, project structure, database schema |
| [Development and Testing](Development-and-Testing) | Code conventions, tests, CI, linting |

## Requirements

- PHP 8.5, Composer
- Node.js + npm
- SQLite (default) — MySQL/PostgreSQL also supported

## Useful links

- Repository: [simonecosci/biglins](https://github.com/simonecosci/biglins)
- [README](https://github.com/simonecosci/biglins/blob/main/README.md)
- [DATABASE.md](https://github.com/simonecosci/biglins/blob/main/DATABASE.md)
