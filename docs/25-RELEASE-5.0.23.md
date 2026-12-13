# 25 — Release unificata Job Now 5.0.23

**Data:** 13 dicembre 2026  
**Stato:** pacchetto preparato e QA locale superato; non installato su AlterVista.  
**Baseline:** frontend 5.0.22, backend 5.0.17.

## Baseline verificata

Il kit frontend 5.0.22 caricato dall'utente è integro: ZIP testato, SHA-256 interni verificati e sorgenti index.php, JS e CSS recuperati.

La pagina pubblica espone jn-version=5.0.22, generator Job Now v5.0.22 e footer Job Now v5.0.22.

I file runtime(1).php e aggregate(1).php caricati dall'utente sono stati confrontati con i sorgenti del pacchetto Backend 5.0.17. Dopo la sola rimozione delle righe vuote aggiuntive, entrambi corrispondono esattamente al codice 5.0.17. I byte originali caricati sono conservati nel rollback.

## Diagnosi Jobicy e fix integrato

Screenshot del 13/12/2026 ore 14:52 sulla pagina «Lavoro remoto»:
- CareerJet: 20 annunci;
- Jooble: 20 annunci;
- Adzuna: 20 annunci;
- Jobicy: 0 annunci.

Prova API pubblica separata:
- count=100&geo=italy → HTTP 200, jobCount=100;
- count=100&geo=italy&tag=lavoro remoto → HTTP 200, jobCount=0.

Il runtime 5.0.17 inviava la label sintetica «Lavoro remoto» come filtro full-text tag. Il runtime cumulativo 5.0.18.2 rimuove le espressioni di modalità remota dal tag e conserva le keyword reali di ruolo/skill. L'aggregatore include Jobicy per ricerche remote esplicite, generiche e nazionali, ma lo esclude da ricerche di città fisiche non remote. La cache adotta il namespace v2 per non riutilizzare le precedenti risposte vuote.

Il backend cumulativo include anche la policy locale già validata per CareerJet, Jooble e Adzuna: daily_limit=0, total_limit=1000, min_interval=3. Jobicy mantiene il proprio pacing di 1 secondo e il comportamento unlimited previsto. Non vengono resettati i contatori.

## Modifiche frontend

- JN_VERSION passa da 5.0.22 a 5.0.23; footer e metadati usano la costante unica.
- Il simbolo testuale davanti al nome azienda viene sostituito con jn-company-v5.0.23.svg, mantenendo il testo del nome.
- L'icona azienda ha dimensioni CSS 14×14.
- Restano invariate le correzioni della 5.0.22: pulizia placeholder descrizioni, icona jn-time.svg per contratto, rimozione «Aggiornato:», icone separate per data e RAL, filtri, saved jobs e caricamento progressivo.

## Contenuto del pacchetto

Un solo release kit:
- JobNow-5.0.23-PATCH-ROOT.zip: 6 file di produzione (index, JS, CSS, runtime, aggregate e SVG azienda);
- JobNow-5.0.23-ROLLBACK-5.0.22.zip: 5 file della baseline frontend 5.0.22 e backend 5.0.17;
- un README, manifest, QA report, SHA-256 e script/fixture QA.

config.php, quota-state.php, credenziali, token, database, Cron e worker email sono esclusi. Le cache legacy non vengono cancellate.

## QA locale

- PHP lint: index.php, runtime.php, aggregate.php — PASS.
- JavaScript node --check — PASS.
- QA frontend deterministico — PASS.
- QA backend deterministico — 55/55 PASS.
- Integrità ZIP patch e rollback — PASS.
- SHA-256 di tutti i file elencati — PASS.

I 55 test backend usano risposte simulate; non costituiscono richieste reali al provider. La prova API Jobicy sopra riportata è separata.

## Distribuzione

Nessun deploy remoto è stato eseguito da ChatGPT. Successivamente l'utente ha fornito uno screenshot live della pagina «Lavoro remoto» (13/12/2026, ore 15:22) che mostra CareerJet 20, Jooble 20, Adzuna 20, Jobicy 100, totale 160 annunci caricati e 20 visualizzati; la prima scheda Jobicy mostra una posizione «Da remoto · Europa». Questo conferma il comportamento Jobicy atteso nella pagina live. Lo screenshot non mostra footer o numero di versione, quindi non consente da solo di attribuire con certezza il test alla release 5.0.23. Restano da verificare la versione pubblicata e gli altri test live. Il rollback ripristina la baseline 5.0.22 + 5.0.17 senza sovrascrivere config.php o quota-state.php.
