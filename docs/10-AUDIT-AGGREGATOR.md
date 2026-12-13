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

## 3. Difetti verificati nella versione originale

### JN-AUD-01 — Fingerprint cross-provider non raggiungibile
La funzione `jn_aggregate_job_key()` conteneva una chiave alternativa basata su titolo, azienda e località quando non era disponibile un URL. Tuttavia, il ciclo di aggregazione scartava prima ogni record senza URL HTTP(S) valido. Quindi il fallback non veniva mai usato per i record accettati.

### JN-AUD-02 — Conteggio duplicati sovrastimato
`raw_count` veniva incrementato prima del filtro URL/titolo. `duplicates_removed` veniva calcolato come `raw_count - unique_count`, includendo potenzialmente record non validi.

### JN-AUD-03 — Messaggio quota non coerente con runtime 5.0.14
L'aggregatore attribuiva `quota_limit` al limite giornaliero locale. Il runtime 5.0.14 disabilita il limite giornaliero locale e mantiene il limite totale e il pacing.

### JN-AUD-04 — Registro provider non ancora modulare
L'orchestratore itera il registro, ma il runtime implementa rami statici per CareerJet, Jooble e Adzuna in `jn_registry()`, `jn_ready()`, `jn_request()` e `jn_normalize()`.

### JN-AUD-05 — Indice aziende non equivale a directory ATS
L'indice privato mantiene fino a 1200 nomi azienda osservati negli annunci e le date first_seen/last_seen. Non memorizza board token, tenant ID, career URL verificata o ATS provider.

### JN-AUD-06 — Fan-out ATS
Greenhouse, Lever e SmartRecruiters richiedono identificativi di board/azienda. Il loro fan-out su più aziende non è rappresentato dal modello attuale a una richiesta per provider.

## 4. Hotfix 5.0.16 preparato

La patch sostituisce soltanto `api/jn-private/aggregate.php`; runtime, config, frontend, database, Cron e worker non vengono modificati.

### Correzioni
1. Mantiene URL normalizzato come chiave primaria.
2. Aggiunge fingerprint secondario su titolo/azienda/località, corroborato da descrizioni identiche o sufficientemente sovrapposte.
3. Se manca una descrizione, richiede la stessa data.
4. Non fingerprint-fonde due annunci dello stesso provider.
5. Conserva gli URL originali delle fonti confluite nello stesso annuncio.
6. Espone `raw_count`, `valid_count`, `invalid_count`, `unique_count` e `duplicates_removed`.
7. Corregge il messaggio quota, senza attribuire automaticamente il blocco al limite giornaliero.

### Test eseguiti
- `php -l` su aggregatore e runtime 5.0.14: PASS.
- fixture con tre provider tutti funzionanti: PASS.
- fixture con provider HTTP 503 isolato: PASS.
- deduplicazione URL equivalenti e fingerprint cross-provider: PASS.
- descrizioni incompatibili e annunci distinti dello stesso provider non fusi: PASS.
- conteggi raw/valid/invalid/unique/duplicate: PASS.
- messaggio limite totale: PASS.
- ZIP patch/rollback, manifest e SHA-256: PASS.

Caso di aggregazione con fixture:
- raw_count: 6;
- valid_count: 6;
- invalid_count: 0;
- unique_count: 5;
- duplicates_removed: 1;
- una vacancy aggregata mantiene due fonti e i due link originali;
- has_next: true.

Caso di errore parziale:
- CareerJet e Jooble rispondono;
- Adzuna restituisce HTTP 503;
- i risultati delle altre fonti vengono conservati e `partial=true`.

**Limite dei test:** fixture e trasporto simulato; nessuna chiamata API live e nessun test sul server AlterVista. Le credenziali e la configurazione privata non sono state usate.

### Pacchetti
- `JobNow-5.0.16-PATCH-ROOT.zip`: un solo file, `api/jn-private/aggregate.php`.
- `JobNow-5.0.16-ROLLBACK-ROOT.zip`: file originale ricevuto per l'audit.
- Manifest, QA report, istruzioni e SHA-256 inclusi nel release kit.

Stato: QA locale superato; installazione e collaudo live pendenti.

## 5. Decisioni per la prossima patch

Ordine obbligatorio:
1. installare e collaudare il backend hotfix 5.0.16;
2. verificare il servizio Indeed effettivamente provisionato;
3. implementare nuove fonti con adapter indipendenti e feature flag off;
4. costruire registro board ATS verificati;
5. misurare copertura, freschezza, duplicati e latenza.

Nessun segreto o sorgente privato va aggiunto a questo repository pubblico.

## 6. Stato Indeed

Lo screenshot `JobNow Publisher` mostra `Review Status: Approved` nella schermata Credentials, ma non mostra la scheda APIs and Services. La documentazione ufficiale Indeed distingue le credenziali dai singoli servizi provisionati e i relativi stati.

La guida ufficiale `jobSearch` mostra l'errore `job-retrieval-service` quando il client non dispone del servizio. La Job Sync API è invece orientata a inviare/gestire annunci su Indeed, non a recuperare annunci pubblici.

Riferimenti ufficiali:
- https://docs.indeed.com/getstarted/partner-console
- https://docs.indeed.com/getstarted/integrate-and-call-apis
- https://docs.indeed.com/job-sync-api

Per sbloccare l'integrazione, verificare la scheda APIs and Services e confermare il servizio di ricerca/lettura annunci. Non condividere client secret, token o account ID.


## 7. Collaudo live dopo installazione dichiarata 5.0.16 — 13/12/2026

L'utente conferma di aver installato la patch backend 5.0.16 su AlterVista. Il browser pubblico ha caricato la pagina risultati Milano, ma la ricerca non ha restituito annunci.

Messaggio visibile: «Non è stato possibile completare la ricerca. Il limite di richieste configurato per tutte le fonti pubbliche è stato raggiunto. Verifica i contatori e i limiti impostati.»

CareerJet, Jooble e Adzuna sono tutte segnalate non disponibili. La pagina e i controlli di ricerca sono visibili. Il messaggio persiste dopo il tentativo Cerca/Riprova.

Questo prova un blocco di quota nel percorso pubblico, ma non identifica da solo quale valore/contatore lo causi. La patch 5.0.16 sostituisce l'orchestratore e non il runtime o la configurazione: la diagnosi deve confrontare i file runtime/aggregatore/config effettivamente presenti su AlterVista e i contatori persistenti. Non riutilizzare l'istantanea standalone più vecchia di runtime.php caricata nel Project.

Dettaglio QA: docs/12-QA-LIVE-5.0.16.md.

## 8. Requisito prossima release: versione footer

Aggiungere la versione Job Now vX.Y.Z in piccolo e con colore secondario nella riga inferiore del footer, accanto al copyright, senza introdurre nuove righe o colonne. Il dato deve provenire da una sola costante/fonte di versione condivisa, così da evitare discrepanze tra file e release installata.
