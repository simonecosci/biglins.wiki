# Quick Start

## Local setup

```bash
composer install
npm install
cp .env.example .env
php artisan key:generate
touch database/database.sqlite
php artisan migrate
npm run build   # or npm run dev in another terminal
```

Start the dev environment (server, queue worker, Vite) with a single command:

```bash
composer run dev
```

The app runs at `http://localhost:8080` (see `APP_URL` in `.env`; `composer run dev` starts `php artisan serve --port=8080` to match the Docker setup).

## Docker Setup

```bash
docker compose up -d --build
docker compose run --rm app php artisan migrate --force   # first run only
```

The app runs at `http://localhost:8080` (port configurable via `APP_PORT` in `.env`). The image uses PHP-FPM + nginx + queue worker on Debian trixie, managed by supervisord (see `Dockerfile` and `docker-compose.yml` in the repository).

### HTTPS

Set `SSL_MODE` in `.env` to terminate TLS at nginx (default `none` — HTTP only, unchanged):

| `SSL_MODE` | Behavior |
|---|---|
| `none` (default) | HTTP only on `:80`. |
| `selfsigned` | Self-signed certificate generated for `APP_URL`'s host, persisted in the `certs` volume. `:80` redirects to `:443`. |
| `certbot` | Let's Encrypt certificate via HTTP-01, auto-renewed daily. Requires `APP_URL` to be a publicly reachable domain and `CERTBOT_EMAIL` to be set. |
| `custom` | Bring your own certificate: place `fullchain.pem`/`privkey.pem` issued by your own CA into the `certs` volume under `custom/` before starting the container. |

HTTPS is served on `${APP_HTTPS_PORT:-8443}` (host) → `:443` (container).

## Issuer data for the PDF

The data of the entity issuing invoices (name, VAT number, address, IBAN, logo) is managed from within the app itself, under **Companies** (`/companies`) — no longer via a configuration file. On first run, create at least one company from the UI; the first one created automatically becomes the default, preselected when creating a new invoice. See [Companies](Companies) for details.

## Useful commands

| Command | Description |
|---|---|
| `php artisan test --compact` | Run the Pest test suite |
| `composer lint` | Format PHP code with Pint |
| `composer lint:check` | Check code style without modifying files |
| `composer types:check` | Static analysis with Larastan/PHPStan |
| `composer ci:check` | Lint + format + types + test (what runs in CI) |
| `npm run lint` / `lint:check` | ESLint on `resources/` |
| `npm run format` / `format:check` | Prettier on `resources/` |
| `npm run types:check` | TypeScript type-check (`vue-tsc`) |

More details in [Development and Testing](Development-and-Testing) and [Architecture](Architecture).
