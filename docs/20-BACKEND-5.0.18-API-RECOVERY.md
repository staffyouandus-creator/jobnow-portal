# 20 — Backend 5.0.18: API Recovery & Search Relevance

**Data:** 13 dicembre 2026  
**Componente:** backend-only  
**Baseline:** backend 5.0.17; frontend 5.0.22 invariato  
**Stato:** patch preparata e QA locale superato; installazione su AlterVista pendente.

## Audit della baseline

Sono stati ricevuti:
- `api/jn-private/runtime.php`;
- `api/jn-private/aggregate.php`;
- `api/jn-private/config.php` con credenziali oscurate;
- `api/jn-private/quota-state.php`;
- pacchetto backend 5.0.17.

I due sorgenti scaricati da AlterVista corrispondono ai file del pacchetto 5.0.17 dopo normalizzazione delle terminazioni di riga. La baseline della patch è quindi verificata.

## Causa della regressione

In `jn_reserve()` la condizione precedente bloccava le richieste se `daily_limit <= 0`. Questo rendeva il valore zero una condizione di blocco, mentre la decisione di progetto è che zero disattivi esclusivamente il limite giornaliero locale.

I contatori forniti in `quota-state.php`:

| Provider | Contatore giornaliero | Totale persistente | Vecchio limite totale |
|---|---:|---:|---:|
| CareerJet | 196 | 446 | 250 |
| Jooble | 7 | 507 | 500 |
| Adzuna | 5 | 255 | 250 |
| Jobicy | 2 | 2 | Nessun tetto locale |

CareerJet, Jooble e Adzuna avevano superato i vecchi limiti totali locali. Tutti e tre restano sotto il nuovo limite autorizzato di 1.000.

## Modifiche runtime 5.0.18

La policy effettiva viene applicata dopo il caricamento della configurazione privata, senza sostituire `config.php`:

| Provider | Limite giornaliero locale | Limite totale locale | Pacing |
|---|---:|---:|---:|
| CareerJet | Disattivato (0) | 1.000 | 3 secondi |
| Jooble | Disattivato (0) | 1.000 | 3 secondi |
| Adzuna | Disattivato (0) | 1.000 | 3 secondi |

La nuova condizione:
- applica il tetto giornaliero soltanto quando `daily_limit > 0`;
- continua ad applicare il tetto totale;
- continua ad applicare il pacing;
- continua a registrare ogni tentativo, compresi quelli che ricevono errori;
- non azzera né riscrive artificialmente i contatori;
- non modifica o aggira quote, autenticazione, credenziali e risposte HTTP dei provider esterni.

Il valore zero non significa illimitato per il totale: il limite totale effettivo è fissato a 1.000 per ciascun provider. Jobicy mantiene la propria policy separata già introdotta nella 5.0.17.

## Pertinenza geografica Jobicy

L'endpoint Jobicy configurato usa `geo=italy`, che individua offerte remote eleggibili dall'Italia; non restituisce annunci fisicamente localizzati nel comune cercato.

La 5.0.18 applica quindi queste regole:
- ricerca con città fisica (es. Milano): Jobicy viene escluso dal fan-out;
- query esplicitamente remote (remoto, smart working, telelavoro, da casa e termini equivalenti): Jobicy viene incluso;
- ricerca generica senza località: Jobicy viene incluso;
- ricerca nazionale Italia: Jobicy viene incluso.

Cache condivisa tra città, normalizzazione, deduplicazione, allowlist HTTPS, link originali e attribuzione restano invariati. Nessun risultato remoto viene trasformato in una località fisica e il filtro distanza non viene aggirato.

## File modificati

Patch ROOT:
- `api/jn-private/runtime.php`;
- `api/jn-private/aggregate.php`.

Non sono inclusi né modificati:
- `api/jn-private/config.php`;
- `api/jn-private/quota-state.php`;
- frontend 5.0.22;
- database, Cron, token, autenticazione, Job Alert o Web Push.

Il sorgente backend privato non viene pubblicato nel repository.

## QA locale

43 test deterministici superati:
- policy effettiva 0/1000/3 per i tre provider;
- conservazione di mode e credenziali dalla configurazione privata;
- incremento dei contatori esistenti senza reset;
- blocco al raggiungimento del totale 1.000;
- enforcement di un limite giornaliero positivo se configurato;
- pacing a 3 secondi;
- Jobicy con pacing a 1 secondo;
- HTTP 429 upstream non aggirato;
- esclusione Jobicy dalle ricerche per città fisica;
- inclusione per query remote, generiche e nazionali Italia;
- aggregatore testato con trasporto simulato per tre fonti localizzate e quattro fonti remote.

PHP lint su runtime, aggregatore e script QA: PASS.

Nessuna chiamata reale ai provider è stata eseguita. Nessun deploy su AlterVista o test browser live è stato effettuato.

## Pacchetto

Il release kit contiene:
- patch ROOT installabile con due file;
- rollback backend 5.0.17;
- istruzioni installazione;
- QA report;
- manifest;
- SHA-256;
- script QA e output dei 43 test.

La patch non contiene credenziali, config.php o quota-state.php.

## Installazione e rollback

Prima dell'installazione scaricare backup aggiornato di runtime.php, aggregate.php, config.php e quota-state.php.

Installare esclusivamente i due file della patch in `api/jn-private/`. Non sovrascrivere config.php e non modificare quota-state.php.

Il rollback ripristina i due sorgenti backend 5.0.17 e quindi anche la vecchia logica delle quote; dopo un rollback i limiti precedenti possono nuovamente bloccare le ricerche.

## QA live pendente

Dopo installazione verificare:
1. ricerca per città con CareerJet, Jooble e Adzuna;
2. contatori incrementati e non azzerati;
3. assenza del blocco per il precedente superamento dei tetti 250/500/250;
4. ricerca da remoto con Jobicy;
5. ricerca per città senza annunci Jobicy remote;
6. ricerca nazionale Italia con Jobicy;
7. pacing, risposte HTTP e comportamento desktop/mobile.

Non dichiarare la release live finché questi controlli non sono stati eseguiti su AlterVista.

## Osservazione live e hotfix 5.0.18.1

Gli screenshot utente del 13 dicembre mostrano tre fonti location-aware attive nella ricerca Milano e Jobicy escluso, come previsto. Nella ricerca «Lavoro remoto» Jobicy è presente ma mostra zero annunci.

L'audit ha individuato un difetto nel builder della richiesta: la stringa sintetica «Lavoro remoto» veniva inviata come parametro `tag`. Il parametro Jobicy è un filtro full-text e non deve contenere la modalità remota generica. La correzione è stata isolata in un hotfix runtime-only 5.0.18.1, con test e rollback separati. Consultare `docs/21-BACKEND-5.0.18.1-JOBICY-REMOTE-QUERY.md`.

La 5.0.18 resta la release di recovery quote e pertinenza geografica; non sovrascrivere i suoi due file con una copia parziale diversa. Per il hotfix 5.0.18.1 sostituire soltanto `runtime.php`.

## Follow-up 5.0.18.2 — cache Jobicy

La verifica live successiva ha mostrato Jobicy 0 nella ricerca generica «Lavoro remoto» ma 19 annunci nella ricerca «Field account». Il runtime 5.0.18.1 elimina il tag sintetico, ma il cache key non era stato versionato. L'aggregatore può quindi riutilizzare una risposta vuota precedente per un'ora.

La release 5.0.18.2 cumulativa include il runtime 5.0.18.1 e modifica aggregate.php introducendo `jobicy-cache-v2`. La patch non cancella le vecchie entry: le rende semplicemente non referenziabili dalla nuova chiave; la normale pulizia le elimina secondo la policy esistente. Vedere `docs/22-BACKEND-5.0.18.2-JOBICY-CACHE.md`.
