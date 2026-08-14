# Biglins

**Biglins** è un'applicazione web di fatturazione pensata per liberi professionisti: anagrafica clienti, anagrafica aziende emittenti (multi-azienda, con logo), emissione fatture con righe e IVA, numerazione progressiva automatica, anteprima e generazione PDF, duplicazione fattura, scadenziario dei servizi a rinnovo (domini, hosting, manutenzioni) con rinnovo/annullamento in un click, riepilogo del fatturato da inizio anno.

Costruita con **Laravel 13** + **Inertia.js v3** + **Vue 3** (TypeScript), **Tailwind CSS v4**, autenticazione con **Laravel Fortify** (2FA, passkey).

## Guide

| Pagina | Contenuto |
|---|---|
| [Guida rapida](Guida-Rapida) | Setup locale, Docker, comandi utili |
| [Anagrafica clienti](Anagrafica-Clienti) | Gestione clienti e paesi |
| [Anagrafica aziende](Anagrafica-Aziende) | Gestione aziende emittenti, logo, azienda predefinita |
| [Fatture](Fatture) | Creazione, righe/IVA, numerazione, PDF, duplicazione, ricerca, servizi a rinnovo |
| [Dashboard](Dashboard) | Fatturato da inizio anno, scadenziario servizi a rinnovo |
| [Autenticazione e sicurezza](Autenticazione-e-Sicurezza) | Login, registrazione, 2FA, passkey, reset password |
| [Impostazioni](Impostazioni) | Profilo utente, sicurezza, aspetto |
| [Architettura](Architettura) | Stack tecnologico, struttura del progetto, schema database |
| [Sviluppo e test](Sviluppo-e-Test) | Convenzioni di codice, test, CI, linting |

## Requisiti

- PHP 8.5, Composer
- Node.js + npm
- SQLite (default) — supporta anche MySQL/PostgreSQL

## Link utili

- Repository: [simonecosci/biglins](https://github.com/simonecosci/biglins)
- [README](https://github.com/simonecosci/biglins/blob/main/README.md)
- [DATABASE.md](https://github.com/simonecosci/biglins/blob/main/DATABASE.md)
