# Fatture

La funzionalità centrale dell'applicazione. Percorso: **Fatture** nel menu principale (`/invoices`), gestita da `InvoiceController`.

## Struttura di una fattura

Ogni fattura appartiene a un [cliente](Anagrafica-Clienti) ed è composta da una o più **righe** (`invoice_rows`), ciascuna con:

| Campo | Note |
|---|---|
| `description` | Obbligatorio |
| `price` | Importo unitario (`decimal(10,2)`) |
| `vat_rate` | Aliquota IVA in percentuale (`decimal(5,2)`), applicata al `price` |

I totali della fattura non sono colonne salvate ma **calcolati al volo** dal modello `Invoice` a partire dalle righe:

- **Subtotale** = somma dei `price` di tutte le righe
- **IVA totale** = somma di `price * vat_rate / 100` per ogni riga
- **Totale** = subtotale + IVA totale

Altri campi della fattura: `invoice_date` (data), `paid` (booleana, pagata/non pagata), `note` (testo libero opzionale), `language`.

## Numerazione progressiva automatica

Il numero fattura (`number`) viene generato automaticamente alla creazione, nel formato **`{anno}-{sequenza a 4 cifre}`** (es. `2026-0001`), ed è **univoco**. La sequenza **riparte da 1 a ogni nuovo anno** (`Invoice::nextNumber()`): cerca l'ultimo numero con prefisso dell'anno corrente e incrementa di 1.

## Lingua e PDF

Ogni fattura ha una lingua (`language`) tra **Italiano**, **English**, **Español** (default `es`), che determina la localizzazione del PDF generato (`App::setLocale($invoice->language)`).

Due azioni disponibili per ogni fattura:

- **Anteprima** (`/invoices/{invoice}/pdf/preview` → vista `invoices.template`): visualizza il PDF direttamente nel browser.
- **Download PDF** (`/invoices/{invoice}/pdf`): genera e scarica il PDF (libreria `barryvdh/laravel-dompdf`), con nome file basato sul numero fattura.

Il PDF include i dati dell'emittente configurati in `config/company.php` (vedi [Guida rapida](Guida-Rapida#dati-dellemittente-per-il-pdf)) oltre ai dati del cliente e delle righe fattura.

## Duplicazione fattura

Dall'elenco fatture è possibile duplicare una fattura esistente: si apre il form di creazione precompilato (`/invoices/create?duplicate={id}`) con **cliente, lingua, note e tutte le righe** copiate dalla fattura sorgente. Il **numero** viene rigenerato automaticamente (non copiato) secondo la numerazione progressiva.

## Elenco e ricerca

L'elenco fatture (`/invoices`) supporta ricerca full-text su **numero fattura** e **nome cliente**, ordinato per numero decrescente, con paginazione (15 per pagina).

## Eliminazione

L'eliminazione di una fattura elimina automaticamente tutte le sue righe (`cascadeOnDelete`).
