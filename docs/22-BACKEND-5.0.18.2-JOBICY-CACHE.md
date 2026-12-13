# 22 — Backend 5.0.18.2: Jobicy cache invalidation

**Data:** 13 dicembre 2026  
**Componente:** backend-only, patch cumulativa  
**Baseline:** backend 5.0.18; include il fix runtime 5.0.18.1  
**Frontend:** 5.0.22 invariato  
**Stato:** patch preparata e QA locale superato; installazione e QA live pendenti.

## Evidenza live

La verifica in sola lettura della pagina `/IT/+/Lavoro-remoto` ha mostrato:
- CareerJet: 20;
- Jooble: 20;
- Adzuna: 20;
- Jobicy: 0.

La pagina «Field account» mostrata dall'utente aveva invece restituito 19 annunci Jobicy. La toolbar riconosce Jobicy in entrambi i casi.

## Causa tecnica probabile

La 5.0.18.1 corregge la costruzione della richiesta: la stringa sintetica «Lavoro remoto» non viene inviata al parametro Jobicy `tag`, che è un filtro full-text.

Tuttavia, la cache Jobicy usava ancora la stessa chiave basata su keyword/geo/count. L'aggregatore memorizza anche risposte normalizzate valide con zero annunci. Quindi una risposta vuota ottenuta dalla precedente richiesta con tag letterale può continuare a essere restituita per il TTL di un'ora anche dopo l'aggiornamento del runtime.

Questa causa è riprodotta deterministicamente con fixture e spiega la differenza tra la ricerca generica e «Field account». La cache live non è stata letta direttamente, pertanto la diagnosi è altamente probabile ma non ancora confermata sul file server.

## Semantica ufficiale Jobicy

La documentazione ufficiale descrive l'endpoint come feed di annunci da remoto; `tag` è un filtro keyword sul contenuto e `jobGeo` indica l'area geografica di eleggibilità, per esempio Anywhere. Pertanto:
- «Lavoro remoto» è un'intenzione/filtro, non una keyword da inviare a `tag`;
- `geo=italy` limita l'eleggibilità geografica;
- tutte le offerte restituite dall'API sono remote;
- Italia, Europa, Ovunque, EMEA e altre aree vanno conservate e mostrate come «Da remoto · [area]»;
- non filtrare via Europe/Anywhere/EMEA o Italia come se fossero località fisiche non remote.

Fonte: https://github.com/Jobicy/remote-jobs-api/blob/main/README.md

## Modifiche cumulative

La 5.0.18.2 è un pacchetto cumulativo e sostituisce due file:
- `api/jn-private/runtime.php`: include il fix 5.0.18.1 che omette i termini sintetici remote/lavoro dal parametro `tag`, mantenendo le keyword di ruolo/skill reali;
- `api/jn-private/aggregate.php`: introduce il namespace `jobicy-cache-v2` nella chiave cache.

La vecchia cache non viene cancellata né riscritta. La nuova chiave non può leggere le vecchie entry. Al primo fetch valido la nuova risposta viene salvata con la chiave v2; le vecchie entry saranno eliminate dalla normale pulizia temporale/limite di dimensione.

Nessuna modifica a `config.php`, `quota-state.php`, quote, pacing, contatori, database, token, autenticazione, frontend, Job Alert o Web Push.

## File e rollback

Patch ROOT:
- `api/jn-private/runtime.php`;
- `api/jn-private/aggregate.php`.

Rollback:
- `api/jn-private/runtime.php` della baseline 5.0.18;
- `api/jn-private/aggregate.php` della baseline 5.0.18.

Il pacchetto è cumulativo: non è necessario installare prima la 5.0.18.1 separatamente.

## QA locale

55 test deterministici PASS:
- runtime 5.0.18.1: keyword sintetiche remote non inviate a `tag`;
- keyword reali preservate;
- Jobicy incluso nel preset generico «Lavoro remoto»;
- nuova cache key diversa da quella legacy;
- vecchia risposta vuota non riutilizzata;
- nuova risposta non vuota salvata e riletta;
- provider fan-out, filtro città, quote, contatori e pacing senza regressioni.

PHP lint su runtime, aggregate e QA script: PASS.

Nessuna chiamata API reale è stata effettuata; nessun deploy su AlterVista.

## Installazione

1. Eseguire backup aggiornato di `runtime.php`, `aggregate.php`, `config.php` e `quota-state.php`.
2. Estrarre `JobNow-Backend-5.0.18.2-PATCH-ROOT.zip`.
3. Sostituire entrambi i file `runtime.php` e `aggregate.php` in `api/jn-private/`.
4. Non sostituire `config.php` o `quota-state.php`.
5. Non cancellare manualmente `jobicy-cache.php`: la nuova chiave v2 bypassa le entry precedenti.

## QA live pendente

- Ripetere `/IT/+/Lavoro-remoto`: verificare Jobicy > 0 se il feed Jobicy ha annunci eleggibili pubblicati nella finestra API.
- Verificare che le card Jobicy mostrino «Da remoto · [area]».
- Ricerca «Sviluppatore remoto»: verificare che la keyword «Sviluppatore» sia ancora usata come filtro.
- Ricerca fisica Milano: Jobicy deve restare escluso.
- Verificare che le fonti CareerJet, Jooble e Adzuna continuino a rispondere.

Il feed pubblico Jobicy restituisce annunci recenti nella propria finestra temporale; zero risultati può ancora essere un esito valido se nessun annuncio corrisponde ai filtri. Non è garantito un conteggio minimo.

## Stato di distribuzione aggiornato — 13 dicembre 2026

Questo documento descrive un work package tecnico interno, non una release autonoma da installare. In seguito alla decisione dell'utente, le correzioni descritte qui confluiranno nella prossima release full-site unica **Job Now 5.0.23**, insieme a tutte le modifiche frontend approvate.

Non installare autonomamente il pacchetto 5.0.18.2. Non consegnare release backend separate. Il fix cache v2 e il runtime 5.0.18.1 devono essere integrati nella build unificata, sottoposti a QA integrato e inclusi nel solo ZIP full-site con rollback coordinato.

## Prova API live e confronto baseline — 13 dicembre 2026, ore 14:52

L'endpoint pubblico Jobicy restituisce 100 annunci con `count=100&geo=italy`, ma 0 con il parametro aggiuntivo `tag=lavoro remoto`.

I sorgenti runtime/aggregate forniti dall'utente corrispondono al pacchetto Backend 5.0.17 dopo normalizzazione della spaziatura. Il runtime 5.0.17 genera il tag letterale; il runtime della patch 5.0.18.2 lo omette per la ricerca remota generica.

Il QA harness incluso nel kit è stato rieseguito: 55/55 PASS; PHP lint runtime, aggregate e QA harness PASS.

Questo documento descrive un work package tecnico interno, non una release installabile autonoma. Il fix confluirà nella sola release full-site 5.0.23.
