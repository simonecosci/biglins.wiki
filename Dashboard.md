# Dashboard

Percorso: `/dashboard` (`DashboardController`), prima pagina dopo il login. Mostra due sezioni, entrambe **filtrate sulla company attiva** in quel momento (vedi [Anagrafica aziende](Anagrafica-Aziende) per il cambio company).

## Fatturato da inizio anno

Una card in cima alla pagina riporta il **totale fatturato** (IVA inclusa) della company attiva dal 1° gennaio dell'anno corrente ad oggi, sommando il `total` di tutte le fatture emesse in quel periodo (`invoice_date` compresa tra inizio anno e oggi), **indipendentemente dal fatto che siano già state pagate o meno**: "fatturato" è ciò che è stato emesso, non ciò che è stato incassato.

## Scadenziario

Sotto la card del fatturato, il widget **Scadenziario** mostra i [servizi a rinnovo](Fatture#servizi-a-rinnovo-scadenziario) (righe fattura con data di scadenza) ancora attivi:

- **Due contatori**: numero di servizi **scaduti** (rosso) e numero di servizi **in scadenza nei prossimi 30 giorni** (arancione).
- **Elenco raggruppato per fattura**: ogni scheda mostra il cliente, il numero fattura, le singole righe in scadenza (descrizione, prezzo, data) e il totale del gruppo, con un badge di stato complessivo — rosso se almeno una riga è scaduta, arancione se almeno una è in scadenza entro 30 giorni, verde altrimenti.

Da ogni scheda sono disponibili due azioni:

- **Rinnova gruppo**: crea una **nuova fattura** per lo stesso cliente/company, con una riga per ciascun servizio del gruppo (stessa descrizione/quantità/prezzo/IVA) e **nuova data di scadenza = vecchia data + 1 anno**. Le righe originali vengono marcate come **annullate** (non vengono duplicate di nuovo la volta successiva). Dopo il rinnovo si viene portati direttamente sulla fattura appena creata per rivederla/correggerla prima di salvarla definitivamente.
- **Annulla gruppo** (o **Annulla** sulla singola riga): marca la/le riga/righe come non da rinnovare, rimuovendole dallo scadenziario attivo. È sempre richiesta una conferma prima di procedere.

Per **riattivare** una riga annullata (o annullarne una senza passare dalla Dashboard) si può anche intervenire direttamente dal form di modifica della fattura — vedi [Fatture](Fatture#servizi-a-rinnovo-scadenziario).

## Isolamento multi-company

Sia il fatturato che lo scadenziario sono calcolati **solo** sulle fatture della company attualmente selezionata (`App\Support\CurrentCompany::resolve()`); cambiando company dal selettore, la Dashboard si aggiorna di conseguenza.
