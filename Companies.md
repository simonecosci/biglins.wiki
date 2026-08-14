# Companies

Manages the companies/entities that can issue invoices. Replaces the old `config/company.php` configuration file: every invoice is now linked to a company via `company_id`, chosen at creation or edit time.

Path: **Companies** in the main menu (`/companies`).

Full CRUD (list, create, edit, delete) handled by `CompanyController`.

Company fields:

| Field | Required | Notes |
|---|---|---|
| `name` | Yes | Legal/company name |
| `tax_id` | No | VAT number / tax code |
| `address`, `zip`, `city` | No | Address |
| `country` | No | Selected from the [Countries](Customers#countries) list |
| `email`, `phone` | No | Contact info |
| `iban` | No | Bank details |
| `logo` | No | Image uploaded via the form (see below) |
| `is_default` | — | Managed by the app, not editable as a free-form field |

## Logo

The logo is uploaded through the form (no longer a file path to configure by hand). Accepted formats: JPEG, PNG, SVG, WEBP, max 2MB. It's stored at `public/images/companies/{company_id}.{extension}` and referenced in the invoice PDF using the same mechanism as before (base64 embed in the DomPDF template). Replacing the logo deletes the previous file; it can also be removed without uploading a new one.

## Default company

Only one company can be marked as **default** (`is_default`): setting a new one automatically clears the flag on the others. The first company created in the system automatically becomes the default. When creating a new invoice, the default company is preselected in the form.

## Deletion

A company with associated invoices **cannot be deleted**: the operation is rejected with an explicit error message (in addition to the `restrictOnDelete` database constraint).

## Relationship with invoices

Every invoice has a required `company_id` field, selectable via a dropdown in the invoice create/edit form. The invoice PDF/preview (see [Invoices](Invoices)) uses the data of the linked company instead of the old `config('company.*')`.
