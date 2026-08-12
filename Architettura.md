# Architettura

## Stack

- **Backend**: Laravel 13 (PHP 8.3+), Inertia.js v3, Laravel Fortify (auth, 2FA, passkey)
- **Frontend**: Vue 3 + TypeScript, Inertia Vue, Tailwind CSS v4, reka-ui
- **Routing tipizzato**: Laravel Wayfinder — genera funzioni TypeScript per rotte e controller (`resources/js/actions`, `resources/js/routes`, generati, non versionati)
- **PDF**: `barryvdh/laravel-dompdf`
- **Test**: Pest 5 / PHPUnit 13
- **Analisi statica**: Larastan / PHPStan
- **Formattazione**: Laravel Pint (PHP), Prettier + ESLint (frontend)
- **Database**: SQLite di default; MySQL/PostgreSQL supportati via `DB_*` env — nessuna parte dello schema è specifica di SQLite (vedi [DATABASE.md](https://github.com/simonecosci/biglins/blob/main/DATABASE.md))

## Struttura del progetto

- `app/Http/Controllers` — controller Inertia (`CustomerController`, `InvoiceController`, `CountryController`, controller di autenticazione/impostazioni)
- `app/Models` — `Customer`, `Invoice`, `InvoiceRow`, `Country`, `User` (chiavi primarie **UUID**, tranne `User` che usa un id auto-incrementante)
- `app/Actions/Fortify` — azioni di autenticazione (Fortify)
- `resources/js/pages` — pagine Inertia/Vue, organizzate per feature (`invoices/`, `customers/`, `countries/`, `settings/`, `auth/`)
- `config/company.php` — dati dell'emittente usati nel PDF fattura (file locale, **non versionato**)
- `docs/superpowers/` — spec e piani di sviluppo delle feature (workflow interno, non fa parte dell'app)

## Modello dati

Schema completo in [DATABASE.md](https://github.com/simonecosci/biglins/blob/main/DATABASE.md). Riepilogo relazioni:

```
User (auth, Fortify: 2FA, passkeys)

Country (1) ──< (N) Customer
Customer (1) ──< (N) Invoice  [restrictOnDelete: no cancellazione cliente con fatture]
Invoice  (1) ──< (N) InvoiceRow  [cascadeOnDelete: righe eliminate con la fattura]
```

- `Invoice.number`: generato automaticamente, formato `{anno}-{sequenza 4 cifre}`, resettato ogni anno — vedi [Fatture](Fatture#numerazione-progressiva-automatica).
- `Invoice.subtotal`, `vat_total`, `total`: **attributi calcolati** dal modello a partire dalle righe, non colonne.

## Routing

Le rotte sono divise per dominio in file separati sotto `routes/`, tutti richiesti da `routes/web.php`:

| File | Contenuto |
|---|---|
| `web.php` | Home pubblica, dashboard |
| `settings.php` | Profilo, sicurezza, aspetto |
| `countries.php` | CRUD paesi |
| `customers.php` | CRUD clienti |
| `invoices.php` | CRUD fatture + anteprima/PDF |

Tutte le rotte applicative (tranne la home pubblica) sono protette da middleware `auth` (+ `verified` dove serve la verifica email).

## Deploy

Vedi la [guida rapida](Guida-Rapida#setup-con-docker) per il setup Docker (PHP-FPM + nginx + queue worker su Debian trixie, supervisord).
