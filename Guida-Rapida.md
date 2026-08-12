# Guida rapida

## Setup locale

```bash
composer install
npm install
cp .env.example .env
php artisan key:generate
touch database/database.sqlite
php artisan migrate
npm run build   # oppure npm run dev in un altro terminale
```

Avvio dell'ambiente di sviluppo (server, queue worker, Vite) in un solo comando:

```bash
composer run dev
```

L'app risponde su `http://localhost:8080` (vedi `APP_URL` in `.env`; `composer run dev` avvia `php artisan serve --port=8080` per allinearsi al setup Docker).

## Setup con Docker

```bash
docker compose up -d --build
docker compose run --rm app php artisan migrate --force   # solo al primo avvio
```

L'app risponde su `http://localhost:8080` (porta configurabile con `APP_PORT` in `.env`). L'immagine usa PHP-FPM + nginx + queue worker su Debian trixie, gestiti da supervisord (vedi `Dockerfile` e `docker-compose.yml` nel repository).

## Dati dell'emittente per il PDF

`config/company.php` contiene i dati dell'entità che emette le fatture (nome, partita IVA, indirizzo, IBAN, logo) usati per l'intestazione del PDF. È un file **non versionato** (gitignored) perché contiene dati reali personali/finanziari.

Per crearlo, copia il file di esempio e compilalo con i tuoi dati:

```bash
cp config/company.php.example config/company.php
```

```php
return [
    'name' => 'Your Name / Business Name',
    'tax_id' => 'IT00000000000',
    'address' => 'Via Esempio 1',
    'zip' => '00100',
    'city' => 'Roma',
    'country' => 'Italia',
    'email' => 'you@example.com',
    'phone' => '+39 000 0000000',
    'iban' => 'IT00X0000000000000000000000',
    'logo' => 'images/logo.png',
];
```

Senza questo file la generazione del PDF fattura non avrà i dati dell'emittente.

## Comandi utili

| Comando | Descrizione |
|---|---|
| `php artisan test --compact` | Esegue la test suite Pest |
| `composer lint` | Formatta il codice PHP con Pint |
| `composer lint:check` | Verifica lo stile senza modificare i file |
| `composer types:check` | Analisi statica con Larastan/PHPStan |
| `composer ci:check` | Lint + format + types + test (quello che gira in CI) |
| `npm run lint` / `lint:check` | ESLint su `resources/` |
| `npm run format` / `format:check` | Prettier su `resources/` |
| `npm run types:check` | Type-check TypeScript (`vue-tsc`) |

Altri dettagli in [Sviluppo e test](Sviluppo-e-Test) e [Architettura](Architettura).
