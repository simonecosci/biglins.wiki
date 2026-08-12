# Anagrafica clienti

Gestione dei clienti a cui vengono emesse le fatture, e dei paesi usati come lookup nell'indirizzo cliente.

## Clienti

Percorso: **Clienti** nel menu principale (`/customers`).

CRUD completo (elenco, creazione, modifica, eliminazione) gestito da `CustomerController`.

Campi del cliente:

| Campo | Obbligatorio | Note |
|---|---|---|
| `name` | Sì | Ragione sociale / nominativo |
| `address`, `zip`, `city`, `state` | No | Indirizzo |
| `email`, `web`, `phone` | No | Contatti |
| `nif` | No | Codice fiscale / partita IVA |
| `country` | No | Selezionato dall'elenco [Paesi](#paesi) |

### Elenco e ricerca

L'elenco clienti (`/customers`) supporta ricerca full-text su **nome** ed **email**, con paginazione (15 per pagina) e mantenimento dei filtri nella query string.

### Eliminazione

Un cliente con fatture associate **non può essere eliminato** (vincolo `restrictOnDelete` sulla relazione fattura → cliente): bisogna prima eliminare o riassegnare le fatture collegate.

## Paesi

Percorso: **Paesi** nel menu principale (`/countries`).

Tabella di lookup semplice (nome univoco) usata come paese del cliente. CRUD completo (elenco con ricerca e paginazione, creazione, modifica, eliminazione) gestito da `CountryController`. L'eliminazione di un paese associato a un cliente imposta `country_id` a `null` sul cliente (`nullOnDelete`), senza bloccare l'operazione.
