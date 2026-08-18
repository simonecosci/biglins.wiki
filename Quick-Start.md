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

The app runs at `http://localhost` (see `APP_URL` in `.env`; `composer run dev` starts `php artisan serve --port=8080` to match the Docker setup).

## Docker Setup

```bash
docker compose up -d --build
docker compose run --rm app php artisan migrate --force   # first run only
```

The app runs at `http://localhost` (port configurable via `APP_PORT` in `.env`). The image uses PHP-FPM + nginx + queue worker on Debian trixie, managed by supervisord (see `Dockerfile` and `docker-compose.yml` in the repository).

### HTTPS

Set `SSL_MODE` in `.env` to terminate TLS at nginx (default `none` — HTTP only, unchanged):

| `SSL_MODE` | Behavior |
|---|---|
| `none` (default) | HTTP only, on the HTTP port. |
| `selfsigned` | Self-signed certificate generated for `APP_URL`'s host, persisted in the `certs` volume. The HTTP port redirects to the HTTPS port. |
| `certbot` | Let's Encrypt certificate via HTTP-01, auto-renewed daily. Requires `APP_URL` to be a publicly reachable domain and `CERTBOT_EMAIL` to be set. |
| `custom` | Bring your own certificate: place `fullchain.pem`/`privkey.pem` issued by your own CA into the `certs` volume under `custom/` before starting the container. |

HTTPS is served on `443` (host) → `:8443` (container).

`certbot` and `custom` require a real `APP_URL` set in `.env` (not the default `http://localhost`), since the certificate domain is derived from its host.

## Running rootless

The container always listens internally on the unprivileged ports `8080`/`8443` (mapped to host `80`/`443` — or whatever you choose — via `docker run -p` / `docker-compose.yml`), so no `CAP_NET_BIND_SERVICE` is ever required and the port mapping is identical whether the container runs as root or as an arbitrary non-root UID.

The image also auto-detects whether it's running as root or as an arbitrary non-root UID and adjusts itself accordingly — no build flag needed. When started as a non-root UID:

- Ownership fixups (`chown`) are skipped in favor of group-writable permissions baked into the image at build time, following the OpenShift arbitrary-UID convention: the container's runtime GID must be **0** (as a primary or supplementary group).
- A synthetic `/etc/passwd` entry is generated via `nss_wrapper` for UIDs that don't already have one, so `getpwuid()`-dependent tooling (OpenSSL, Certbot, some PHP extensions) keeps working.

Example with plain `docker run`:

```bash
docker run --user 1000:0 -p 80:8080 -p 443:8443 --env-file .env simonecosci/biglins
```

On Kubernetes/OpenShift, set `securityContext.runAsUser` to any UID and `securityContext.runAsGroup: 0` (OpenShift's default restricted SCC does this automatically, so most deployments need no `securityContext` at all).

**Caveat:** for `storage`/`database`/`certs` backed by a fresh Docker/Podman named volume, the image's baked permissions carry over automatically on first mount. Kubernetes PersistentVolumeClaims don't get this treatment — if your storage provisioner doesn't already grant group-0 write access, set a matching `fsGroup` in the pod's `securityContext`.

## Quick start with Docker Compose (recommended)

```yaml
services:
  app:
    build:
      context: .
      dockerfile: Dockerfile
    user: 1001:0              # needed only if it should run rootless
    logging:
      options:
        max-size: '10m'
        max-file: '3'
    ports:
      - '80:8080'
      - '443:8443'
    env_file:
      - .env
    environment:
      DB_CONNECTION: sqlite
      DB_DATABASE: /data/database.sqlite
    volumes:
      - storage:/app/storage
      - database:/data
      - logos:/app/public/images/companies
      - certs:/certs
    restart: unless-stopped

volumes:
  storage:
  database:
  logos:
  certs:
```

## MCP server (AI agent integration)

Biglins can be driven by AI agents (Claude, etc.) via [MCP](https://modelcontextprotocol.io/) — creating customers, estimations, and invoices, and sending them by email. Local (desktop app) and Docker deployments use different transports; see [MCP Server](MCP-Server) for setup and client configuration.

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
