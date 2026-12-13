# 10 — Audit dell'aggregatore Job Now

**Data:** 13 dicembre 2026  
**Baseline runtime di riferimento:** 5.0.14  
**Sorgente analizzato:** file privato `api/jn-private/aggregate.php` fornito dal proprietario del progetto.  
**Nota:** il file sorgente non viene pubblicato in questo repository.

## 1. Perimetro dell'audit

Esaminati:
- endpoint `api/jn-aggregate-search.php`;
- endpoint `api/jn-search.php`;
- runtime `api/jn-private/runtime.php` estratto dalla patch 5.0.14;
- orchestratore privato `api/jn-private/aggregate.php`.

L'endpoint aggregato:
- accetta POST JSON;
- verifica `X-JN-REQUEST: aggregate-v1`, origine e contesto cross-site;
- limita il body a 4096 byte;
- valida keyword, location e page;
- carica runtime e aggregatore e invoca `jn_aggregate_search()`.

## 2. Architettura verificata

`jn_aggregate_search()`:
1. normalizza keyword e località;
2. legge configurazione e registro runtime;
3. ignora i provider non in modalità `public`;
4. verifica readiness/credenziali;
5. riserva il contatore e applica pacing/limite totale;
6. costruisce le richieste provider;
7. esegue cURL Multi in parallelo, con fallback sequenziale;
8. normalizza ogni risposta;
9. raccoglie lo stato di ogni provider;
10. deduplica e ordina gli annunci;
11. aggiorna un indice privato dei nomi azienda osservati;
12. restituisce jobs, providers, conteggi, has_next e partial.

### Trasporto HTTP
Il client aggregato imposta:
- connect timeout: 4 secondi;
- timeout richiesta: 8 secondi;
- verifica TLS peer/host attiva;
- redirect disabilitati;
- limite body: 2 MB per risposta;
- header JSON e header specifici del provider.

Gli errori HTTP/trasporto di una fonte vengono riportati nel suo stato e non impediscono necessariamente i risultati delle altre.

## 3. Difetti verificati

### JN-AUD-01 — Fingerprint cross-provider non raggiungibile
La funzione `jn_aggregate_job_key()` contiene una chiave alternativa basata su titolo, azienda e località quando non è disponibile un URL. Tuttavia, il ciclo di aggregazione scarta prima ogni record senza URL HTTP(S) valido. Quindi il fallback non viene mai usato per i record accettati.

Effetto: due fonti che restituiscono lo stesso annuncio con URL differenti rimangono due risultati.

**Correzione richiesta:** mantenere l'identità primaria per URL e introdurre una chiave secondaria conservativa basata su campi normalizzati, eventualmente rafforzata da data/descrizione. Conservare i link di tutte le fonti. Evitare merge aggressivi tra posizioni realmente distinte con stesso titolo/azienda/località.

### JN-AUD-02 — Conteggio duplicati sovrastimato
`raw_count` viene incrementato prima del filtro URL/titolo. `duplicates_removed` viene calcolato come `raw_count - unique_count`.

Effetto: record scartati perché non validi possono essere conteggiati come duplicati.

**Correzione richiesta:** distinguere almeno raw_count, valid_count, unique_count, invalid_count e duplicates_removed.

### JN-AUD-03 — Messaggio quota non coerente con runtime 5.0.14
L'aggregatore restituisce un messaggio che attribuisce `quota_limit` al limite giornaliero locale. Il runtime 5.0.14, invece, disabilita il limite giornaliero locale e mantiene il limite totale e il pacing.

Effetto: messaggio utente fuorviante quando il blocco deriva dal limite totale.

**Correzione richiesta:** messaggio neutro e preciso ("limite di richieste configurato raggiunto") o codici distinti per daily/total/pacing/storage.

### JN-AUD-04 — Registro provider non ancora modulare
L'orchestratore itera il registro, ma il runtime implementa rami statici per CareerJet, Jooble e Adzuna in `jn_registry()`, `jn_ready()`, `jn_request()` e `jn_normalize()`.

Effetto: per aggiungere un provider occorre modificare il runtime; non basta aggiungere una voce di configurazione.

**Correzione richiesta:** introdurre un adapter contract con capability dichiarate, mantenendo il comportamento dei tre provider attuali e testando ciascuno prima del refactor.

### JN-AUD-05 — Indice aziende non equivale a directory ATS
L'indice privato mantiene fino a 1200 nomi azienda osservati negli annunci e le date first_seen/last_seen. Non memorizza board token, tenant ID, career URL verificata o ATS provider.

Effetto: l'indice può fornire candidati per la ricerca di board, ma non può essere trattato come catalogo verificato.

### JN-AUD-06 — Fan-out ATS
Greenhouse, Lever e SmartRecruiters richiedono identificativi di board/azienda. Il loro fan-out su più aziende non è rappresentato dal modello attuale a una richiesta per provider.

**Correzione richiesta:** progettare un batch di board verificati con concorrenza limitata, timeout per board, cache/refresh e isolamento degli errori. Non invocare centinaia di board senza misurare limiti AlterVista e rate limits.

## 4. Test eseguiti

### Sintassi
`php -l` sul file aggregatore originale: nessun errore di sintassi.

### Fixture di aggregazione
Un harness isolato con funzioni provider stub ha verificato:
- due provider rispondono correttamente;
- un terzo provider restituisce HTTP 503;
- il 503 resta isolato;
- `partial=true`;
- `has_next` viene propagato;
- raw_count, unique_count e provider status sono restituiti.

Caso A — URL equivalente dopo rimozione di parametri tracking:
- raw_count: 4;
- unique_count: 3;
- duplicates_removed: 1.

Caso B — stesso titolo/azienda/località ma URL differenti:
- raw_count: 4;
- unique_count: 4;
- duplicates_removed: 0.

Il caso B riproduce la lacuna della deduplicazione semantica.

**Limite dei test:** fixture e trasporto simulato; nessuna chiamata API live e nessun test sul server AlterVista. Le credenziali e la configurazione privata non sono state usate.

## 5. Decisioni per la prossima patch

Ordine obbligatorio:
1. correggere deduplicazione con regole conservative;
2. correggere metriche raw/valid/unique/invalid/duplicates;
3. correggere messaggio quota;
4. aggiungere regressione per CareerJet, Jooble e Adzuna;
5. poi integrare nuove fonti con feature flag off di default.

Nessun file sorgente privato o segreto va aggiunto a questo repository pubblico.

## 6. Stato Indeed

Lo screenshot `JobNow Publisher` mostra `Review Status: Approved` nella schermata Credentials, ma non mostra la scheda APIs and Services. La documentazione ufficiale Indeed distingue le credenziali dai singoli servizi provisionati e i relativi stati.

La guida ufficiale `jobSearch` mostra l'errore `job-retrieval-service` quando il client non dispone del servizio. La Job Sync API è invece orientata a inviare/gestire annunci su Indeed, non a recuperare annunci pubblici.

Riferimenti ufficiali:
- https://docs.indeed.com/getstarted/partner-console
- https://docs.indeed.com/getstarted/integrate-and-call-apis
- https://docs.indeed.com/job-sync-api

Per sbloccare l'integrazione, verificare la scheda APIs and Services e confermare il servizio di ricerca/lettura annunci. Non condividere client secret, token o account ID.
