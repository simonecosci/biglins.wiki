# Estimations (Preventivi)

Quotes a product/service to a [customer](Customers) before invoicing. Path: **Preventivi** in the main menu (`/estimations`), handled by `EstimationController`.

## Structure of an estimation

Every estimation belongs to a customer and is made up of one or more **rows** (`estimation_rows`), each with `description`, `quantity`, `price`, `vat_rate` and an optional `note` — same shape and totals computation as [invoice rows](Invoices#structure-of-an-invoice) (`subtotal`, `vatTotal`, `total` computed on the fly from the rows, not stored columns).

Other fields: `estimation_date`, `expiration_date` (must be on/after `estimation_date`), `language` (Italian/English/Español, drives the PDF locale, same as invoices), and an optional `body` — a **markdown** proposal text. The Create/Edit form has a Modifica/Anteprima tab to preview the rendered markdown before saving.

## Automatic sequential numbering

Like invoices, the `number` is generated automatically on creation in the format **`{year}-{4-digit sequence}`**, unique per company — but estimations have their **own counter**, independent from the invoice numbering.

## Status and expiration

An estimation has a `status`: **Pending** (default), **Accepted**, or **Rejected**, changed from the Edit screen. There's no separate persisted "expired" status: an estimation shows an **"Scaduto"** badge when it's still `Pending` and its `expiration_date` is in the past — a computed indicator only.

## Attachments

Any number of files (PDF, images, Office docs, RTF, Markdown — max 10 MB each) can be attached to an estimation from the Edit screen. Files are stored on the private local disk and are only ever served through an authorized controller action, never a direct public URL.

## PDF, preview and ZIP export

Three actions are available for every estimation:

- **Preview** (`/estimations/{estimation}/preview`): displays the PDF (rows, totals, and the rendered markdown proposal) directly in the browser.
- **Download PDF** (`/estimations/{estimation}/pdf`): generates and downloads the PDF.
- **Download ZIP** (`/estimations/{estimation}/zip`): bundles the PDF together with all attachments into a single ZIP, ready to send by email. There's no built-in email sending — the ZIP is a manual-download deliverable.

## Converting to an invoice

Once an estimation's status is **Accepted**, the Edit screen shows a **"Converti in Fattura"** action. It creates a new [invoice](Invoices) for the same customer (today's date, unpaid, same language) with a row copied from each estimation row, and links the estimation to that invoice (`invoice_id`). From that point on the estimation becomes **read-only** — editing is blocked so it keeps matching what was actually invoiced — and the action turns into a link to the generated invoice.

## List, search and deletion

The estimation list (`/estimations`) supports full-text search on **number** and **customer name**, sorted by descending number, paginated (15 per page). Deleting always asks for confirmation first; it's blocked once an estimation is `Accepted` or already converted to an invoice.
