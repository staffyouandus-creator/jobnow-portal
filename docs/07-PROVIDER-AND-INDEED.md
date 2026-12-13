# 07 — Provider e integrazione Indeed

Aggiornato il 13 dicembre 2026. Questo documento distingue API per leggere annunci da API per pubblicare annunci: sono direzioni d'integrazione diverse e non vanno confuse.

## Provider attuali in produzione (baseline 5.0.23)
- CareerJet
- Jooble
- Adzuna
- Jobicy

L'ultimo screenshot della ricerca «Lavoro remoto» mostrava CareerJet 20, Jooble 20, Adzuna 20 e Jobicy 100 (160 caricati, 20 visualizzati). È una fotografia di una ricerca, non una garanzia di disponibilità o quota costante.

## Lever — pilot Sysdig nel candidato unificato 5.0.24

Il candidato 5.0.24 aggiunge il solo board pubblico Sysdig tramite `https://api.lever.co/v0/postings/sysdig?mode=json&limit=100`. Il probe live del 13/12/2026 ha restituito 37 posting, 6 con località esplicita «Flexible - Italy» e 33 con `workplaceType=remote` nel totale globale. L'implementazione ammette soltanto annunci pubblicati eleggibili per l'Italia, conserva il link originale e filtra localmente ruolo/località perché l'API è per singolo board e non offre full-text search globale. La cache privata ha TTL 1 ora e guardrail locale di 3 secondi / 1000 chiamate totali. La documentazione Lever dichiara che i posting pubblicati possono essere raccolti da terze parti; [Lever Postings API](https://github.com/lever/postings-api). Il provider non è ancora in produzione: la 5.0.24 è preparata ma non installata.

## Indeed — stato

È stato ricevuto uno screenshot della pagina credenziali dell'app `JobNow Publisher`. Client ID e Client URI sono oscurati; la schermata mostra `Review Status: Approved` e `The application has been approved.`.

Questo prova che la schermata Credentials mostra un'app approvata, ma non dimostra l'accesso ai servizi di ricerca annunci. Un successivo screenshot della home `console.indeed.com/integrations/home` mostra il messaggio **«Console is only available for approved partners»** e specifica che, se l'azienda è già approvata, il company lead deve accedere e richiedere l'aggiunta dell'utente come nuovo utente. L'account usato dall'utente non dispone quindi, al momento, dell'accesso alla Partner Console e non può aprire la scheda APIs and Services.

### Distinzione fondamentale tra API Indeed

1. **Job retrieval / jobSearch:** la guida ufficiale Indeed mostra una query GraphQL `jobSearch` e riporta esplicitamente l'errore che si verifica quando il client non dispone del servizio `job-retrieval-service`. Questo è il servizio da confermare per usare Indeed come fonte di annunci in Job Now.
2. **Job Sync API:** la documentazione ufficiale la descrive come API GraphQL per creare, aggiornare, scadere e verificare annunci pubblicati su Indeed. È un flusso di pubblicazione in uscita e non equivale a un'API per scaricare il catalogo pubblico di annunci.
3. **Credentials / Review Status:** il Partner Console documenta separatamente le credenziali dell'app e la scheda `APIs and Services`, che elenca i servizi provisionati e lo stato di ciascuno.

### Gate di accesso aggiornato

1. Il company lead dell'azienda deve accedere alla Partner Console con un account abilitato.
2. Il company lead deve richiedere l'aggiunta dell'utente Job Now come nuovo utente della società approvata, come indicato dalla schermata Indeed.
3. Solo dopo l'abilitazione aprire Dashboard → Apps → `JobNow Publisher` → **APIs and Services**.
4. Verificare il servizio `job-retrieval-service` o una specifica API di ricerca/lettura annunci equivalente e il relativo stato.
5. Se il servizio non è provisionato, chiedere a Indeed Partner Support una conferma scritta dei permessi per recuperare annunci pubblici e aggregarli in un job board terzo.

Non inviare Client ID, Client Secret, token, account ID o dati riservati in chat/GitHub. Lo screenshot successivo deve mostrare soltanto il nome del servizio e lo stato.

### Documentazione ufficiale esaminata
- [Indeed Partner Console — API e servizi](https://docs.indeed.com/getstarted/partner-console): la scheda APIs and Services elenca i servizi dell'app e i relativi stati; Credentials è una scheda distinta.
- [Integrate with Indeed and call APIs](https://docs.indeed.com/getstarted/integrate-and-call-apis): documenta OAuth client credentials, token server-side, GraphQL `jobSearch` e l'esempio di errore `job-retrieval-service`.
- [Job Sync API](https://docs.indeed.com/job-sync-api): descrive creazione e gestione degli annunci pubblicati su Indeed.
- [Additional API Terms and Guidelines](https://docs.indeed.com/legal-terms/additional-api-terms-and-guidelines).

La guida OAuth mostra `employer_access` come scope di esempio per operazioni employer. Non assumere che questo scope, da solo, abiliti `jobSearch`.

### Implementazione prevista se il permesso è confermato
1. Creare adapter Indeed indipendente.
2. Inserire credenziali solo in configurazione privata server-side.
3. Gestire token OAuth server-side, scadenza e rinnovo secondo la documentazione autorizzata.
4. Usare soltanto campi e query consentiti dall'app.
5. Normalizzare i risultati allo schema comune.
6. Applicare timeout, pacing e gestione rate-limit conformi alla documentazione.
7. Conservare attribuzione e URL originale.
8. Aggiungere fixture di test con risposte anonimizzate.
9. Testare deduplicazione e ordinamento cross-provider.
10. Attivare il provider con feature flag/configurazione solo dopo QA e verifica dei permessi reali.

Non inserire mai chiavi, client secret, token o account ID riservati in issue, README, commit o repository pubblico.

## LinkedIn — stato: non integrabile come normale fonte aggregata senza accordo scritto specifico

### Cosa offrono le API ufficiali
La documentazione LinkedIn Talent Solutions relativa alla Job Posting API riguarda principalmente l'invio e la gestione di annunci su LinkedIn da parte di ATS, clienti e distributori autorizzati. Non è un'API pubblica per cercare e scaricare annunci da LinkedIn verso un portale esterno.

La documentazione indica inoltre che LinkedIn non sta accettando nuove partnership per la vecchia Job Posting API e rimanda al percorso Apply Connect per l'accesso ai servizi di pubblicazione.

### Vincolo decisivo per Job Now
I LinkedIn API Terms:
- vietano scraping, crawling e raccolta automatizzata al di fuori delle API ufficiali;
- vietano di mescolare i contenuti LinkedIn con dati di terze parti;
- vietano di aggregare risultati con dati di terze parti in modo da non rendere attribuibile il contenuto a LinkedIn;
- impongono limiti di conservazione e cancellazione dei contenuti.

Queste condizioni rendono LinkedIn non idoneo, allo stato della documentazione consultata, a essere aggiunto come semplice provider nella lista unificata CareerJet/Jooble/Adzuna/Indeed. Anche un accesso API LinkedIn concesso per altri scopi non autorizzerebbe automaticamente la raccolta o l'aggregazione di annunci.

**Decisione:** non sviluppare scraping né un adapter LinkedIn ordinario. Riaprire la valutazione soltanto se LinkedIn concede per iscritto un feed/API e un accordo che autorizzino espressamente ricerca, visualizzazione e aggregazione in un job board terzo.

Riferimenti:
- [LinkedIn Job Posting API Overview](https://learn.microsoft.com/en-us/linkedin/talent/job-postings/api/overview?view=li-lts-2026-04)
- [LinkedIn API Terms of Use](https://www.linkedin.com/legal/l/api-terms-of-use)
- [LinkedIn Jobs Terms and Conditions](https://www.linkedin.com/legal/jobs-terms-conditions)

## Monster — stato: partnership da esplorare, nessuna API pubblica di ricerca in uscita verificata

La documentazione ufficiale Monster per i partner espone guide per:
- pubblicazione in tempo reale e job feeds verso Monster;
- Easy Apply e flussi candidatura;
- ricerca candidati nel database CV.

Queste funzionalità sono prevalentemente orientate a distribuire offerte dei clienti su Monster o a gestire candidature e candidati. Non è stata individuata una API pubblica self-service che consenta a Job Now di interrogare e riutilizzare il catalogo annunci Monster.

I Termini Monster vietano data mining, robot, spider, metodi analoghi di estrazione, nonché aggregazione, copia o duplicazione dei contenuti, salvo quanto autorizzato dai termini o da un contratto specifico.

**Decisione:** nessuno scraping. Possibile contattare Monster per una partnership/licenza di distribuzione dati in uscita e ottenere conferma scritta di:
- disponibilità di feed/API per job board terzi;
- diritto di visualizzare e aggregare annunci in Job Now;
- copertura Italia;
- attribuzione, URL originali, caching, quote, costi e durata licenza.

Contatto indicato nella pagina ufficiale partner: platformpartners@monster.com.

Riferimenti:
- [Monster API Guides](https://hiring.monster.com/solutions/api-guides/)
- [Monster Terms of Use](https://www.monster.com/inside/terms-of-use)

## InfoJobs — distinzione tra Italia e Spagna

### Italia
InfoJobs Italia ha cessato le attività il 31 dicembre 2025. Il sito italiano dichiara ufficialmente che la piattaforma è chiusa e non più disponibile. Non va quindi inserita nella roadmap come fonte attiva per offerte italiane.

Riferimenti:
- [Avviso ufficiale di chiusura InfoJobs Italia](https://assistenza.infojobs.it/hc/it/articles/23116648861084-CHIUSURA-INFOJOBS-ITALIA)
- [Sito InfoJobs Italia](https://www.infojobs.it/)

### Spagna
Il portale developer InfoJobs documenta un'API REST per la ricerca offerte:
- GET /offer — ricerca offerte secondo criteri;
- GET /offer/{offerId} — dettaglio offerta;
- registrazione app e credenziali sviluppatore.

Questa API può essere valutata per un'eventuale copertura spagnola, ma non ripristina il catalogo italiano chiuso e non va confusa con una fonte italiana.

Riferimenti:
- [InfoJobs Developer Site](https://developer.infojobs.net/)
- [Elenco ufficiale operazioni API](https://developer.infojobs.net/documentation/operation-list/index.xhtml)

## Glassdoor — stato: non prioritario, partnership API non disponibile per nuovi sviluppatori secondo le informazioni correnti

Glassdoor mantiene annunci, recensioni e informazioni retributive, ma la documentazione di supporto individuata indica che non supporta più le partnership API. Le vecchie pagine developer e gli esempi storici non sono prova di un accesso oggi ottenibile.

**Decisione:** non basare l'integrazione su vecchi endpoint, chiavi di terze parti o scraping. Rivalutare soltanto in presenza di un accordo scritto o di un feed/licenza autorizzata. Gli annunci già pubblicati su Indeed e Glassdoor possono sovrapporsi: evitare di contare come fonti indipendenti annunci duplicati senza un criterio di provenienza.

Riferimenti:
- [Glassdoor Help Center — Glassdoor API](https://help.glassdoor.com/s/article/Glassdoor-API?language=en_US)
- [Glassdoor Help Center](https://help.glassdoor.com/)

## ATS con API ufficiali per job board aziendali — candidati concreti

Queste API possono ampliare la copertura tramite career page delle singole aziende, ma non sono necessariamente aggregatori nazionali di annunci.

- [Greenhouse Job Board API](https://developers.greenhouse.io/job-board.html): API per accedere alle offerte pubblicate su uno specifico job board Greenhouse. Valutare integrazione per azienda/board e condizioni di accesso.
- [Lever Postings API](https://github.com/lever/postings-api): API REST per recuperare annunci pubblici di una specifica azienda/tenant Lever; supporta paginazione e query secondo la documentazione del progetto.
- [SmartRecruiters Posting API](https://developers.smartrecruiters.com/docs/posting-api): accesso a posting resi pubblici da aziende che usano SmartRecruiters. La documentazione distingue la Posting API pubblica e la Job Board API per partner.

## Registro ATS — verifica endpoint del 13/12/2026

È stato creato un primo registro di board con chiamate dirette agli endpoint pubblici:

| ATS | Azienda | Board/tenant | Annunci totali osservati | Italia |
|---|---|---|---:|---:|
| Greenhouse | Datadog | `datadog` | 405 | 2 |
| Greenhouse | Airbnb | `airbnb` | 179 | 3 |
| Lever | Sysdig | `sysdig` | 37 | 6 |
| SmartRecruiters | Everience | `EVERIENCE` | 25 pubblici | 25 |

I conteggi sono snapshot e non garantiscono copertura futura. Gli endpoint sono tecnicamente raggiungibili. La disponibilità pubblica non è da sola una licenza di redistribuzione: Greenhouse e SmartRecruiters richiedono ancora una revisione dei termini applicabili a un aggregatore terzo. Lever documenta la possibilità di scraping da terzi dei posting pubblicati, mantenendo il link originale.

Registro e dettagli: [docs/18-ATS-BOARD-REGISTRY.md](18-ATS-BOARD-REGISTRY.md) e [data/ats-board-registry.json](../data/ats-board-registry.json).

## Aggregatori/feed da valutare
- [Arbeitnow Job Board API](https://arbeitnow.com/blog/job-board-api): feed pubblico JSON, senza API key secondo la documentazione pubblicata da Arbeitnow. Copertura EU/DACH e remote; da misurare la rilevanza effettiva per annunci italiani e le condizioni aggiornate.
- [Remote OK API](https://remoteok.com/api) e [termini](https://remoteok.com/legal): fonte verticale remote; rispettare le indicazioni di attribuzione e link-back contenute nel feed/termini.

## Criteri di selezione
Valutare provider e aggregatori solo dopo aver verificato:
- API ufficiale o feed autorizzato;
- termini d'uso e diritto di visualizzare/aggregare annunci;
- copertura Italia e qualità dei dati;
- frequenza di aggiornamento;
- stabilità e disponibilità;
- limiti, costi e condizioni commerciali;
- identificativi e deduplicazione;
- URL di origine e attribuzione.

Non effettuare scraping di siti che lo vietano o aggirare login, CAPTCHA, rate limit o controlli tecnici.

## Principio di prodotto
L'obiettivo non è aggiungere fonti indiscriminatamente, ma aumentare copertura e qualità senza duplicati, violazioni contrattuali, dati obsoleti o rallentamenti. Ogni fonte deve poter essere attivata/disattivata in modo indipendente.


## RSS/XML e pagine preset — valutazione del 13/12/2026

È stata aggiunta una valutazione documentata in [11-RSS-FEEDS-AND-PRESET-PAGES.md](11-RSS-FEEDS-AND-PRESET-PAGES.md).

Esito sintetico:
- Careerjet Publisher dichiara XML Feeds for Jobs; richiedere condizioni specifiche. I termini della Job Search API gratuita limitano la creazione di database/search index o job search service indipendenti e la memorizzazione dei dati; la Job Data API è il prodotto commerciale licenziato da valutare. Verificare per iscritto che il modello multi-provider di Job Now sia coperto.
- Remote OK documenta l'uso aggregatore con credito/link-back, ma il probe del 13/12/2026 ha restituito HTTP 410 dall'RSS e 0 località italiane nei primi 100 record JSON: non promosso a pilot Italia.
- Monster non ha un feed pubblico outbound verificato; i termini pubblici vietano scraping e aggregazione/copia senza autorizzazione.
- CareerBuilder Jobfeed è descritto come informazione per uso interno; nessuna pubblicazione pubblica senza licenza aggiuntiva.
- Arbeitnow espone API JSON, non RSS; le condizioni generali e API vanno chiarite prima dell'uso pubblico/commerciale.

I feed devono passare da un Feed Adapter Registry server-side, normalizer e deduplicator comuni. Le pagine preset devono essere landing page curate (remote, stage, full-time, categorie, località), non copie integrali dei portali esterni. Nessun feed con stato autorizzativo pending può essere attivato.


## Jobicy — primo pilot API pubblico

Jobicy è stato selezionato come primo pilot per annunci remote eleggibili in Italia. La documentazione API dichiara l'uso per job boards/aggregators, anche commerciale, con attribuzione e link-back. Il backend 5.0.17 implementa l'endpoint JSON `https://jobicy.com/api/jobs?count=100&geo=italy`, cache 1h, pacing 1 req/sec, normalizzazione e link alla scheda Jobicy. QA locale superato; installazione live pendente. Dettagli: [docs/19-BACKEND-5.0.17-JOBICY.md](19-BACKEND-5.0.17-JOBICY.md).
