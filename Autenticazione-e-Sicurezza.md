# Autenticazione e sicurezza

L'autenticazione è gestita da **Laravel Fortify**, con le seguenti feature abilitate (`config/fortify.php`): registrazione, reset password, verifica email, autenticazione a due fattori (2FA) e passkey.

## Registrazione e login

- **Registrazione** (`/register`): crea un nuovo account.
- **Login** (`/login`).
- **Verifica email** (`/email/verify`): richiesta dopo la registrazione — le rotte protette da `verified` (dashboard, clienti, paesi, fatture) sono accessibili solo dopo la conferma dell'indirizzo email.
- **Recupero password**: "Password dimenticata" (`/forgot-password`) invia un link di reset via email, poi reimpostazione da `/reset-password`.

## Autenticazione a due fattori (2FA)

Gestita in **Impostazioni → Sicurezza** (`/settings/security`). Basata su TOTP (app authenticator, es. Google Authenticator), con:

- Attivazione con **conferma obbligatoria** (`confirm: true`) tramite codice generato dall'app.
- **Conferma della password** richiesta prima di modificare le impostazioni 2FA (`confirmPassword: true`).
- **Codici di recovery** generati per l'accesso in caso di perdita del dispositivo.
- Al login, se il 2FA è attivo, viene richiesta una sfida aggiuntiva (`/two-factor-challenge`).

## Passkey (WebAuthn)

Sempre in **Impostazioni → Sicurezza**, è possibile registrare una o più **passkey** (chiavi di accesso WebAuthn: Face ID, Touch ID, chiavi di sicurezza fisiche, ecc.) come alternativa alla password. Anche qui è richiesta la conferma della password prima di aggiungerne o rimuoverne una.

Ogni passkey mostra nome, tipo di autenticatore, data di creazione e ultimo utilizzo.

Endpoint di discovery per i client WebAuthn: `.well-known/passkey-endpoints`.

## Conferma password

Le azioni sensibili (modifica 2FA, gestione passkey, alcune impostazioni) richiedono una **ri-conferma della password** (`RequirePassword` middleware) anche a sessione già autenticata, per proteggere da accessi non presidiati.

## Riepilogo rotte

| Rotta | Descrizione |
|---|---|
| `/register`, `/login` | Registrazione e accesso |
| `/forgot-password`, `/reset-password` | Recupero password |
| `/email/verify` | Verifica indirizzo email |
| `/two-factor-challenge` | Sfida 2FA al login |
| `/settings/security` | Gestione password, 2FA, passkey |

Vedi anche [Impostazioni](Impostazioni) per il resto del pannello utente.
