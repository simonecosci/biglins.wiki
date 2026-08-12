# Anagrafica aziende

Gestione delle aziende/entità che possono emettere fatture. Sostituisce il vecchio file di configurazione `config/company.php`: ogni fattura ora è collegata a una company tramite `company_id`, scelta in creazione o modifica.

Percorso: **Companies** nel menu principale (`/companies`).

CRUD completo (elenco, creazione, modifica, eliminazione) gestito da `CompanyController`.

Campi della company:

| Campo | Obbligatorio | Note |
|---|---|---|
| `name` | Sì | Ragione sociale |
| `tax_id` | No | Partita IVA / codice fiscale |
| `address`, `zip`, `city` | No | Indirizzo |
| `country` | No | Selezionato dall'elenco [Paesi](Anagrafica-Clienti#paesi) |
| `email`, `phone` | No | Contatti |
| `iban` | No | Coordinate bancarie |
| `logo` | No | Immagine caricata via upload (vedi sotto) |
| `is_default` | — | Gestito dall'app, non modificabile a mano nel form come campo libero |

## Logo

Il logo si carica come upload nel form (non più un percorso file da configurare a mano). Formati accettati: JPEG, PNG, SVG, WEBP, max 2MB. Viene salvato in `public/images/companies/{company_id}.{estensione}` e referenziato nel PDF fattura tramite lo stesso meccanismo di prima (embed base64 nel template DomPDF). Sostituire il logo elimina il file precedente; è possibile rimuoverlo senza caricarne uno nuovo.

## Company predefinita

Una sola company può essere marcata come **predefinita** (`is_default`): impostarne una nuova azzera automaticamente il flag sulle altre. La prima company creata nel sistema diventa predefinita in automatico. In fase di creazione di una nuova fattura, la company predefinita viene preselezionata nel form.

## Eliminazione

Una company con fatture associate **non può essere eliminata**: l'operazione viene rifiutata con un messaggio d'errore esplicito (oltre al vincolo `restrictOnDelete` a livello database).

## Collegamento con le fatture

Ogni fattura ha un campo `company_id` obbligatorio, selezionabile tramite menu a tendina nel form di creazione/modifica fattura. Il PDF/anteprima fattura (vedi [Fatture](Fatture)) usa i dati della company collegata al posto del vecchio `config('company.*')`.
