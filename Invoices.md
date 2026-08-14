# Invoices

The core feature of the application. Path: **Invoices** in the main menu (`/invoices`), handled by `InvoiceController`.

## Structure of an invoice

Every invoice belongs to a [customer](Customers) and is made up of one or more **rows** (`invoice_rows`), each with:

| Field | Notes |
|---|---|
| `description` | Required |
| `quantity` | Quantity (`decimal(10,2)`, default `1`), multiplied by `price` |
| `price` | Unit amount (`decimal(10,2)`) |
| `vat_rate` | VAT rate as a percentage (`decimal(5,2)`), applied to `price * quantity` |
| `expiration_date` | Optional — present only if the row is a **recurring service** (domain, hosting, maintenance...), see [below](#recurring-services-renewal-schedule) |

Invoice totals are not stored columns but **computed on the fly** by the `Invoice` model from its rows:

- **Subtotal** = sum of `price * quantity` across all rows
- **Total VAT** = sum of `price * quantity * vat_rate / 100` for each row
- **Total** = subtotal + total VAT

Other invoice fields: `invoice_date` (date), `paid` (boolean, paid/unpaid), `note` (optional free text), `language`.

## Automatic Sequential Numbering

The invoice number (`number`) is generated automatically on creation, in the format **`{year}-{4-digit sequence}`** (e.g. `2026-0001`), and is **unique**. The sequence **restarts at 1 every new year** (`Invoice::nextNumber()`): it looks up the last number with the current year's prefix and increments it by 1.

## Language and PDF

Every invoice has a language (`language`) among **Italian**, **English**, **Español** (default `es`), which determines the locale used for the generated PDF (`App::setLocale($invoice->language)`).

Two actions are available for every invoice:

- **Preview** (`/invoices/{invoice}/pdf/preview` → `invoices.template` view): displays the PDF directly in the browser.
- **Download PDF** (`/invoices/{invoice}/pdf`): generates and downloads the PDF (`barryvdh/laravel-dompdf` library), with a filename based on the invoice number.

The PDF includes the data of the [company](Companies) linked to the invoice (`company_id`) in addition to the customer and invoice row data.

## Recurring Services (Renewal Schedule)

Any invoice row can be marked as a **recurring service** by checking the "Recurring" box in the form: this reveals an **expiration date** field (optional, e.g. domain/hosting/maintenance renewal date). If the box is left unchecked, the row remains a plain invoice line with no expiration.

A row with an expiration date also has an internal state (`subscription_status`): **active** or **cancelled**. It's always active by default; on the edit form of an existing invoice, rows that already have an expiration date show a second "Active" checkbox that lets you **cancel or reactivate** the row directly from there, without going through the Dashboard.

Active rows with an expiration date feed the **Renewal Schedule** widget on the Dashboard, which groups expiring/expired services by invoice and lets you renew or cancel them in one click — see the [Dashboard](Dashboard) page.

Removing a row from the form (trash icon) always asks for confirmation before deleting it.

## Invoice duplication

From the invoice list, an existing invoice can be duplicated: it opens the pre-filled creation form (`/invoices/create?duplicate={id}`) with **customer, language, notes, and all rows** copied from the source invoice. The **number** is regenerated automatically (not copied), following the sequential numbering.

## List and search

The invoice list (`/invoices`) supports full-text search on **invoice number** and **customer name**, sorted by descending number, with pagination (15 per page).

## Deletion

Deleting an invoice automatically deletes all of its rows (`cascadeOnDelete`).
