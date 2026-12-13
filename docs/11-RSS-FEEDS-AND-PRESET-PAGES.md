# 11 — RSS, XML feeds e pagine preset Job Now

**Aggiornato:** 13 dicembre 2026  
**Stato:** valutazione documentale completata; nessun nuovo feed attivato in produzione.  
**Portale:** https://jobnow.altervista.org/

## 1. Obiettivo

Valutare feed RSS 2.0, Atom, XML job feed e API pubbliche come canale aggiuntivo per alimentare pagine interne di Job Now basate su preset di ricerca.

Il feed è un formato/trasporto: non costituisce da solo una licenza di riutilizzo. Ogni sorgente deve autorizzare espressamente la visualizzazione pubblica, l'aggregazione con altre fonti, la memorizzazione/cache e l'uso per pagine SEO.

La funzione non deve essere confusa con la creazione di un feed RSS di Job Now in uscita. Qui si valuta l'importazione di feed esterni per alimentare pagine e risultati interni.

## 2. Esito della verifica delle fonti

### 2.1 Careerjet — candidato prioritario, ma con gate contrattuale

La pagina ufficiale Careerjet per publisher dichiara tre modalità per mostrare offerte sul proprio sito:
- widget JobBox/SearchBox;
- API per incorporare risultati di ricerca;
- XML Feeds for Jobs, descritti come accesso alle offerte Careerjet tramite feed XML.

Fonte ufficiale: https://www.careerjet.com/partners/publishers

La presenza del prodotto XML Feed è un segnale positivo, ma la pagina pubblica non espone in modo sufficiente schema, refresh, retention, caching, attribuzione, deduplicazione e diritti di aggregazione con altre fonti. Occorre iscrizione/contatto publisher e conferma scritta delle condizioni per Job Now.

**Avvertenza importante sulla Job Search API gratuita:** i termini ufficiali attualmente pubblicati la descrivono come servizio per publisher che integrano la ricerca Careerjet e inviano traffico candidato a Careerjet. Gli stessi termini vietano, tra l'altro, raccolta massiva non collegata a tale scopo e creazione di un database, search index o servizio di ricerca lavoro indipendente/concorrente con i dati Careerjet. La FAQ dichiara inoltre che la Job Search API non consente di conservare link e dati degli annunci; per requisiti diversi indica la paid Job Data API.

Fonti:
- https://www.careerjet.com/partners/api/terms-and-conditions
- https://www.careerjet.com/faqs
- https://www.careerjet.com/recruiter/jobs-data-api
- https://www.careerjet.com/recruiter/jobs-data-api/documentation

La Job Data API è presentata da Careerjet come accesso commerciale/licenziato ad alto volume, per applicazioni basate sui dati. La documentazione espone endpoint di ricerca e dettaglio, campi strutturati, identificativi e prezzi per pacchetti di chiamate. Prima di acquistare o sviluppare, ottenere un'offerta e confermare per iscritto che la licenza copra:
- un job board/aggregatore pubblico di terze parti;
- visualizzazione in pagine preset indicizzabili;
- cache e durata di conservazione;
- normalizzazione, deduplicazione e combinazione con altre fonti;
- uso dei link e delle descrizioni;
- attribution, click tracking e revenue share;
- copertura Italia e limiti di chiamata.

**Decisione:** non riutilizzare i dati Careerjet per nuove pagine persistenti o per un indice indipendente finché l'accordo attuale non sia verificato. L'uso corrente della Job Search API in Job Now deve essere sottoposto a chiarimento scritto con Careerjet, dato il modello multi-provider del portale. Non presumere che il prodotto XML Feed abbia automaticamente gli stessi o diversi diritti della Job Search API: chiedere il contratto specifico del feed.

### 2.2 Remote OK — feed RSS pubblico utilizzabile secondo le istruzioni pubblicate

Remote OK documenta feed pubblici:
- JSON: https://remoteok.com/api
- RSS: https://remoteok.com/remote-jobs.rss

La FAQ ufficiale dichiara che i feed sono gratuiti e non richiedono autenticazione. Per aggregatori e condivisione pubblica richiede credito a Remote OK e un link a ciascun annuncio originale.

Fonti:
- https://remoteok.com/faq
- https://remoteok.com/remote-jobs.rss
- https://remoteok.com/legal

**Decisione:** candidato per un adapter feed in modalità test e per una futura pagina preset "Lavoro da remoto". Prima dell'attivazione, conservare copia/versione dei termini e verificare che il comportamento effettivo rispetti attribution e link-back. La copertura è verticale/remote e non va presentata come fonte generalista del mercato italiano.

### 2.3 Monster — non attivare senza licenza specifica

Non è stata individuata documentazione ufficiale pubblica che offra un feed RSS/XML in uscita per job board terzi.

I termini Monster attualmente pubblicati:
- vietano data mining, robot, spider e metodi analoghi di estrazione;
- vietano aggregazione, copia o duplicazione dei contenuti, salvo autorizzazione;
- limitano riproduzione, visualizzazione e distribuzione pubblica/commerciale dei contenuti al di fuori dei casi consentiti.

La pagina dei termini include Monster e CareerBuilder tra i Provider Sites. I termini sono aggiornabili e l'ambito geografico/contrattuale va verificato per l'eventuale accordo italiano.

Fonti:
- https://www.monster.com/inside/terms-of-use
- https://hiring.monster.com/solutions/api-guides/

**Decisione:** nessun RSS scraping, parsing di endpoint non documentati o feed non autorizzato. Chiedere a Monster un feed partner outbound e licenza per syndication/aggregazione in Job Now.

### 2.4 CareerBuilder — Jobfeed non equivale a licenza di pubblicazione pubblica

Non è stata trovata documentazione ufficiale pubblica di un RSS general-purpose per distribuire annunci CareerBuilder a job board terzi.

La documentazione prodotto CareerBuilder/Jobfeed descrive Jobfeed come servizio informativo per uso interno del cliente. Le condizioni avvertono inoltre che i dati possono includere annunci non corretti, non aggiornati o duplicati e richiedono verifica sulla fonte originale.

Fonti:
- https://careerbuilderproductterms.jobs.net/page/productterms
- https://www.careerbuilder.com/inside/terms-of-use

**Decisione:** non importare Jobfeed in pagine pubbliche sulla base di un accesso per uso interno. Richiedere una licenza specifica di distribuzione pubblica e feed/API in uscita.

### 2.5 Arbeitnow — API JSON, non RSS; condizioni da chiarire

Arbeitnow pubblica una Job Board API JSON con annunci provenienti da ATS e indica l'obbligo di link-back al proprio sito. I termini generali del sito contengono però restrizioni su uso commerciale e visualizzazione pubblica dei materiali, mentre la sezione API prevede condizioni specifiche e possibilità di revoca.

Fonti:
- https://www.arbeitnow.com/blog/job-board-api
- https://www.arbeitnow.com/terms

**Decisione:** non attivare su pagine pubbliche commerciali finché Arbeitnow non conferma per iscritto che il relativo uso API consente l'aggregazione e la visualizzazione pubblica di Job Now. Trattare l'API come sorgente distinta dai feed RSS.

## 3. Valutazione sintetica

| Sorgente | Formato documentato | Stato per Job Now |
|---|---|---|
| Careerjet Publisher | XML feed, widget, API | Candidato prioritario; richiedere condizioni specifiche e chiarire la licenza API esistente |
| Remote OK | RSS e JSON | Candidato per test; credito e link a ogni annuncio originale |
| Monster | Nessun RSS pubblico outbound verificato | Bloccato senza licenza/accordo scritto |
| CareerBuilder / Jobfeed | Prodotto Jobfeed | Uso interno dichiarato; non usare su pagine pubbliche senza licenza diversa |
| Arbeitnow | JSON API | In attesa di chiarimento scritto su uso pubblico/commerciale |

## 4. Architettura proposta: Feed Adapter Registry

Non creare un parser speciale dentro la pagina frontend e non chiamare i feed dal browser del visitatore. Implementare un livello server-side isolato:

1. **Feed registry:** elenco delle sole sorgenti approvate, URL HTTPS, formato, stato autorizzativo, condizioni e configurazione di refresh.
2. **Feed fetcher:** richieste server-side con timeout, limite dimensione, verifica HTTPS, allowlist host, ETag/If-Modified-Since quando supportati e gestione 304.
3. **Parser isolato:** RSS 2.0, Atom e XML job feed; DTD ed entità esterne disabilitate; limiti su elementi e profondità; rifiuto di XML malformato.
4. **Normalizer:** trasformazione nello schema comune Job Now, mantenendo source ID, external ID, titolo, azienda, località, descrizione/estratto consentito, data, URL originale e attribution.
5. **Deduplicator:** riuso della deduplicazione comune; preferire ID sorgente e URL canonico, usare fingerprint conservativi solo cross-provider e non fondere annunci distinti.
6. **Freshness/expiry:** registrare first_seen, last_seen, published_at e stato; rimuovere o nascondere annunci non più presenti secondo le regole del feed e della licenza. Non dedurre che un elemento assente da un singolo feed sia scaduto se il feed è parziale.
7. **Cache:** memorizzare soltanto i campi consentiti dalla licenza, con TTL e retention specifici per sorgente. Non introdurre nuove tabelle o Cron prima di aver verificato il runtime AlterVista e le persistenze già disponibili.
8. **Health status:** ultimo fetch, HTTP status, parse error, numero item e data ultimo successo; mai registrare token o credenziali.
9. **Feature flag:** ogni feed resta off finché stato autorizzativo, parser, fixture e QA non sono completati.

Il parser deve prevenire SSRF: l'URL non deve essere modificabile liberamente da un utente pubblico; usare allowlist di host approvati e non seguire redirect verso host non autorizzati.

## 5. Pagine preset interne

La pagina preset deve essere una vista editoriale/SEO della ricerca Job Now, non un mirror integrale di un portale esterno.

Esempi di preset:
- Lavoro da remoto;
- Stage e tirocini;
- Offerte full-time;
- Tempo indeterminato;
- Lavoro amministrativo;
- Offerte per regione/provincia;
- Offerte per categoria professionale.

Ogni preset ha configurazione esplicita:
- slug e titolo;
- introduzione editoriale originale;
- keyword/categoria;
- località o area geografica;
- filtri contratto/orario/remote;
- sorgenti autorizzate;
- ordinamento e numero iniziale di annunci;
- canonical URL e regole index/noindex;
- data aggiornamento e stato feed.

Non generare pagine indicizzabili per ogni combinazione arbitraria di keyword/località/fonti. Evitare doorway pages, pagine vuote, duplicati SEO e contenuti descrittivi copiati dai provider. Indicizzare soltanto preset con contenuto sufficiente, aggiornato e realmente utile; gli altri restano noindex o non pubblicati.

Le pagine preset devono usare la stessa normalizzazione, deduplicazione, filtri e card annunci della pagina risultati, mantenendo il link originale e la provenienza di ogni offerta.

## 6. Vantaggi e limiti

### Vantaggi
- popolamento di landing page con query predefinite;
- maggiore copertura su nicchie come lavoro remoto;
- separazione tra acquisizione feed e richiesta sincrona ai provider;
- aggiornamento/cache indipendenti per sorgente;
- possibilità di creare pagine SEO curate senza moltiplicare le chiamate API per ogni visita.

### Limiti
- i feed possono contenere soltanto una selezione di annunci;
- aggiornamento, descrizioni e identificativi possono essere incompleti;
- feed XML non significa RSS standard;
- una fonte può cambiare formato, URL o disponibilità;
- le licenze possono vietare storage, redistribuzione o indicizzazione;
- i duplicati tra API, feed e ATS devono essere gestiti;
- i feed remoti non garantiscono copertura sufficiente del mercato italiano.

## 7. Roadmap di implementazione

### Fase RSS-0 — Compliance e fonti
- [x] Verificare documentazione publisher Careerjet e feed pubblici Remote OK.
- [x] Verificare restrizioni pubbliche Monster/CareerBuilder.
- [x] Rilevare la distinzione Careerjet Job Search API / Job Data API.
- [ ] Chiedere a Careerjet autorizzazione e condizioni per XML Publisher Feed e uso aggregato in pagine preset.
- [ ] Chiarire con Careerjet che l'integrazione API attuale di Job Now sia conforme al modello multi-provider.
- [ ] Ottenere conferma scritta da Monster/CareerBuilder per feed outbound e pubblicazione pubblica, se disponibili.
- [ ] Chiarire con Arbeitnow il perimetro di riutilizzo pubblico/commerciale.

### Fase RSS-1 — Motore feed
- [ ] Definire feed registry e stato autorizzativo.
- [ ] Implementare fetcher e parser RSS/Atom/XML con sicurezza e limiti.
- [ ] Creare fixture anonime e test per parsing, errori, date, encoding, URL e duplicati.
- [ ] Collegare gli elementi al normalizer comune senza cambiare il contratto dei provider esistenti.
- [ ] Implementare cache/refresh solo dopo audit di storage e hosting.

### Fase RSS-2 — Pilot
- [ ] Usare Remote OK come prima fixture/pilot RSS autorizzata, con attribution e link-back.
- [ ] Valutare Careerjet XML Feed soltanto dopo autorizzazione specifica.
- [ ] Misurare volume, pertinenza per Italia, freschezza, duplicati e latenza.

### Fase RSS-3 — Pagine preset
- [ ] Implementare registro preset.
- [ ] Creare una prima pagina "Lavoro da remoto".
- [ ] Aggiungere stage, full-time, categorie e località solo dopo verifica dei dati disponibili.
- [ ] Definire canonical, noindex/index e soglie minime di qualità.
- [ ] QA desktop/mobile e test SEO.

## 8. Vincoli permanenti

- Nessuno scraping di Monster, CareerBuilder, LinkedIn, Glassdoor o altri siti che non autorizzano estrazione.
- Nessun feed scoperto tramite endpoint non documentati o reverse engineering.
- Nessuna memorizzazione oltre quanto consentito dalla licenza della fonte.
- Nessuna modifica alle quote, pacing, token, database, Cron o worker email per aggirare limiti esistenti.
- Ogni sorgente è indipendente, disattivabile e deve conservare attribution e URL originale.
- Nessuna attivazione live senza QA, rollback, manifest e checksum.
