# Impostazioni

Pannello utente raggiungibile da `/settings` (redirect automatico a `/settings/profile`).

## Profilo (`/settings/profile`)

- Modifica nome ed email dell'account.
- Se l'email viene cambiata, lo stato di **verifica email** viene azzerato e va ri-confermato.
- **Eliminazione account**: elimina definitivamente l'utente, invalida la sessione e rigenera il token CSRF.

## Sicurezza (`/settings/security`)

Password, 2FA e passkey — vedi [Autenticazione e sicurezza](Autenticazione-e-Sicurezza) per il dettaglio completo. L'accesso alla pagina richiede conferma password (`RequirePassword`).

## Aspetto (`/settings/appearance`)

Tema dell'interfaccia: **chiaro**, **scuro** o **automatico** (in base alle preferenze di sistema).
