# 07 — Provider e integrazione Indeed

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

## Altre fonti da valutare

### ATS con API ufficiali per job board aziendali
Queste API possono ampliare la copertura tramite career page delle singole aziende, ma non sono necessariamente aggregatori nazionali di annunci.

- [Greenhouse Job Board API](https://developers.greenhouse.io/job-board.html): API per accedere alle offerte pubblicate su uno specifico job board Greenhouse. Valutare integrazione per azienda/board e condizioni di accesso.
- [Lever Postings API](https://github.com/lever/postings-api): API REST per recuperare annunci pubblici di una specifica azienda/tenant Lever; supporta paginazione e query secondo la documentazione del progetto.
- [SmartRecruiters Posting API](https://developers.smartrecruiters.com/docs/posting-api): accesso a posting resi pubblici da aziende che usano SmartRecruiters. La documentazione distingue la Posting API pubblica e la Job Board API per partner.

### Aggregatori/feed da valutare
- [Arbeitnow Job Board API](https://arbeitnow.com/blog/job-board-api): feed pubblico JSON, senza API key secondo la documentazione pubblicata da Arbeitnow. Copertura EU/DACH e remote; da misurare la rilevanza effettiva per annunci italiani e le condizioni aggiornate.
- [Remote OK API](https://remoteok.com/api) e [termini](https://remoteok.com/legal): fonte verticale remote; rispettare le indicazioni di attribuzione e link-back contenute nel feed/termini.

### Criteri di selezione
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
