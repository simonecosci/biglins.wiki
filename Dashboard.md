# Dashboard

Path: `/dashboard` (`DashboardController`), the first page after login. Shows two sections, both **filtered on the currently active company** (see [Companies](Companies) for switching companies).

## Year-to-date revenue

A card at the top of the page shows the **total revenue** (VAT included) of the active company from January 1st of the current year to today, summing the `total` of all invoices issued in that period (`invoice_date` between the start of the year and today), **regardless of whether they've been paid or not**: "revenue" here means what has been issued, not what has been collected.

## Renewal Schedule

Below the revenue card, the **Renewal Schedule** widget shows the still-active [recurring services](Invoices#recurring-services-renewal-schedule) (invoice rows with an expiration date):

- **Two counters**: number of **expired** services (red) and number of services **expiring in the next 30 days** (orange).
- **List grouped by invoice**: each card shows the customer, invoice number, individual expiring rows (description, price, date), and the group total, with an overall status badge — red if at least one row has expired, orange if at least one is expiring within 30 days, green otherwise.

Two actions are available from each card:

- **Renew group**: creates a **new invoice** for the same customer/company, with one row per service in the group (same description/quantity/price/VAT) and a **new expiration date = old date + 1 year**. The original rows are marked as **cancelled** (so they won't be duplicated again next time). After renewal, you're taken directly to the newly created invoice to review/adjust it before saving it for good.
- **Cancel group** (or **Cancel** on a single row): marks the row(s) as not to be renewed, removing them from the active renewal schedule. A confirmation is always required before proceeding.

To **reactivate** a cancelled row (or cancel one without going through the Dashboard), you can also do it directly from the invoice edit form — see [Invoices](Invoices#recurring-services-renewal-schedule).

## Multi-company isolation

Both revenue and the renewal schedule are computed **only** on invoices belonging to the currently selected company (`App\Support\CurrentCompany::resolve()`); switching companies from the selector updates the Dashboard accordingly.
