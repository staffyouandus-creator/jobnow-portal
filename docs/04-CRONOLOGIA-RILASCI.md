# 04 — Cronologia rilasci

> Le date e gli stati distinguono pacchetto preparato, installazione confermata e collaudo live. Non equiparare un pacchetto locale a un deploy.

| Versione | Sintesi | Stato |
|---|---|---|
| 5.0.11 | Baseline precedente alla correzione della pagina risultati. | Baseline storica |
| 5.0.12 | Form prima del riepilogo; feedback geolocalizzazione sotto il form; rimozione sort control; ordinamento automatico per data; provider status compatto; toolbar Distanza/Data; preservazione Job Alert, saved jobs e footer a quattro colonne. | Installazione su AlterVista confermata dall'utente |
| 5.0.13 | Job Alert spostato nella riga filtri; rimozione summary-side; compattazione spazi; link Iubenda resi link esterni standard. | Pacchetto preparato; installazione non confermata |
| 5.0.14 | Ulteriori interventi su toolbar Fonte, stato ricerca, spaziature, navbar e limite giornaliero locale. | Pacchetto preparato; screenshot successivo mostra 60 annunci, ma conferma esatta versione non acquisita |
| 5.0.15 | Conteggio provider nella stessa riga con wrap naturale; filtro Fonte multi-select checkbox. | Pacchetto preparato; installazione non confermata |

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
La patch è stata generata dalla baseline dichiarata 5.0.14. Non esiste conferma in conversazione che sia stata installata su AlterVista.
