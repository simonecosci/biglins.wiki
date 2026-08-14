# Customers

Manages the customers invoices are issued to, and the countries used as a lookup for the customer address.

## Customers

Path: **Customers** in the main menu (`/customers`).

Full CRUD (list, create, edit, delete) handled by `CustomerController`.

Customer fields:

| Field | Required | Notes |
|---|---|---|
| `name` | Yes | Company name / full name |
| `address`, `zip`, `city`, `state` | No | Address |
| `email`, `web`, `phone` | No | Contact info |
| `nif` | No | Tax code / VAT number |
| `country` | No | Selected from the [Countries](#countries) list |

### List and search

The customer list (`/customers`) supports full-text search on **name** and **email**, with pagination (15 per page) and filters preserved in the query string.

### Deletion

A customer with associated invoices **cannot be deleted** (`restrictOnDelete` constraint on the invoice → customer relationship): linked invoices must be deleted or reassigned first.

## Countries

Path: **Countries** in the main menu (`/countries`).

A simple lookup table (unique name) used as the customer's country. Full CRUD (list with search and pagination, create, edit, delete) handled by `CountryController`. Deleting a country associated with a customer sets `country_id` to `null` on that customer (`nullOnDelete`), without blocking the operation.
