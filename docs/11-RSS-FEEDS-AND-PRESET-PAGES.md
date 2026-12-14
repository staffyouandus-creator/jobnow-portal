# 11 — RSS, XML feeds e pagine preset Job Now

**Aggiornato:** 14 dicembre 2026  
**Stato:** Jobicy JSON attivo nella baseline live 5.0.24; RSS Jobicy verificato e integrato nel candidato 5.0.25. Altri feed RSS/XML non sono attivati senza verifica di disponibilità e diritti.  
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

### 2.2 Remote OK — termini favorevoli, ma probe Italia non promosso

Remote OK documenta feed pubblici:
- JSON: https://remoteok.com/api
- RSS: https://remoteok.com/remote-jobs.rss

La FAQ ufficiale dichiara che i feed sono gratuiti e non richiedono autenticazione. Per aggregatori e condivisione pubblica richiede credito a Remote OK e un link a ciascun annuncio originale.

Fonti:
- https://remoteok.com/faq
- https://remoteok.com/remote-jobs.rss
- https://remoteok.com/legal

**Probe diretto 13/12/2026:** `https://remoteok.com/remote-jobs.rss` ha restituito HTTP 410. L'endpoint JSON `https://remoteok.com/api` ha restituito 100 annunci, ma nessuno dei primi 100 aveva una località italiana; 63 risultavano "US Only".

**Decisione aggiornata:** non attivare ora Remote OK per la copertura italiana e non basarsi sul feed RSS finché non torna disponibile. La fonte resta candidata per un preset internazionale da remoto solo se un successivo campione mostra sufficiente rilevanza geografica. Restano obbligatori credito a Remote OK e link a ogni annuncio originale.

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

### 2.5 Jobicy — API JSON pubblica + RSS ufficiale; pilot selezionato

Jobicy documenta sia una API JSON pubblica sia un feed RSS per job board e aggregatori. La documentazione corrente consente la costruzione di job board/aggregatori con attribuzione e link-back alla scheda originale Jobicy.

Endpoint JSON:
- https://jobicy.com/api/jobs?count=100&geo=italy

Endpoint RSS ufficiale:
- https://jobicy.com/jobs/feed?geo=italy

Il feed RSS è stato verificato come RSS 2.0 nella precedente sessione tecnica. Il candidato 5.0.25 usa il feed soltanto per arricchire gli indici directory, non per aggiungere annunci completi al motore risultati. Il parser estrae titolo, azienda, data e categorie; il link viene validato con allowlist HTTPS jobicy.com/jobs/ ma non viene memorizzato. Descrizioni, URL, query utente e località remote non vengono salvati. DTD ed ENTITY sono rifiutati. La pagina directory mostra l'attribuzione e il link al feed ufficiale.

Il parametro geo=italy indica eleggibilità remota in Italia, non una sede fisica. Le aree remote e geografie generiche non vengono aggiunte alla directory «Località». L'RSS integra soltanto suggerimenti di ruolo/parola chiave, categorie e nomi azienda; le località fisiche provengono dai record aggregati.

La documentazione API conferma massimo 100 record per richiesta, cursore opaco nextCursor/hasMore, cursore valido fino a 24 ore, finestra recente di 7 giorni e limite di 1 richiesta/secondo/IP. Il candidato 5.0.25 implementa fino a 5 pagine (massimo 500 annunci), cache dei risultati di pagina di un'ora e stato cursore recuperabile fino a 24 ore. La cache è limitata a 20 pagine complessive.

**Decisione:** Jobicy JSON è attivo nella baseline live 5.0.24. Cursor pagination e RSS directory sono implementati nel candidato 5.0.25, non ancora installato. Il fetch RSS/cURL live deve essere riconfermato su AlterVista dopo il deploy. Dettaglio API: docs/19-BACKEND-5.0.17-JOBICY.md.

### 2.6 Arbeitnow — API JSON, non RSS; condizioni da chiarire

Arbeitnow pubblica una Job Board API JSON con annunci provenienti da ATS e indica l'obbligo di link-back al proprio sito. I termini generali del sito contengono però restrizioni su uso commerciale e visualizzazione pubblica dei materiali, mentre la sezione API prevede condizioni specifiche e possibilità di revoca.

Fonti:
- https://www.arbeitnow.com/blog/job-board-api
- https://www.arbeitnow.com/terms

**Decisione:** non attivare su pagine pubbliche commerciali finché Arbeitnow non conferma per iscritto che il relativo uso API consente l'aggregazione e la visualizzazione pubblica di Job Now. Trattare l'API come sorgente distinta dai feed RSS.

## 3. Valutazione sintetica

| Sorgente | Formato documentato | Stato per Job Now |
|---|---|---|
| Careerjet Publisher | XML feed, widget, API | Candidato prioritario; richiedere condizioni specifiche e chiarire la licenza API esistente |
| Remote OK | RSS e JSON | RSS HTTP 410 nel probe; JSON 0 località Italia nei primi 100; non promosso a pilot |
| Jobicy | JSON API + RSS ufficiale | JSON attivo in 5.0.24; cursor pagination fino a 500 e RSS con refresh orario nel candidato 5.0.25 |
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
- [ ] Implementare un motore generico multi-sorgente RSS/Atom/XML con sicurezza e limiti.
- [x] Implementare il primo adapter RSS Jobicy con allowlist, parser RSS 2.0, cache privata e refresh massimo orario nel candidato 5.0.25.
- [ ] Creare fixture anonime e test per parsing, errori, date, encoding, URL e duplicati.
- [ ] Collegare gli elementi al normalizer comune senza cambiare il contratto dei provider esistenti.
- [ ] Implementare cache/refresh solo dopo audit di storage e hosting.

### Fase RSS-2 — Pilot
- [x] Verificare Remote OK RSS/JSON: RSS 410, JSON 0 località Italia nei primi 100; non promosso a pilot.
- [ ] Valutare Careerjet XML Feed soltanto dopo autorizzazione specifica.
- [ ] Misurare volume, pertinenza per Italia, freschezza, duplicati e latenza.

### Fase RSS-3 — Pagine preset
- [ ] Implementare registro preset.
- [x] Integrare sezioni dinamiche nelle quattro directory esistenti (Ricerche frequenti, Parole chiave, Località, Aziende) nel candidato 5.0.25; il preset «Lavoro da remoto» continua a usare il motore risultati comune.
- [ ] Aggiungere stage, full-time, categorie e località solo dopo verifica dei dati disponibili.
- [ ] Definire canonical, noindex/index e soglie minime di qualità.
- [ ] QA desktop/mobile e test SEO.

## 8. Vincoli permanenti

- Nessuno scraping di Monster, CareerBuilder, LinkedIn, Glassdoor o altri siti che non autorizzano estrazione.
- Nessun feed scoperto tramite endpoint non documentati o reverse engineering.
- Nessuna memorizzazione oltre quanto consentito dalla licenza della fonte.
- Nessuna modifica alle quote, pacing, token, database, Cron o worker email per aggirare limiti esistenti.
- Ogni sorgente è indipendente e disattivabile. Quando viene mostrato un annuncio individuale, vanno conservati attribution e URL originale; l'arricchimento directory-only Jobicy conserva solo i campi minimi consentiti e mostra il link di attribuzione al feed.
- Nessuna attivazione live senza QA, rollback, manifest e checksum.


## 9. Pilot JSON Jobicy — stato tecnico

La prima integrazione 5.0.17–5.0.24 usa l'API JSON pubblica Jobicy. Il candidato 5.0.25 aggiunge un adapter RSS separato, usato soltanto per popolare titoli, categorie e aziende nelle directory. La cache privata è creata dal backend al primo risultato valido, con TTL 3600 secondi, scrittura atomica e guard PHP 404. Il pacing è almeno un secondo per IP server; nessun limite locale daily/total viene applicato a Jobicy, mentre i contatori continuano a essere registrati. I limiti dei provider già esistenti non vengono modificati. Nessun DB o Cron aggiuntivo è introdotto.

Le quattro directory esistenti hanno sezioni dinamiche nel candidato 5.0.25. Il preset «Lavoro da remoto» continua a usare il motore risultati comune; il QA live delle nuove sezioni è pendente dopo installazione.

## 10. Implementazione Job Now 5.0.25 — quattro directory dinamiche

- **Ricerche frequenti:** mantiene le voci curate esistenti e aggiunge fino a 24 suggerimenti dai titoli annunci recenti e dal feed Jobicy. Il titolo «frequenti» resta editoriale: non vengono raccolte né memorizzate le query degli utenti.
- **Parole chiave:** aggiunge fino a 240 titoli/ruoli osservati negli annunci aggregati e Jobicy RSS.
- **Località:** aggiunge fino a 200 città/località fisiche osservate negli annunci; tutte le etichette remote e le aree geografiche generiche sono escluse.
- **Aziende:** conserva il catalogo esistente fino a 1.200 aziende e aggiunge fino a 100 aziende Jobicy non già presenti.
- L'indice privato aggregato conserva soltanto titoli e località fisiche per 180 giorni, senza query utente, descrizioni o URL.
- Il template statico e le rotte esistenti sono mantenuti; la versione centrale JN_VERSION viene aggiornata in index.php e inc/footer.php continua a leggerla senza essere sostituito.
- Stato: implementazione e QA locale completati nel candidato 5.0.25 (41/41 test, PHP lint 6/6, directory render 4/4); QA live dopo installazione ancora pendente.
