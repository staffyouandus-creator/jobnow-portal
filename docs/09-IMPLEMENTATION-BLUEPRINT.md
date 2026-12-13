# 09 — Blueprint tecnico per l'espansione dei provider

**Aggiornato:** 13 dicembre 2026  
**Baseline di produzione:** Job Now 5.0.23 full-site, installata e riferita come funzionante dall'utente.  
**Candidato successivo:** Job Now 5.0.24 full-site con pilot Lever/Sysdig, QA locale superato, installazione pendente.

## 1. Audit dei sorgenti disponibili

Sono stati esaminati gli endpoint `api/jn-aggregate-search.php`, `api/jn-search.php`, il runtime incluso nella patch 5.0.14 e il file originale `api/jn-private/aggregate.php`, ricevuto separatamente. Il sorgente privato non è stato pubblicato su GitHub.

### Endpoint aggregato
Il file `api/jn-aggregate-search.php`:
- accetta esclusivamente POST JSON;
- verifica l'header applicativo `X-JN-REQUEST: aggregate-v1`, l'origine e il contesto cross-site;
- limita il body a 4096 byte e valida keyword, location e page;
- carica runtime e aggregatore privati;
- invoca `jn_aggregate_search()`.

### Orchestratore recuperato
`jn_aggregate_search()`:
- legge il registro provider runtime e interroga solo fonti in modalità `public`;
- prepara le richieste prima di inviarle in parallelo tramite cURL Multi;
- usa timeout di connessione 4 secondi, timeout richiesta 8 secondi, TLS verification attiva, redirect disabilitati e buffer massimo 2 MB per risposta;
- dispone di fallback sequenziale se cURL Multi non è disponibile;
- isola gli errori per provider e restituisce `providers`, `partial`, conteggi e `has_next`;
- normalizza i record e ordina gli annunci per data;
- aggiorna un indice privato limitato a 1200 nomi di aziende osservati negli annunci. Questo indice non contiene board token e non è un registro ATS verificato.

### Difetti e correzioni della patch 5.0.16
1. **Fingerprint cross-provider:** la versione originale non deduplicava annunci equivalenti con URL differenti. La patch mantiene l'URL come chiave primaria e aggiunge una corrispondenza secondaria conservativa su titolo/azienda/località, corroborata da descrizioni coerenti oppure, se una descrizione manca, dalla stessa data.
2. **Protezione da falsi merge:** il fingerprint non fonde due record dello stesso provider; descrizioni incompatibili mantengono annunci separati. I link originali di ciascuna fonte vengono conservati.
3. **Metriche:** la patch distingue `raw_count`, `valid_count`, `invalid_count`, `unique_count` e `duplicates_removed`.
4. **Messaggio quota:** il messaggio aggregato non dichiara più un limite giornaliero quando il blocco può derivare dal limite totale.
5. **Registro runtime hard-coded:** `jn_registry()`, `jn_ready()`, `jn_request()` e `jn_normalize()` hanno rami specifici per i provider attuali. L'orchestratore è abbastanza dinamico, ma l'adapter layer va esteso con cautela.
6. **ATS fan-out:** Greenhouse, Lever e SmartRecruiters sono board-based; occorre una strategia controllata per interrogare più aziende senza chiamate sincrone incontrollate a ogni ricerca.

### QA 5.0.16
- `php -l` su aggregatore e runtime 5.0.14: PASS.
- fixture con tre provider tutti funzionanti: PASS.
- fixture con provider HTTP 503 isolato: PASS.
- deduplicazione URL equivalenti e fingerprint cross-provider: PASS.
- descrizioni incompatibili e annunci distinti dello stesso provider non fusi: PASS.
- conteggi raw/valid/invalid/unique/duplicate: PASS.
- messaggio limite totale: PASS.
- ZIP patch/rollback, manifest e SHA-256: PASS.

Nessun test live Indeed e nessun deploy AlterVista sono stati eseguiti. La patch 5.0.16 sostituisce soltanto `api/jn-private/aggregate.php`; non modifica runtime, config o frontend.

## 2. Contratto adapter proposto

Ogni provider deve avere una responsabilità isolata e un identificativo stabile. Il contratto concettuale deve esporre:

- `id`: identificativo tecnico stabile;
- `label`: nome visualizzato;
- `enabled/mode`: off, test o public;
- `capabilities`: ricerca globale, ricerca per board, paginazione, filtri supportati, geolocalizzazione;
- `is_ready(config)`: verifica configurazione/permessi;
- `build_request(query, location, page, context)`;
- `normalize(response, page)`;
- `health/error`: esito senza segreti;
- `attribution` e URL originale.

La prima fase deve mantenere la compatibilità con le funzioni esistenti. La correzione della deduplicazione va testata prima di introdurre nuove fonti.

## 3. Indeed — integrazione prioritaria

### Stato dell'approvazione
È stato ricevuto uno screenshot dell'app `JobNow Publisher` con Client ID e Client URI oscurati e `Review Status: Approved`. La schermata non mostra la scheda APIs and Services e non dimostra l'accesso a `job-retrieval-service`.

La documentazione Partner Console distingue:
- scheda Credentials, con client ID e secret;
- scheda APIs and Services, che elenca i servizi provisionati e i rispettivi stati.

### Flusso documentato
La documentazione ufficiale Indeed descrive:
1. app e credenziali OAuth nella Partner Console;
2. token server-side tramite `POST https://apis.indeed.com/oauth/v2/tokens`;
3. chiamate GraphQL tramite `POST https://apis.indeed.com/graphql`;
4. token di esempio con scadenza `expires_in: 3600`;
5. esempio di query GraphQL `jobSearch` con `what`, `location` e `limit`.

La guida mostra un errore esplicito quando l'app non dispone del servizio `job-retrieval-service`.

La Job Sync API documentata da Indeed è invece destinata a creare, aggiornare, scadere e verificare annunci pubblicati su Indeed: non va confusa con l'API per recuperare annunci pubblici da usare come fonte.

Riferimenti:
- https://docs.indeed.com/getstarted/partner-console
- https://docs.indeed.com/getstarted/integrate-and-call-apis
- https://docs.indeed.com/job-sync-api
- https://docs.indeed.com/legal-terms/additional-api-terms-and-guidelines

### Gate obbligatorio
Prima di scrivere e attivare il connettore occorre confermare nella scheda APIs and Services che l'app abbia accesso al servizio di ricerca/recupero annunci (`job-retrieval-service`) o a una specifica API di lettura equivalente. Il nome `JobNow Publisher` e il solo stato Credentials `Approved` non bastano.

Lo scope `employer_access` mostrato nell'esempio OAuth non deve essere interpretato automaticamente come autorizzazione al recupero degli annunci.

### Implementazione
- OAuth client credentials soltanto server-side;
- cache del token con scadenza anticipata e rinnovo controllato;
- client secret esclusivamente in configurazione privata;
- query GraphQL parametrizzata, input validati e limite risultati esplicito;
- gestione separata di errori OAuth, permessi, GraphQL, timeout e rate limit;
- normalizzazione di titolo, azienda, località, descrizione, data, identificativo e URL originale;
- test con fixture anonimizzate e trasporto simulato;
- provider inizialmente disabilitato; attivazione solo dopo test API autorizzato.

## 4. ATS — modello board-based

Greenhouse, Lever e SmartRecruiters non costituiscono un unico motore di ricerca nazionale. Le API consultate richiedono un identificativo della singola azienda/board.

### Greenhouse Job Board API
- Endpoint pubblico documentato: `GET https://boards-api.greenhouse.io/v1/boards/{board_token}/jobs`.
- `?content=true` include descrizioni e ulteriori dettagli.
- Il token identifica il job board di una singola azienda.
- Non è documentata una directory API globale di tutte le aziende.

Riferimento: https://docs.greenhouse.io/job-board.html

### Lever Postings API
- Endpoint: `GET https://api.lever.co/v0/postings/{SITE}` (o host EU per i board EU).
- Supporta paginazione.
- Restituisce gli annunci pubblicati per il singolo sito aziendale.
- La documentazione dichiara che l'API non offre ricerca full-text su tutti gli annunci aperti e non offre una ricerca cross-company.

Riferimento: https://github.com/lever/postings-api

### SmartRecruiters Posting API
- Endpoint: `GET https://api.smartrecruiters.com/v1/companies/{companyIdentifier}/postings`.
- Supporta query `q`, paginazione e filtri geografici.
- `companyIdentifier` identifica la singola azienda.
- La prima implementazione deve recuperare soltanto annunci pubblici; non richiedere né esporre annunci interni.

Riferimenti:
- https://developers.smartrecruiters.com/docs/posting-api
- https://developers.smartrecruiters.com/docs/endpoints
- https://developers.smartrecruiters.com/docs/authentication

## 5. Registro delle aziende/board

Per rendere utile la copertura ATS occorre un catalogo curato di aziende che usano ciascun sistema. Un primo snapshot con endpoint verificati è stato creato: `docs/18-ATS-BOARD-REGISTRY.md` e `data/ats-board-registry.json`.

Schema logico proposto:
- `company_id`;
- `company_name`;
- `ats_provider` (greenhouse, lever, smartrecruiters);
- `board_token/site/company_identifier`;
- `country` e area geografica;
- `enabled`;
- `last_checked_at`;
- `last_success_at`;
- `last_error_code` senza segreti;
- `source_url` della career page ufficiale.

L'indice aziendale attuale di Job Now registra soltanto i nomi osservati negli annunci, quindi può aiutare a generare candidati da verificare ma non deve essere usato per inventare o dedurre board ID.

Il catalogo va popolato soltanto dopo aver verificato il board ID/tenant dalla career page ufficiale.

## 6. Ordine di implementazione

1. Installare e collaudare backend 5.0.17 (pilot Jobicy); backend live resta 5.0.16 fino a conferma.
2. Installare e collaudare frontend 5.0.22; poi includere l'icona azienda allegata nella successiva release frontend (target 5.0.23).
3. Sbloccare l'accesso Indeed Partner Console tramite company lead e verificare `job-retrieval-service`.
4. Completare la revisione dei termini di redistribuzione per Greenhouse e SmartRecruiters.
5. Implementare Greenhouse, Lever e SmartRecruiters come connettori board-based separati con cache/refresh e health status per board.
6. Implementare cursor pagination Jobicy oltre i primi 100 record e valutare la landing preset «Lavoro da remoto».
7. Misurare copertura Italia, volume, freschezza, duplicati e latenza prima dell'attivazione pubblica.
8. Rilasciare patch incrementali con rollback, manifest, SHA-256 e QA; nessun deploy live viene presunto.

## 7. Materiale richiesto per sbloccare Indeed

Caricare uno screenshot della scheda `APIs and Services` dell'app `JobNow Publisher` che mostri i nomi dei servizi e i relativi stati. Oscurare Client ID, Client Secret, token, codici di autorizzazione, account ID e qualsiasi dato riservato.

Le credenziali vanno configurate direttamente sul server AlterVista e non inviate in chat o nel repository.

## 8. Criteri di accettazione
- CareerJet, Jooble e Adzuna continuano a funzionare senza modifiche alle credenziali.
- Nessun provider viene attivato se privo di credenziali/permessi.
- Deduplicazione cross-provider verificata anche con URL differenti e senza falsi merge evidenti.
- Metriche raw/valid/unique/duplicate coerenti.
- Indeed risponde con fixture e poi con test live autorizzato.
- Ogni ATS restituisce solo annunci pubblici e link originali validi.
- Errori parziali isolati per provider/board.
- Quote e pacing esistenti conservati; nessun aggiramento dei limiti del provider.
- Nessun segreto nei log, output JSON, documentazione o pacchetti.
- Rollback verificato e nessuna modifica frontend non necessaria.


## 9. Feed RSS/XML e landing page preset

La valutazione di fonti, condizioni e architettura è registrata in [11-RSS-FEEDS-AND-PRESET-PAGES.md](11-RSS-FEEDS-AND-PRESET-PAGES.md).

Decisioni tecniche:
- RSS, Atom, XML job feed e JSON sono trasporti diversi ma convergono sullo stesso schema normalizzato.
- Il feed registry deve conservare URL/host autorizzato, formato, stato licenza, attribution, retention e refresh.
- Fetch server-side, host allowlist, HTTPS, limiti dimensione/timeout, parser XML senza DTD o entità esterne, protezione SSRF.
- Riutilizzare normalizzazione e deduplicazione comune; non creare un secondo motore risultati.
- Pagine preset curate con filtri predefiniti e regole SEO; non generare combinazioni arbitrarie o pagine vuote.
- Non introdurre DB, Cron o nuove persistenze prima di verificare hosting e runtime attuali.
- Nessuna fonte con autorizzazione pending può essere abilitata.

La Job Search API gratuita Careerjet ha restrizioni esplicite su database/search index e servizi di ricerca indipendenti; verificare il contratto attuale prima di ampliare il suo uso. Remote OK è il candidato RSS iniziale perché la propria FAQ autorizza aggregatori con credito e link a ciascun annuncio originale.


## 10. Jobicy — adapter JSON pilot backend 5.0.17

Jobicy è la prima fonte aggiuntiva scelta perché la documentazione API consultata dichiara l'uso per job boards e aggregatori, anche commerciale, con attribuzione e link-back. Il probe diretto del 13/12/2026 sull'endpoint `https://jobicy.com/api/jobs?count=100&geo=italy` ha restituito 100 record e un corpo di circa 759 KB.

La patch backend 5.0.17 aggiunge Jobicy al registro provider con modalità public di default e senza credenziali. Il parametro `geo=italy` limita i risultati a offerte remote eleggibili per l'Italia; `tag` viene usato come filtro keyword, ma il termine sintetico `lavoro` delle ricerche solo località viene omesso. La normalizzazione conserva il link Jobicy, mostra «Da remoto · …», mappa le tipologie comuni in italiano e formatta il salario quando presente. Annunci scaduti e URL non HTTPS/non Jobicy vengono esclusi.

La cache normalizzata è un file PHP privato con guard 404, lock e scrittura atomica, TTL 3600 secondi e massimo 8 query. Il pacing è almeno 1 richiesta/secondo; il provider Jobicy non ha cap locale daily/total, mentre i contatori restano registrati. I limiti dei provider esistenti non vengono modificati. La UI esistente carica i primi 100 record e li mostra 20 per volta; il cursore opaco oltre 100 è rinviato.

QA locale: 30 test deterministici PASS, regressione CareerJet/Jooble/Adzuna PASS. Il PHP locale non dispone di cURL; l'integrazione è stata testata con transport injection e l'endpoint è stato verificato esternamente. Installazione e QA live su AlterVista pendenti. Dettaglio: `docs/19-BACKEND-5.0.17-JOBICY.md`.

## 11. Stato Remote OK e feed

Il probe diretto del 13/12/2026 ha restituito HTTP 410 da `https://remoteok.com/remote-jobs.rss`; l'API JSON è raggiungibile ma i primi 100 annunci non contenevano località italiane. Non è quindi il pilot prioritario per Job Now Italia. Jobicy JSON, non RSS, è il primo pilot preparato.

## 12. Lever — pilot board Sysdig nella release unica 5.0.24

Il board Sysdig è stato verificato live sull'endpoint `https://api.lever.co/v0/postings/sysdig?mode=json&limit=100`: HTTP 200, 37 posting totali, 6 esplicitamente eleggibili per l'Italia e 33 con workplaceType remote nel totale. La documentazione Lever dichiara che i posting in stato published sono pubblicamente visibili e possono essere raccolti da terze parti; l'URL originale deve restare accessibile. L'API è per singolo site, non un motore full-text globale.

La 5.0.24 integra un adapter server-side con allowlist fissa `sysdig`, limit 100, skip per pagine, validazione dell'host/path `jobs.lever.co/sysdig`, normalizzazione dei campi pubblici e filtro locale per ruolo/località. Soltanto annunci con country IT o località che dichiara Italy/Italia vengono conservati; gli annunci remote di Giappone, USA e altre aree non italiane vengono esclusi. La cache è privata, protetta da guard PHP 404, lock dedicato e TTL 3600 secondi. Guardrail locali Lever: daily_limit=0, total_limit=1000, min_interval=3 secondi. Nessun segreto, DB, Cron o worker email è modificato.

QA 5.0.24: regressione backend 55/55, nuovi test Lever 22/22, controlli frontend 7/7, PHP lint 3/3 e Node syntax PASS. Il provider resta un candidato non installato. Riferimento ufficiale: https://github.com/lever/postings-api.
