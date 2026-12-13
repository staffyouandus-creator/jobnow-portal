# 09 — Blueprint tecnico per l'espansione dei provider

**Aggiornato:** 13 dicembre 2026  
**Baseline di produzione da usare per lo sviluppo:** 5.0.14  
**5.0.15:** pacchetto preparato, installazione live non confermata.

## 1. Audit dei sorgenti disponibili

Sono stati esaminati i sorgenti caricati nel progetto e i pacchetti incrementali disponibili.

### Endpoint aggregato
Il file `api/jn-aggregate-search.php`:
- accetta esclusivamente POST JSON;
- verifica l'header applicativo `X-JN-REQUEST: aggregate-v1`, l'origine e il contesto cross-site;
- carica `api/jn-private/runtime.php`;
- carica `api/jn-private/aggregate.php`;
- valida keyword, location e page;
- invoca `jn_aggregate_search()`.

**Blocco:** `api/jn-private/aggregate.php`, che contiene l'orchestrazione della ricerca aggregata, non è presente nel kit e nei sorgenti disponibili in questo progetto. Senza questo file non è possibile verificare come vengono selezionate le fonti, come vengono gestiti gli errori parziali, la deduplicazione cross-provider, la paginazione e il contratto JSON restituito al frontend. Non ricostruire il file per supposizione.

### Runtime provider
Il runtime incluso nella patch 5.0.14 mostra:
- `jn_config()`: unisce i default alla configurazione privata tramite `array_replace_recursive`;
- `jn_registry()`: registro attualmente codificato per CareerJet, Jooble e Adzuna;
- `jn_ready()`: verifica credenziali specifica per provider;
- `jn_request()`: costruisce le richieste API specifiche;
- `jn_normalize()`: normalizza le risposte nel formato comune;
- `jn_search()`: gestisce attivazione, credenziali, input, quota/pacing, trasporto e normalizzazione.

Il formato normalizzato comprende almeno provider, id, title, company, location, description, date, date_type, contract e url; alcuni provider possono restituire anche salary.

### Differenza tra runtime caricati
Il file standalone `runtime.php` caricato separatamente è più vecchio del runtime contenuto nella patch 5.0.14. Il diff mostra una sola differenza funzionale nel controllo quota:
- runtime standalone: `daily_limit <= 0` blocca la richiesta;
- runtime 5.0.14: il limite giornaliero locale è disabilitato, mentre restano il limite totale e il pacing.

**Regola:** non usare il runtime standalone come baseline e non ripristinare per errore il limite giornaliero. Usare il runtime estratto dal pacchetto 5.0.14.

### Configurazione privata
`api/jn-private/config.php` contiene le credenziali runtime e deve:
- rimanere privata e fuori dal repository pubblico;
- non essere sostituita da una patch;
- ricevere soltanto le nuove chiavi di configurazione quando un provider è pronto;
- conservare tutte le credenziali e impostazioni dei provider già presenti.

Non copiare mai valori segreti in documentazione, issue, manifest o report QA.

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

La prima fase deve mantenere la compatibilità con le funzioni esistenti. La refactorizzazione del runtime in moduli provider separati va eseguita soltanto dopo aver letto l'orchestratore `aggregate.php` e avere test di regressione per i tre provider attuali.

## 3. Indeed — integrazione prioritaria

### Flusso documentato
La documentazione ufficiale Indeed descrive:
1. app e credenziali OAuth nella Partner Console;
2. token server-side tramite `POST https://apis.indeed.com/oauth/v2/tokens`;
3. chiamate GraphQL tramite `POST https://apis.indeed.com/graphql`;
4. token di esempio con scadenza `expires_in: 3600`;
5. esempio di query GraphQL `jobSearch` con `what`, `location` e `limit`.

La stessa guida mostra un errore esplicito quando l'app non dispone del servizio `job-retrieval-service`.

Riferimenti:
- https://docs.indeed.com/getstarted/integrate-and-call-apis
- https://docs.indeed.com/api/graphql_schema
- https://docs.indeed.com/legal-terms/additional-api-terms-and-guidelines

### Gate obbligatorio
L'approvazione Indeed comunicata dal proprietario non consente ancora di assumere quale servizio sia stato attivato. Prima di scrivere il connettore occorre confermare che l'app abbia accesso al recupero/ricerca degli annunci (`job-retrieval-service`) e acquisire la query/schema autorizzata per i campi necessari.

Lo scope `employer_access` mostrato nell'esempio OAuth della guida non deve essere interpretato automaticamente come autorizzazione al recupero degli annunci.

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
- Non è documentata una directory API globale di tutte le aziende Greenhouse.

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

Il catalogo va popolato soltanto dopo aver verificato il board ID/tenant dalla career page ufficiale. Nessun identificativo deve essere inventato.

### Ricerca
- Interrogare solo board attivi e verificati.
- Se l'API non supporta la ricerca testuale, applicare il filtro localmente sui campi consentiti.
- Normalizzare e deduplicare prima del conteggio e della paginazione.
- Conservare sempre provider, azienda e URL originale.
- Isolare timeout/errori: una board non disponibile non deve bloccare le altre.
- Evitare chiamate sincrone incontrollate a centinaia di board per ogni ricerca. Prima di scegliere cache/sincronizzazione programmata, verificare limiti AlterVista, file disponibili, Cron già esistenti e capacità del runtime.

## 6. Ordine di implementazione

1. Recuperare e revisionare il vero `api/jn-private/aggregate.php`.
2. Confermare che la baseline live sia ancora 5.0.14 prima di qualsiasi patch backend.
3. Acquisire la prova non segreta dei servizi Indeed abilitati e la documentazione/scheda API autorizzata.
4. Definire adapter Indeed e fixture; eseguire test simulati.
5. Collegare Indeed all'orchestratore con feature flag off di default.
6. Costruire il catalogo iniziale di aziende/board ATS verificati.
7. Implementare Greenhouse, Lever e SmartRecruiters come connettori board-based separati.
8. Misurare copertura Italia, volume, freschezza, duplicati e latenza prima dell'attivazione pubblica.
9. Rilasciare patch incrementale con rollback, manifest, SHA-256 e QA; nessun deploy live viene presunto.

## 7. Materiale richiesto per sbloccare il codice

Caricare nel progetto:
- il file originale `api/jn-private/aggregate.php` (non la configurazione);
- la documentazione Indeed ricevuta con l'approvazione, oppure screenshot della Partner Console che mostri soltanto nome dei servizi/prodotti abilitati.

Oscurare client ID, client secret, token, codici di autorizzazione, account ID e qualsiasi dato riservato. Le credenziali vanno configurate direttamente sul server AlterVista e non inviate in chat o nel repository.

## 8. Criteri di accettazione
- CareerJet, Jooble e Adzuna continuano a funzionare senza modifiche alle credenziali.
- Nessun provider viene attivato se privo di credenziali/permessi.
- Indeed risponde con fixture e poi con test live autorizzato.
- Ogni ATS restituisce solo annunci pubblici e link originali validi.
- Errori parziali isolati per provider/board.
- Quote e pacing esistenti conservati; nessun aggiramento dei limiti del provider.
- Nessun segreto nei log, output JSON, documentazione o pacchetti.
- Rollback verificato e nessuna modifica frontend non necessaria.
