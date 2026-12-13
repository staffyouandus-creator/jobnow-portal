# 07 — Provider e integrazione Indeed

Aggiornato il 13 dicembre 2026. Questo documento distingue API per leggere annunci da API per pubblicare annunci: sono direzioni d'integrazione diverse e non vanno confuse.

## Provider attuali
- CareerJet
- Jooble
- Adzuna

L'ultimo screenshot fornito mostrava 20 annunci per fonte, 60 complessivi. È una fotografia di una ricerca, non una garanzia di disponibilità o quota costante.

## Indeed — stato

L'utente comunica che le API Indeed sono state approvate. Questa informazione è registrata come dichiarazione del proprietario del progetto; non abbiamo ancora acquisito i dettagli dell'app approvata, degli scope e dei servizi abilitati.

### Documentazione ufficiale esaminata
- [Indeed Partner Docs — Integrate with Indeed and call APIs](https://docs.indeed.com/getstarted/integrate-and-call-apis)
- [Indeed Partner Docs — Frequently asked questions](https://docs.indeed.com/support/faq)
- [Indeed Partner Docs — Additional API Terms and Guidelines](https://docs.indeed.com/legal-terms/additional-api-terms-and-guidelines)

La documentazione ufficiale descrive un ecosistema Partner con app create/abilitate da Indeed, credenziali OAuth client ID/client secret in Partner Console, scambio server-side per token e chiamate GraphQL all'endpoint API Indeed. I token documentati hanno durata di un'ora. La guida di integrazione mostra anche un esempio di query jobSearch, ma l'accesso a uno specifico servizio/API è subordinato ai permessi effettivamente assegnati all'app: la documentazione riporta un esempio di errore quando il client non ha accesso al servizio job-retrieval-service.

**Conseguenza per Job Now:** l'approvazione comunicata dall'utente è un prerequisito importante, ma prima di sviluppare il connettore dobbiamo identificare esattamente il prodotto Indeed abilitato e verificare che includa il servizio di ricerca/recupero annunci, non soltanto API per pubblicazione/gestione offerte, candidate sync o employer workflows.

### Materiale necessario prima dello sviluppo
- Nome esatto del prodotto/API approvato e versione.
- Conferma che l'app disponga del servizio job retrieval/job search necessario a leggere annunci pubblici.
- Documentazione ufficiale e schema GraphQL autorizzato.
- Scope OAuth e modalità di autenticazione.
- Ambiente sandbox/test e credenziali di test.
- Quote, rate limit, timeout e limiti di paginazione.
- Campi risposta e identificativo univoco annuncio.
- Regole di caching e retention.
- Requisiti di attribuzione, logo e link all'annuncio originale.
- Condizioni di visualizzazione, redistribuzione e deep link.
- Eventuali restrizioni geografiche o di categoria.

Non inserire mai chiavi, client secret, token o account ID riservati in issue, README, commit o repository pubblico.

### Implementazione prevista
1. Creare adapter Indeed indipendente.
2. Inserire credenziali solo in configurazione privata server-side.
3. Gestire token OAuth server-side, scadenza e rinnovo secondo la documentazione ufficiale.
4. Normalizzare i risultati allo schema comune.
5. Applicare timeout, pacing e gestione rate-limit conformi alla documentazione.
6. Conservare attribuzione e URL originale.
7. Aggiungere fixture di test con risposte anonimizzate.
8. Testare deduplicazione e ordinamento cross-provider.
9. Attivare il provider con feature flag/configurazione solo dopo QA e verifica dei permessi reali.
10. Monitorare errori e consumo senza registrare segreti.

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
