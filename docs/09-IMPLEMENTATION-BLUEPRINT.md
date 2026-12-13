# 09 — Blueprint tecnico per l'espansione dei provider

**Aggiornato:** 13 dicembre 2026  
**Baseline di produzione da usare per lo sviluppo:** 5.0.14  
**5.0.15:** pacchetto frontend preparato, installazione live non confermata.  
**5.0.16:** hotfix backend-only preparato, installazione live non confermata.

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

Per rendere utile la copertura ATS occorre un catalogo curato di aziende che usano ciascun sistema.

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

1. Installare e collaudare backend hotfix 5.0.16.
2. Confermare il servizio Indeed effettivamente provisionato e i campi autorizzati.
3. Definire adapter Indeed e fixture; eseguire test simulati.
4. Collegare Indeed all'orchestratore con feature flag off di default.
5. Costruire il catalogo iniziale di aziende/board ATS verificati.
6. Implementare Greenhouse, Lever e SmartRecruiters come connettori board-based separati.
7. Misurare copertura Italia, volume, freschezza, duplicati e latenza prima dell'attivazione pubblica.
8. Rilasciare patch incrementale con rollback, manifest, SHA-256 e QA; nessun deploy live viene presunto.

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
