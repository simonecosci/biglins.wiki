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

- `app/Http/Controllers` — controller Inertia (`CustomerController`, `CompanyController`, `InvoiceController`, `SubscriptionController`, `DashboardController`, `CountryController`, controller di autenticazione/impostazioni)
- `app/Models` — `Customer`, `Company`, `Invoice`, `InvoiceRow`, `Country`, `User` (chiavi primarie **UUID**, tranne `User` che usa un id auto-incrementante)
- `app/Enums` — `SubscriptionStatus` (`active`/`cancelled`, persistito su `invoice_rows`), `ExpirationUrgency` (`expired`/`expiring_soon`/`upcoming`, calcolato al volo, non persistito), `ProductType`, `InvoiceType` (`invoice`/`credit_note`, persistito su `invoices`)
- `app/Actions/Fortify` — azioni di autenticazione (Fortify)
- `resources/js/pages` — pagine Inertia/Vue, organizzate per feature (`invoices/`, `customers/`, `countries/`, `settings/`, `auth/`)
- `app/Models/Company.php` — anagrafica delle aziende emittenti (nome, dati fiscali, logo, azienda predefinita), collegata a `Invoice` tramite `company_id`
- `docs/superpowers/` — spec e piani di sviluppo delle feature (workflow interno, non fa parte dell'app)

## Modello dati

Schema completo in [DATABASE.md](https://github.com/simonecosci/biglins/blob/main/DATABASE.md). Riepilogo relazioni:

```
User (auth, Fortify: 2FA, passkeys)

Country (1) ──< (N) Customer
Country (1) ──< (N) Company
Customer (1) ──< (N) Invoice  [restrictOnDelete: no cancellazione cliente con fatture]
Company  (1) ──< (N) Invoice  [restrictOnDelete: no cancellazione company con fatture]
Invoice  (1) ──< (N) InvoiceRow  [cascadeOnDelete: righe eliminate con la fattura]
```

- `Invoice.number`: generato automaticamente, formato `{anno}-{sequenza 4 cifre}`, resettato ogni anno — vedi [Fatture](Fatture#numerazione-progressiva-automatica).
- `Invoice.subtotal`, `vat_total`, `total`: **attributi calcolati** dal modello a partire dalle righe, non colonne.
- `InvoiceRow.expiration_date` / `subscription_status`: campi opzionali per i [servizi a rinnovo](Fatture#servizi-a-rinnovo-scadenziario); `InvoiceRow.expiration_urgency` è un accessor calcolato (non persistito) che deriva lo stato temporale (`expired`/`expiring_soon`/`upcoming`) dalla data di scadenza. `InvoiceRow` **non ha una colonna `company_id`** propria: l'isolamento multi-company per queste query passa sempre dalla relazione `invoice.company_id`.

## Modale di conferma

Ogni azione distruttiva della UI (eliminare una fattura, un'azienda, un cliente, un prodotto, un preventivo o un allegato; rimuovere una riga di fattura/preventivo; annullare un servizio a rinnovo) passa da un unico modale di conferma condiviso, invece del `confirm()` nativo del browser:

- `resources/js/lib/confirmDialog.ts` — un piccolo singleton reattivo che espone `confirmDialog(message, title?): Promise<boolean>`, risolta quando l'utente sceglie Conferma/Annulla (o chiude il modale).
- `resources/js/components/ConfirmDialog.vue` — il modale vero e proprio (basato sui primitivi `Dialog` esistenti), montato una sola volta a livello di app sia in `AppSidebarLayout.vue` che in `AppHeaderLayout.vue`, accanto al toast `<Toaster />`.

I punti di chiamata fanno semplicemente `await confirmDialog(t('...'))` al posto del precedente `confirm(...)`.

## Routing

Le rotte sono divise per dominio in file separati sotto `routes/`, tutti richiesti da `routes/web.php`:

| File | Contenuto |
|---|---|
| `web.php` | Home pubblica, dashboard |
| `settings.php` | Profilo, sicurezza, aspetto |
| `companies.php` | CRUD aziende emittenti |
| `countries.php` | CRUD paesi |
| `customers.php` | CRUD clienti |
| `invoices.php` | CRUD fatture + anteprima/PDF |
| `subscriptions.php` | Rinnovo/annullamento servizi a rinnovo (scadenziario) |

Tutte le rotte applicative (tranne la home pubblica) sono protette da middleware `auth` (+ `verified` dove serve la verifica email).

## Deploy

Vedi la [guida rapida](Guida-Rapida#setup-con-docker) per il setup Docker (PHP-FPM + nginx + queue worker su Debian trixie, supervisord).
