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
| 5.0.18 | Filtro geografico Distanza con Haversine, origine da comune o GPS esplicito, dataset comuni italiani, disambiguazione provincia/regione, conteggio annunci senza località risolvibile. Solo frontend; 5 file (4 sostituzioni + 1 nuovo JS). | Installazione confermata dall'utente; riferisce che sembra funzionare. QA locale PASS; retest indipendente live non eseguito |
| 5.0.19 | Caricamento progressivo manuale di 20 annunci, buffer client-side, nessuno scroll infinito, conteggio visualizzati/caricati, deduplicazione e ordinamento globale prima dello slice. | Funzionalità inclusa cumulativamente nella 5.0.21; utente conferma il funzionamento live |
| 5.0.20 | Aggiornamento collegamenti Privacy/Cookie Iubenda con identificativo 67725681 e loader `iubenda.js` condiviso; correzioni intermedie footer/versione. | Assorbita nella baseline frontend 5.0.21 |
| 5.0.21 frontend | Correzione evento click che bloccava la navigazione dei link directory nel footer; nuove icone SVG gialle per data di pubblicazione e compenso/RAL; mantenimento versioning e funzionalità progressive. | Installazione su AlterVista confermata dall'utente; riferisce che ora tutto funziona correttamente. QA locale PASS; retest browser indipendente non dichiarato |
| 5.0.17 backend | Nuovo provider Jobicy per annunci remote eleggibili in Italia; cache 1h, pacing 1 req/sec, normalizzazione e link/attribuzione Jobicy. Due file privati backend. | Pacchetto preparato; 30 test locali PASS; installazione su AlterVista pendente |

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


## Nota sulla versione 5.0.18
La 5.0.18 modifica esclusivamente frontend: `index.php`, `inc/jn-search-results-v5.php`, `assets/css/jn-home-v5.css`, `assets/js/jn-aggregate-search.js` e il nuovo `assets/js/jn-distance-core.js`. Il dataset è un asset pubblico esterno versionato e fissato a un commit immutabile del repository Job Now. Non modifica API/provider, quote, pacing, token, database, Cron o worker email. Il filtro usa coordinate comunali indicative e distanza in linea d'aria; non equivale a geocodifica degli indirizzi delle singole offerte. Il Job Alert email non accetta un raggio e viene bloccato lato UI se il raggio è attivo. Dettaglio: docs/14-GEO-DISTANCE-5.0.18.md.


## Nota sulla versione 5.0.19
La 5.0.19 mostra al massimo 20 annunci iniziali. Il pulsante manuale «Carica altri 20 annunci» rivela prima i risultati già presenti nel buffer locale, senza consumare altre richieste ai provider; soltanto quando il buffer è esaurito viene interrogata la pagina aggregata successiva. Il set caricato viene deduplicato e ordinato globalmente per data decrescente prima della porzione visibile. Non viene usato scroll infinito. La patch sostituisce tre file frontend (`index.php`, `inc/jn-search-results-v5.php`, `assets/js/jn-aggregate-search.js`) e non modifica il backend 5.0.16 né provider, API, quote, pacing, token, DB, Cron o worker email. QA locale PASS; deploy non eseguito. Dettaglio: docs/15-PROGRESSIVE-RESULTS-5.0.19.md.


## Conferma installazione 5.0.21 — 13 dicembre 2026

L'utente ha confermato che dopo l'installazione della 5.0.21 tutto funziona correttamente. In particolare sono chiusi, secondo verifica funzionale dell'utente, il problema dei link delle quattro directory del footer e l'aggiornamento delle icone di data e compenso/RAL. La baseline frontend operativa registrata è 5.0.21; il backend resta 5.0.16. La conferma utente non viene presentata come esito di un nuovo collaudo browser autonomo.


## Release frontend 5.0.22 — preparata, installazione pendente

Baseline: frontend 5.0.21; backend 5.0.16 invariato.

La patch sostituisce tre file frontend: `index.php`, `assets/js/jn-aggregate-search.js`, `assets/css/jn-home-v5.css`. Rimuove i placeholder di template non risolti dalle descrizioni in ingresso e al rendering, non mostra il paragrafo quando resta soltanto un token, e usa l'asset già presente `assets/img/ico/jn-time.svg` per il metadato `job.contract`, rimuove il prefisso «Aggiornato:» dalla data e conserva le icone gialle di data e RAL. QA locale PASS; installazione e QA live pendenti. Pacchetto completo con rollback 5.0.21, manifest e checksum SHA-256. Dettaglio: `docs/17-RELEASE-5.0.22.md`.


## Nota backend 5.0.17 — pilot Jobicy

La patch backend 5.0.17 parte dal backend 5.0.16 e sostituisce `api/jn-private/runtime.php` e `api/jn-private/aggregate.php`. Aggiunge Jobicy come provider pubblico senza credenziali, con `geo=italy`, filtro keyword, cache privata TTL 1h, pacing 1 req/sec e fino a 100 record per query. La UI esistente continua a mostrare i record 20 alla volta dal buffer client-side. Il cursore opaco oltre i primi 100 non è ancora implementato. I provider CareerJet, Jooble e Adzuna mantengono configurazioni, quote e pacing precedenti. QA locale 30 test PASS; probe API esterno PASS; installazione/QA live pendenti. Il pacchetto contiene rollback 5.0.16, manifest e checksum. Dettaglio: `docs/19-BACKEND-5.0.17-JOBICY.md`.

La release backend 5.0.17 non è da confondere con la storica release frontend 5.0.17.

## 5.0.18 backend — API Recovery & Search Relevance

La release backend 5.0.18 parte dai sorgenti 5.0.17 scaricati da AlterVista e verificati contro il pacchetto di baseline. Corregge il blocco causato dall'interpretazione errata di `daily_limit=0` e applica i limiti locali autorizzati: 1.000 chiamate totali per CareerJet, Jooble e Adzuna, nessun tetto giornaliero locale, pacing di 3 secondi. I contatori persistenti non vengono azzerati; quote e risposte HTTP esterne restano rispettate.

L'aggregatore esclude Jobicy dalle ricerche per città fisica e lo include per query remote esplicite, ricerche senza località e ricerche nazionali Italia. Patch backend-only con due file, rollback 5.0.17, QA 43 test PASS, manifest e checksum. Installazione e QA live su AlterVista pendenti.

Dettaglio: `docs/20-BACKEND-5.0.18-API-RECOVERY.md`.

## Nuova politica dal 13 dicembre 2026 — release full-site unificata

L'utente ha richiesto di non separare più release backend e frontend. Da questa decisione:
- esiste una sola numerazione pubblica per Job Now;
- ogni consegna è un unico release kit full-site, con tutti i file modificati lato UI, API e backend;
- un solo manifest, SHA-256, QA integrato, istruzioni e rollback coordinato;
- nessuna installazione di patch backend/frontend indipendenti;
- le etichette 5.0.18, 5.0.18.1 e 5.0.18.2 restano riferimenti storici interni alle lavorazioni backend, non versioni da distribuire separatamente.

## Prossima release unica — Job Now 5.0.23

La 5.0.23 è la prossima release pubblica full-site. Dovrà integrare:
- fix backend per semantica quote e limiti locali autorizzati (daily_limit=0, total_limit=1000 per CareerJet/Jooble/Adzuna, pacing 3 secondi), senza reset contatori;
- correzione Jobicy della query remota e invalidazione della cache legacy tramite namespace v2;
- regole di pertinenza geografica per ricerca città, remote e nazionale;
- modifiche frontend già pianificate, inclusa l'icona azienda accanto al nome nelle card e ogni correzione visuale approvata;
- un'unica versione visibile nel footer e nei punti UI pertinenti.

La 5.0.23 non è ancora pronta né installabile. I work package backend 5.0.18.x non devono essere installati autonomamente. Serve QA integrato completo e un solo pacchetto di deploy/rollback.

## Job Now 5.0.23 — release unificata (13 dicembre 2026)

La release full-site 5.0.23 è stata installata dall'utente e riferita come funzionante. Integra la correzione Jobicy per le ricerche remote generiche, cache v2, icona azienda nei metadati e mantenimento delle modifiche UI precedenti. Screenshot live: 20 CareerJet, 20 Jooble, 20 Adzuna, 100 Jobicy; 160 caricati, 20 visualizzati.

## Job Now 5.0.24 — candidato unificato (13 dicembre 2026)

Preparato un unico kit full-site che aggiunge il pilot ATS Lever/Sysdig. Include allowlist rigida del board, filtro Italy-only, cache privata TTL 1h, URL originale, guardrail locali e rollback a 5.0.23. QA: 55 regressione backend + 22 Lever + 7 frontend PASS; PHP lint 3/3 e Node syntax PASS. Stato: preparato, non installato.


## Job Now 5.0.25 — release unificata candidata (14 dicembre 2026)

La 5.0.25 parte dalla baseline live 5.0.24 e unifica cursor pagination Jobicy (fino a 500 annunci), board Lever Sysdig+WorkWave, isolamento errori per board, feed RSS Jobicy per le directory e popolamento dinamico delle quattro pagine preset. La versione centrale JN_VERSION viene aggiornata in index.php; inc/footer.php non viene sostituito.

La PATCH-ROOT contiene sette file (cinque sostituzioni e due nuovi); il rollback ripristina i cinque file sostituiti alla 5.0.24. QA locale: 42/42 test, PHP lint 6/6, rendering directory 4/4 e ZIP integrity PASS. Il container non dispone di cURL/DNS esterno, quindi fetch RSS/cURL live e QA end-to-end su AlterVista sono ancora pendenti. **Installazione non confermata: non trattare 5.0.25 come versione di produzione.** Dettaglio: docs/27-RELEASE-5.0.25.md.
