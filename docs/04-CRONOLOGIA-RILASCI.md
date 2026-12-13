# 04 — Cronologia rilasci

> Le date e gli stati distinguono pacchetto preparato, installazione confermata e collaudo live. Non equiparare un pacchetto locale a un deploy.

| Versione | Sintesi | Stato |
|---|---|---|
| 5.0.11 | Baseline precedente alla correzione della pagina risultati. | Baseline storica |
| 5.0.12 | Form prima del riepilogo; feedback geolocalizzazione sotto il form; rimozione sort control; ordinamento automatico per data; provider status compatto; toolbar Distanza/Data; preservazione Job Alert, saved jobs e footer a quattro colonne. | Installazione su AlterVista confermata dall'utente |
| 5.0.13 | Job Alert spostato nella riga filtri; rimozione summary-side; compattazione spazi; link Iubenda resi link esterni standard. | Pacchetto preparato; installazione non confermata |
| 5.0.14 | Ulteriori interventi su toolbar Fonte, stato ricerca, spaziature, navbar e limite giornaliero locale. | Ultima versione confermata osservata in produzione |
| 5.0.15 | Conteggio provider nella stessa riga con wrap naturale; filtro Fonte multi-select checkbox. | Inclusa cumulativamente nella 5.0.17; nessuna installazione separata necessaria |
| 5.0.16 | Hotfix backend-only: deduplicazione cross-provider conservativa, metriche e messaggio quota. Un solo file: `api/jn-private/aggregate.php`. | Installazione confermata; l'utente riferisce che sembra funzionare. Un precedente test aveva rilevato un blocco quota, non più riferito nelle verifiche successive; causa non isolata |
| 5.0.17 | Patch frontend cumulativa: include le modifiche 5.0.15, rimuove link correlati nelle card, aggiorna CTA, uniforma heading rail, sposta breadcrumb località e aggiunge versione discreta nel footer da costante unica. Cinque file frontend. | Installazione confermata dall'utente; l'utente riferisce che sembra funzionare. QA locale PASS; retest browser indipendente post-installazione non eseguito |

## Requisiti di ogni rilascio
- Baseline effettiva identificata e verificata.
- Patch incrementale con soli file necessari.
- Rollback esatto alla baseline.
- Manifest file con dimensioni e SHA-256.
- Checksum dei pacchetti.
- QA locale (lint, sintassi, test unitari/fixture).
- Collaudo live separato e dichiarato solo se eseguito.
- Istruzioni installazione e verifica cache.
- Nessuna credenziale o configurazione privata nel pacchetto pubblico.

## Nota sulla versione 5.0.15
La patch frontend è stata generata dalla baseline dichiarata 5.0.14. Non esiste conferma in conversazione che sia stata installata su AlterVista.

## Nota sulla versione 5.0.16
È un hotfix backend-only compatibile con il contratto runtime 5.0.14 e con le UI 5.0.14/5.0.15. Non sostituisce `runtime.php` e non cambia i parametri cache-busting del frontend. Il pacchetto contiene solo `api/jn-private/aggregate.php`; il rollback ripristina il file originale ricevuto per l'audit. Prima di installare, scaricare comunque una copia aggiornata del file live.


## Requisito footer — completato nella 5.0.17
La dicitura discreta Job Now v5.0.17 è stata inserita accanto al copyright, con stile secondario e versione derivata da una sola costante.


## Nota sulla versione 5.0.17
La patch è cumulativa dalla baseline 5.0.14 e include le modifiche frontend 5.0.15, così non richiede un passaggio separato. Sono disponibili rollback distinti per baseline 5.0.14 e 5.0.15. Non include file backend e non modifica la 5.0.16 installata. Dettaglio: docs/13-UI-RELEASE-5.0.17.md.


## Aggiornamento installazione — 13 dicembre 2026
L'utente conferma che sia la 5.0.16 backend sia la 5.0.17 frontend sono installate su AlterVista e sembrano funzionare correttamente. Il precedente errore quota resta documentato come risultato di un test precedente; non è stato eseguito un nuovo retest browser indipendente dopo la conferma dell'utente.
