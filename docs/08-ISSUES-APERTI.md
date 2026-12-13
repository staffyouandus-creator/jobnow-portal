# 08 — Registro problemi aperti

## JN-001 — Link footer "Cerca lavoro" non cliccabili
Priorità: alta. Stato: non riprodotto nell'automazione; segnalazione utente aperta.

Il 13/12/2026 un browser automatizzato ha cliccato correttamente tutti e quattro i link:
- Ricerche frequenti → /ricerche-frequenti/
- Offerte per parola chiave → /parole-chiave/
- Offerte per luogo → /localita/
- Offerte per azienda → /aziende/

L'utente continua a riferire che non riesce a cliccarli. Non dichiarare il problema risolto. Riprodurre nella sessione e viewport utente, controllare overlay, pseudo-elementi, stacking context, pointer events, dimensioni hitbox, scroll container e touch. Verificare se il click è impedito da estensioni o zoom/browser.

## JN-002 — Filtro distanza
Priorità: alta. Stato: da implementare correttamente.

Il flusso GPS recupera la località tramite reverse geocoding ma perde le coordinate prima della ricerca. Il filtro storico confronta località testuali e non calcola un raggio. Richiesti raggi 4/8/16/26/40/80 km. Servono coordinate di origine e annunci, fonte geografica affidabile e test Haversine.

## JN-003 — Indeed API
Priorità: alta. Stato: schermata Credentials dell'app mostra Review Status Approved; servizio di ricerca annunci non verificato.

La guida ufficiale Indeed documenta OAuth client credentials e GraphQL `jobSearch`, ma mostra un errore quando il client non ha accesso al servizio `job-retrieval-service`. La schermata ricevuta non mostra la scheda APIs and Services. Acquisire screenshot non sensibile della lista servizi e relativi stati. Non inviare client secret o token in chat/GitHub.

## JN-004 — Altre fonti
Priorità: media. Stato: ricerca e valutazione.

Candidati: feed autorizzati e ATS board-based. Valutare copertura Italia, licenza, costo, quota, qualità e attribution.

## JN-005 — Caricamento progressivo 20 annunci
Priorità: media. Stato: da sviluppare.

Pulsante "Carica altri 20 annunci", conteggio caricati/visualizzati, deduplicazione e ordinamento globale. Evitare nuove richieste ai provider a ogni click.

## JN-006 — QA live 5.0.15 e 5.0.16
Priorità: alta. Stato: 5.0.16 installata secondo l'utente; QA live fallito per errore quota su tutte le fonti. Installazione frontend 5.0.15 ancora non confermata.

Verificare versione CSS/JS e markup live per 5.0.15; diagnosticare il blocco quota 5.0.16 e ripetere il test di risultati, fonti, deduplicazione e messaggi quota.

## JN-007 — Quote locali e runtime aggregatore
Priorità: alta. Stato: verifica end-to-end ancora da completare.

La baseline documentata 5.0.14 disattiva il limite giornaliero locale e conserva il limite totale e il pacing. La patch 5.0.16 è stata installata secondo l'utente. Il test live del 13/12/2026 restituisce un errore di quota per tutte le fonti. Distinguere limite giornaliero, totale, contatori persistenti e versione runtime effettivamente installata prima di intervenire. Il runtime standalone caricato separatamente è più vecchio e ha logica diversa: non usarlo come base.

## JN-008 — Job Alert e notifiche
Priorità: media. Stato: UI presente, QA end-to-end incompleto.

Verificare double opt-in, invio worker, Cron, disiscrizione e Web Push separatamente.

## JN-009 — Accesso LinkedIn
Priorità: media. Stato: non idoneo all'aggregazione ordinaria sulla base dei termini/API consultati.

Le API ufficiali individuate sono orientate alla pubblicazione/gestione annunci verso LinkedIn, non al recupero del catalogo per un aggregatore esterno. I termini API vietano scraping e commistione non autorizzata di dati di terze parti. Nessuno sviluppo scraping. Rivalutare solo con accordo scritto esplicito che autorizzi ricerca e aggregazione in Job Now.

## JN-010 — Accesso Monster
Priorità: media. Stato: partnership da esplorare.

Le guide API pubbliche sono orientate a job posting verso Monster, Easy Apply e candidate search; non è stata individuata una API pubblica per estrarre annunci Monster. I termini vietano data mining e aggregazione/copia salvo autorizzazione. Contattare platformpartners@monster.com per verificare eventuale feed in uscita/licenza per job board terzi.

## JN-011 — InfoJobs Italia
Priorità: chiusa/esclusa. Stato: piattaforma italiana cessata il 31/12/2025.

Non pianificare integrazione come fonte italiana. L'API documentata per InfoJobs Spagna è distinta e non fornisce il catalogo italiano.

## JN-012 — Glassdoor
Priorità: bassa. Stato: non disponibile per nuova integrazione API sulla base delle informazioni attuali.

Non usare endpoint legacy o scraping. Rivalutare solo con feed/licenza autorizzata e conferma contrattuale.

## JN-013 — Sorgente orchestratore aggregato mancante
Priorità: chiusa. Stato: file ricevuto e audit completato il 13/12/2026.

Il file originale `api/jn-private/aggregate.php` è stato ricevuto separatamente, sottoposto a `php -l` e a test deterministici con fixture. Non è stato committato nel repository pubblico perché è sorgente privato del portale.

## JN-014 — Baseline runtime
Priorità: alta. Stato: baseline 5.0.14.

Usare il runtime incluso nella patch 5.0.14. Il file standalone caricato separatamente è più vecchio e riattiverebbe il blocco quando `daily_limit=0`. La configurazione privata deve restare intatta.

## JN-015 — Registro aziende ATS
Priorità: alta per copertura ATS. Stato: da costruire.

Greenhouse e Lever richiedono il board token/site di ciascuna azienda; SmartRecruiters richiede companyIdentifier. Non è documentata una directory universale di aziende per questi endpoint. Creare un catalogo verificato di career page e identificativi, evitando tenant inventati e annunci interni.

## JN-016 — Indeed job retrieval permission
Priorità: bloccante per attivazione Indeed. Stato: prova incompleta.

La schermata dell'app `JobNow Publisher` mostra `Review Status: Approved`, ma non mostra la scheda APIs and Services. La documentazione Indeed distingue l'approvazione/credenziali dell'app dal provisioning dei singoli servizi. Acquisire schermata della scheda APIs and Services e verificare esplicitamente `job-retrieval-service` o un'API di ricerca/lettura annunci equivalente.

## JN-017 — Deduplicazione cross-provider con URL differenti
Priorità: alta. Stato: correzione implementata nella patch 5.0.16; installazione live pendente.

La patch mantiene URL normalizzato come chiave primaria e aggiunge un fingerprint titolo/azienda/località con controllo conservativo su descrizione/data. Due fonti possono essere unite solo se la descrizione è identica o sufficientemente sovrapposta; se manca una descrizione è richiesta la stessa data. Non vengono fuse tramite fingerprint due offerte dello stesso provider. I link originali delle fonti vengono conservati. Test fixture superati; serve collaudo live dopo l'installazione.

## JN-018 — Metriche duplicati e messaggio quota aggregatore
Priorità: media. Stato: correzione implementata nella patch 5.0.16; installazione live pendente.

La patch distingue `raw_count`, `valid_count`, `invalid_count`, `unique_count` e `duplicates_removed`, con invarianti verificate tramite fixture. Il messaggio per il limite di richieste non attribuisce più il blocco al limite giornaliero. Serve confermare il comportamento live dopo l'installazione.


## JN-019 — RSS/XML feeds e pagine preset
Priorità: media-alta. Stato: valutazione documentale completata; nessun feed attivato.

- Careerjet Publisher dichiara XML Feeds for Jobs; servono condizioni specifiche per Job Now e autorizzazione alla pubblicazione/cache. I termini Job Search API gratuita vietano la creazione di un database/search index o servizio indipendente con i dati e non consentono di conservare link/dati; chiarire anche la conformità dell'integrazione corrente.
- Remote OK fornisce RSS/JSON pubblici e consente aggregazione pubblica con credito e link a ogni annuncio originale: candidato per pilot.
- Monster: nessun RSS outbound pubblico verificato; termini restrittivi, serve licenza.
- CareerBuilder Jobfeed: uso interno dichiarato; non pubblicare senza licenza aggiuntiva.
- Arbeitnow: API JSON, non RSS; chiarire i diritti di visualizzazione pubblica/commerciale.

Architettura proposta: feed registry con status autorizzativo, fetcher server-side sicuro, parser RSS/Atom/XML, normalizer e deduplicator comuni, cache/expiry per fonte e preset registry SEO. Nessun feed pending deve essere attivato.

Dettagli: `docs/11-RSS-FEEDS-AND-PRESET-PAGES.md`.


## JN-020 — Versione discreta nel footer
Priorità: bassa. Stato: implementata nel pacchetto frontend 5.0.17; installazione live pendente.

La 5.0.17 aggiunge Job Now v5.0.17 nella riga inferiore del footer, accanto al copyright, in testo secondario di circa 11 px. La versione è definita una sola volta in JN_VERSION e riutilizzata per cache-busting CSS/JS. Verificare la dicitura dopo l'installazione. Dettaglio: docs/13-UI-RELEASE-5.0.17.md.

## JN-021 — Blocco quota pubblico dopo 5.0.16
Priorità: bloccante. Stato: riprodotto nel QA browser pubblico del 13/12/2026.

La pagina risultati Milano mostra il messaggio di limite richieste per tutte le fonti pubbliche; CareerJet, Jooble e Adzuna risultano non disponibili e non vengono restituiti annunci. Il test pubblico non identifica da solo se siano saturi daily_limit, total_limit o contatori persistenti, né esclude una differenza tra runtime/config installati e baseline attesa. Richiedere e confrontare copie live di runtime.php, aggregate.php, config.php con soli segreti oscurati e quota-state.php con i soli contatori. Non azzerare contatori né disattivare limiti totali o pacing alla cieca.

Dettaglio: docs/12-QA-LIVE-5.0.16.md.

  
## JN-022 — Pulizia card, breadcrumb e heading rail
Priorità: media. Stato: implementata nel pacchetto frontend 5.0.17; installazione e QA live pendenti.

- Rimuovere i link correlati «Offerte simili per…» e «Altre offerte a…» dalle card e la classe jn5-job-card-links.
- Conservare l'espansione delle descrizioni lunghe con wrapper jn5-job-description-more.
- CTA primaria jn5-job-open: «Vai all'offerta di lavoro», mantenendo URL originale e apertura in nuova scheda.
- Uniformare jn5-saved-rail-heading a jn5-alert-rail-heading.
- Spostare jn5-location-hierarchy dalla sidebar alla colonna centrale come breadcrumb semantica.
- QA locale superato. QA live delle card non eseguibile mentre la ricerca è bloccata dalla quota per tutte le fonti.

Dettaglio: docs/13-UI-RELEASE-5.0.17.md.
