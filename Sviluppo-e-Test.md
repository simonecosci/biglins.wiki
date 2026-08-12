# Sviluppo e test

## Convenzioni di codice

- Segui le convenzioni esistenti: controlla i file vicini per struttura, naming e approccio prima di scrivere nuovo codice.
- Nomi descrittivi (`isRegisteredForDiscounts`, non `discount()`).
- Riusa componenti/classi esistenti prima di crearne di nuovi.
- Non modificare le dipendenze (`composer.json`, `package.json`) o creare nuove directory di primo livello senza approvazione.
- I file di documentazione si creano solo se esplicitamente richiesto.
- Le chiavi primarie dei modelli sono **UUID** (`HasUuids`), eccetto `User` (auto-increment).

### PHP

- Parentesi graffe per tutte le strutture di controllo, anche una riga sola.
- Constructor property promotion; niente `__construct()` vuoto.
- Return type e type hint espliciti ovunque.
- Chiavi enum in TitleCase (`FavoritePerson`, non `favorite_person`).
- PHPDoc invece di commenti inline; array shape documentati in PHPDoc.

### Frontend

- Componenti Vue con un singolo elemento radice.
- Import delle rotte/controller backend da `@/routes` e `@/actions` (generati da Wayfinder — non hardcodare URL).
- Classi utility Tailwind v4; niente CSS ad hoc se non necessario.

## Test

Ogni modifica deve essere coperta da un test (nuovo o aggiornato), eseguito prima di considerare la modifica completa.

```bash
php artisan test --compact --filter=SomeTest   # esegue solo i test rilevanti
composer ci:check                              # CI locale completa: lint, format, types, test
```

Framework: **Pest 5**, sintassi `test()` / `it()` / `expect()`. Usa le **factory** dei modelli, non l'istanziazione manuale. Non eliminare test senza approvazione.

## Comandi principali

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

## Prima di concludere una modifica PHP

```bash
vendor/bin/pint --dirty --format agent
```

## Cosa evitare

- Astrazioni speculative, error handling per scenari che non possono verificarsi, feature flag per cose che si possono cambiare direttamente.
- Eseguire tinker o script di verifica usa e getta quando un test dimostra già il comportamento.
- Caricare un logo aziendale reale in ambienti condivisi/demo: i file finiscono in `public/images/companies/`, non versionato di proposito per gli asset caricati dagli utenti.
