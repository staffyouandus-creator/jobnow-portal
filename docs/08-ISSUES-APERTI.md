# 08 — Registro problemi aperti

## JN-001 — Link footer "Cerca lavoro" non cliccabili
Priorità: chiusa. Stato: risolto nella release 5.0.21; l'utente conferma che ora tutte e quattro le directory si aprono correttamente.

Il 13/12/2026 un browser automatizzato ha cliccato correttamente tutti e quattro i link:
- Ricerche frequenti → /ricerche-frequenti/
- Offerte per parola chiave → /parole-chiave/
- Offerte per luogo → /localita/
- Offerte per azienda → /aziende/

La causa individuata era un listener delegato in `assets/js/app.js` che intercettava indiscriminatamente i link del footer e chiamava `preventDefault()` quando era disponibile il plugin `scrollTo`. La 5.0.21 introduce una correzione mirata alla navigazione; l'utente conferma che ora funziona. Il test browser indipendente post-installazione non è stato ripetuto.

## JN-002 — Filtro distanza
Priorità: chiusa sul piano funzionale utente. Stato: filtro introdotto nella 5.0.18 e mantenuto nella 5.0.21; l'utente conferma che tutto funziona correttamente.

La 5.0.18 usa un dataset di 7.893 coordinate comunali indicative, risolve l'origine dalla località cercata o dal GPS esplicito e calcola Haversine per 4/8/16/26/40/80 km. Le località non risolvibili o ambigue sono escluse e conteggiate. La distanza è in linea d'aria e non corrisponde alla distanza stradale o all'indirizzo esatto dell'annuncio. Il Job Alert email viene bloccato lato UI se un raggio è attivo, perché il backend non supporta ancora il criterio. QA locale PASS; l'utente conferma il corretto funzionamento in produzione dopo la release 5.0.21. Resta come limite intrinseco la precisione comunale indicativa.

## JN-003 — Indeed API e accesso Partner Console
Priorità: alta. Stato: bloccato dall'accesso alla Partner Console per l'account corrente.

L'app `JobNow Publisher` mostra Review Status Approved nella schermata Credentials, ma la successiva home `console.indeed.com/integrations/home` mostra «Console is only available for approved partners». La stessa schermata dice che, se l'azienda è già approvata, il company lead deve accedere e richiedere l'aggiunta dell'utente come nuovo utente. Finché questo passaggio non è completato, non è possibile verificare `job-retrieval-service` nella scheda APIs and Services. Non sviluppare/attivare l'adapter finché i permessi di lettura annunci non sono provati.

## JN-004 — Altre fonti e ATS board-based
Priorità: media. Stato: registro iniziale endpoint verificati; nessun board ATS attivo in produzione.

Registro creato per Datadog/Airbnb (Greenhouse), Sysdig (Lever) ed Everience (SmartRecruiters). I conteggi sono snapshot 13/12/2026. Per Greenhouse e SmartRecruiters la redistribuzione da parte di un aggregatore terzo richiede ancora verifica dei termini. Dettagli: `docs/18-ATS-BOARD-REGISTRY.md`.

## JN-005 — Caricamento progressivo 20 annunci
Priorità: chiusa sul piano funzionale utente. Stato: implementato nella 5.0.19 e incluso nella baseline 5.0.21; installazione e funzionamento confermati dall'utente.

La patch mostra 20 annunci iniziali e usa il pulsante «Carica altri 20 annunci», senza scroll infinito. Prima rivela il buffer già ricevuto, evitando richieste aggiuntive ai provider; soltanto dopo l'esaurimento del buffer richiede la pagina successiva. Deduplicazione e ordinamento globale per data precedono la paginazione visuale. Il conteggio distingue annunci visualizzati e caricati finora. QA locale PASS; l'utente conferma che ora funziona correttamente su AlterVista. Dettaglio: docs/15-PROGRESSIVE-RESULTS-5.0.19.md.

## JN-006 — QA live 5.0.16 e release frontend successive
Priorità: media. Stato: backend 5.0.16 e frontend 5.0.21 installati secondo conferma utente; l'utente riferisce che tutto funziona correttamente. Il precedente errore quota resta un evento storico con causa radice non isolata. Retest browser indipendente di quote, provider, deduplicazione e responsive ancora da pianificare.

## JN-007 — Quote locali e runtime aggregatore
Priorità: alta. Stato: verifica end-to-end ancora da completare.

La baseline documentata 5.0.14 disattiva il limite giornaliero locale e conserva il limite totale e il pacing. La 5.0.16 è installata; l'utente riferisce che sembra funzionare correttamente. Un precedente test browser aveva restituito errore quota su tutte le fonti, ma non è stato riferito nuovamente dopo l'installazione della 5.0.17. Causa radice non isolata: se il problema ricompare, distinguere limite giornaliero, totale, contatori persistenti e runtime effettivo prima di intervenire. Il runtime standalone caricato separatamente è più vecchio e ha logica diversa: non usarlo come base.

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
Priorità: alta. Stato: patch 5.0.16 installata secondo l'utente; funzionamento apparentemente corretto riferito dall'utente. Retest indipendente ancora pendente.

La patch mantiene URL normalizzato come chiave primaria e aggiunge un fingerprint titolo/azienda/località con controllo conservativo su descrizione/data. Due fonti possono essere unite solo se la descrizione è identica o sufficientemente sovrapposta; se manca una descrizione è richiesta la stessa data. Non vengono fuse tramite fingerprint due offerte dello stesso provider. I link originali delle fonti vengono conservati. Test fixture superati; serve collaudo live dopo l'installazione.

## JN-018 — Metriche duplicati e messaggio quota aggregatore
Priorità: media. Stato: patch 5.0.16 installata secondo l'utente; funzionamento apparentemente corretto riferito dall'utente. Retest indipendente ancora pendente.

La patch distingue `raw_count`, `valid_count`, `invalid_count`, `unique_count` e `duplicates_removed`, con invarianti verificate tramite fixture. Il messaggio per il limite di richieste non attribuisce più il blocco al limite giornaliero. Serve confermare il comportamento live dopo l'installazione.


## JN-019 — RSS/XML feeds e pagine preset
Priorità: media-alta. Stato: valutazione aggiornata; pilot Jobicy JSON preparato nel backend 5.0.17, installazione live pendente.

- Careerjet Publisher dichiara XML Feeds for Jobs; servono condizioni specifiche per Job Now e autorizzazione alla pubblicazione/cache. I termini Job Search API gratuita vietano la creazione di un database/search index o servizio indipendente con i dati e non consentono di conservare link/dati; chiarire anche la conformità dell'integrazione corrente.
- Remote OK: RSS endpoint HTTP 410 nel probe del 13/12/2026; JSON attivo ma 0 località italiane nei primi 100 record. Non promosso a pilot.
- Monster: nessun RSS outbound pubblico verificato; termini restrittivi, serve licenza.
- CareerBuilder Jobfeed: uso interno dichiarato; non pubblicare senza licenza aggiuntiva.
- Arbeitnow: API JSON, non RSS; chiarire i diritti di visualizzazione pubblica/commerciale.

Jobicy: API JSON pubblica con condizioni esplicite per aggregatori, attribuzione e link-back; backend 5.0.17 preparato con cache 1h e pacing 1 req/sec. Il pilot usa l'aggregatore esistente, non il parser RSS. Il parser generico RSS/Atom/XML e il preset registry SEO restano da sviluppare. Nessuna fonte pending deve essere attivata.

Dettagli: `docs/11-RSS-FEEDS-AND-PRESET-PAGES.md`.


## JN-020 — Versione discreta nel footer
Priorità: chiusa. Stato: implementata e mantenuta nelle release successive; 5.0.21 installata secondo conferma utente.

La 5.0.17 aggiunge Job Now v5.0.17 nella riga inferiore del footer, accanto al copyright, in testo secondario di circa 11 px. La versione è definita una sola volta in JN_VERSION e riutilizzata per cache-busting CSS/JS. L'utente conferma che ora tutto funziona correttamente. Dettaglio: docs/13-UI-RELEASE-5.0.17.md.

## JN-021 — Blocco quota pubblico dopo 5.0.16
Priorità: media. Stato: evento storico del QA browser del 13/12/2026; dopo l'installazione della 5.0.21 l'utente riferisce che tutto funziona correttamente. Causa radice del precedente errore non isolata; mantenere il dettaglio per diagnosi nel caso ricompaia.

Il test storico mostrava CareerJet, Jooble e Adzuna non disponibili e nessun annuncio. Se il problema ricompare, confrontare runtime.php, aggregate.php, config.php (segreti oscurati) e quota-state.php (soli contatori). Non azzerare contatori né disattivare limiti totali o pacing alla cieca.

Dettaglio: docs/12-QA-LIVE-5.0.16.md.

  
## JN-022 — Pulizia card, breadcrumb e heading rail
Priorità: chiusa sul piano funzionale utente. Stato: inclusa nella 5.0.17 e mantenuta nella baseline 5.0.21; l'utente conferma che tutto funziona correttamente.

- Rimuovere i link correlati «Offerte simili per…» e «Altre offerte a…» dalle card e la classe jn5-job-card-links.
- Conservare l'espansione delle descrizioni lunghe con wrapper jn5-job-description-more.
- CTA primaria jn5-job-open: «Vai all'offerta di lavoro», mantenendo URL originale e apertura in nuova scheda.
- Uniformare jn5-saved-rail-heading a jn5-alert-rail-heading.
- Spostare jn5-location-hierarchy dalla sidebar alla colonna centrale come breadcrumb semantica.
- QA locale superato. L'utente conferma il corretto funzionamento della baseline 5.0.21.

Dettaglio: docs/13-UI-RELEASE-5.0.17.md.


## Aggiornamento 13/12/2026
L'utente riferisce che backend 5.0.16 e frontend 5.0.18 sono installate e sembrano funzionare correttamente. Il precedente errore quota resta storico e non viene dichiarato risolto da un test indipendente; non è stata individuata la causa radice.


## JN-023 — Job Alert e filtro a raggio
Priorità: media. Stato: limitazione esplicita nella 5.0.18.

Il filtro a raggio è client-side e non è incluso nel contratto del Job Alert email. La UI impedisce l'invio dell'alert quando è attivo un raggio, spiegando che il backend non applica quel criterio. Per supportare alert a raggio servirà un'evoluzione separata del contratto backend e dei worker, con consenso esplicito e test end-to-end.

## JN-024 — Precisione delle coordinate annunci
Priorità: media. Stato: limitazione nota del filtro geografico 5.0.18.

La distanza viene calcolata tra coordinate comunali indicative, non coordinate esatte del luogo di lavoro. Annunci localizzati solo a livello comunale possono essere classificati con una stima. Per una precisione maggiore occorre usare coordinate specifiche fornite dai provider o un geocoder autorizzato, con licenze, caching e limiti verificati. Non usare scraping o geocoding massivo non autorizzato.


## JN-025 — Iubenda e icone metadati
Priorità: chiusa. Stato: integrazione aggiornata nella sequenza 5.0.20–5.0.21; l'utente conferma che ora tutto funziona correttamente.

- Privacy Policy e Cookie Policy usano il nuovo identificativo Iubenda `67725681`.
- Loader `iubenda.js` condiviso e inserito una sola volta.
- Nuove icone SVG gialle per data di pubblicazione e compenso/RAL, fornite dall'utente.
- Le icone sono asset versionati distinti per evitare riuso della cache delle vecchie icone.

## Aggiornamento baseline — 13 dicembre 2026
L'utente conferma che la 5.0.21 è installata e che ora tutto funziona correttamente. I problemi footer, Iubenda e icone metadati sono chiusi sul piano funzionale utente. Non si dichiara un retest browser autonomo post-installazione.


## JN-026 — Placeholder non risolti nelle descrizioni e icona tipologia contratto
Priorità: media. Stato: correzione inclusa nella 5.0.22; installazione live pendente.

- Il frontend elimina token come `$[dsDettaglio]`, `$[TitleCorpo]` e varianti comuni `{{campo}}` / `[[campo]]` da descrizioni ricevute dai provider.
- La pulizia è applicata all'ingresso nel buffer, durante merge duplicati, al salvataggio locale e al rendering.
- Se la descrizione resta vuota dopo la pulizia, il paragrafo viene omesso; non viene inventato un testo sostitutivo.
- Il metadato `job.contract` usa l'asset esistente `assets/img/ico/jn-time.svg`.
- Rimossa la dicitura «Aggiornato:» dal testo della data, anche durante il refresh dei tempi relativi.
- Le icone di data e compenso/RAL restano invariate.
- QA locale PASS; installazione e QA live restano pendenti.


## JN-027 — Pilot Jobicy backend 5.0.17
Priorità: alta. Stato: patch preparata e QA locale superato; installazione su AlterVista pendente.

- Jobicy API JSON `geo=italy`, massimo 100 record per query, tag keyword, link/attribuzione Jobicy.
- Cache privata TTL 1h con scrittura atomica e pacing 1 req/sec.
- Normalizzazione contratto, salario, data, azienda e località remota.
- 30 test deterministici PASS; regressione CareerJet/Jooble/Adzuna PASS.
- Il cursore opaco oltre i primi 100 record non è ancora implementato.

Dettagli: `docs/19-BACKEND-5.0.17-JOBICY.md`.

## JN-028 — Nuova icona azienda nei metadati
Priorità: bassa-media. Stato: SVG ricevuto, validato come XML e versionato in [assets/pending/jn-company-v5.0.23.svg](../assets/pending/jn-company-v5.0.23.svg); accodato alla prossima release frontend (target 5.0.23).

L'asset `factory.svg` è 18×18 px, colore originale `#74737E`, SHA-256 `f1ec5eaa872a032100b2cc7c8ae4c310744c757bec126aa4664d77a5bbc398e8`. Va inserito accanto al nome azienda nelle card, mantenendo allineamento e dimensioni coerenti. Non modificare la 5.0.22 già preparata; includere nella prossima release frontend dopo il suo collaudo.

## JN-029 — Regressione quote locali e pertinenza Jobicy — backend 5.0.18

Priorità: alta. Stato: correzione preparata, QA locale superato; installazione e QA live pendenti.

L'audit dei sorgenti backend 5.0.17 ha rilevato che `jn_reserve()` considerava `daily_limit <= 0` una condizione di blocco. Questo contraddiceva la decisione precedente: zero deve disattivare soltanto il tetto giornaliero locale. Inoltre i contatori persistenti forniti superavano i vecchi limiti totali locali (CareerJet 446/250, Jooble 507/500, Adzuna 255/250).

La 5.0.18 applica una policy locale effettiva di 1.000 chiamate totali per ciascuno dei tre provider, nessun tetto giornaliero locale e pacing 3 secondi. I contatori non vengono azzerati e le quote/risposte dei provider esterni non vengono aggirate. Il runtime applica la policy senza sostituire config.php.

La 5.0.18 corregge anche la pertinenza Jobicy: esclusa dalle ricerche con città fisica; inclusa quando la query richiede esplicitamente remoto, non specifica una località o cerca in tutta Italia.

43 test deterministici PASS; nessuna chiamata API reale e nessun deploy eseguiti. Non dichiarare risolto live finché non viene installata e verificata su AlterVista.

Dettaglio: docs/20-BACKEND-5.0.18-API-RECOVERY.md.

## JN-030 — Jobicy 0 risultati nella ricerca «Lavoro remoto»

Priorità: alta. Stato: causa applicativa individuata; hotfix 5.0.18.1 preparato, installazione live pendente.

Gli screenshot del 13/12 mostrano Jobicy presente nella toolbar della ricerca «Lavoro remoto» ma con 0 annunci. L'audit del backend 5.0.18 ha rilevato che il termine sintetico «Lavoro remoto» veniva inviato anche come parametro API `tag`, che Jobicy usa come filtro full-text. Il parametro restringeva quindi inutilmente il feed.

La 5.0.18.1 omette il tag per le sole etichette sintetiche remote e conserva keyword reali in query miste. QA 49 test PASS. Non dichiarare risolto live finché non viene installato e verificato su AlterVista.

Riferimento: `docs/21-BACKEND-5.0.18.1-JOBICY-REMOTE-QUERY.md`.

## JN-031 — Risposta Jobicy vuota persistita nella cache

Priorità: alta. Stato: correzione preparata in backend 5.0.18.2; installazione e QA live pendenti.

La pagina pubblica «Lavoro remoto» mostrava Jobicy 0 mentre «Field account» mostrava 19. Il runtime 5.0.18.1 omette il tag sintetico, ma l'aggregatore mantiene la chiave cache precedente e memorizza anche risposte valide vuote. È quindi possibile che una risposta vuota generata dal vecchio filtro sia riutilizzata per un'ora. Il comportamento è riprodotto con fixture, ma la cache live non è stata ispezionata; causa altamente probabile, non ancora confermata sul file server.

La 5.0.18.2 cambia namespace in `jobicy-cache-v2` e include cumulativamente il runtime 5.0.18.1. Non cancella la cache e non modifica quote, contatori o configurazione privata. QA 55 test PASS.

Jobicy è già una fonte di remote listings; `jobGeo` è area geografica di eleggibilità, non una modalità presenza/remote. Conservare tutte le località remote e visualizzarle correttamente.

Riferimento: `docs/22-BACKEND-5.0.18.2-JOBICY-CACHE.md`.

## Regola di rilascio — un solo pacchetto full-site

L'utente ha disposto che non vengano più separate release backend e frontend. Tutti gli issue e i fix pronti confluiscono in un'unica versione pubblica del sito, con un unico release kit, manifest, QA, istruzioni e rollback coordinato.

I pacchetti backend 5.0.18, 5.0.18.1 e 5.0.18.2 già preparati non devono essere installati singolarmente: i loro interventi sono work package interni da integrare nella prossima release **Job Now 5.0.23**.

La 5.0.23 deve comprendere anche le modifiche frontend approvate e pendenti (inclusa l'icona azienda). La release resta non installabile finché il QA full-site non è superato.

## JN-031 — Jobicy zero risultati per «Lavoro remoto» — diagnosi confermata

Priorità: chiusa sul piano funzionale utente. Stato: fix integrato nella 5.0.23 installata e riferita come funzionante; screenshot live mostra 100 annunci Jobicy per «Lavoro remoto». Monitorare eventuali regressioni.

Screenshot utente del 13/12 ore 14:52: CareerJet 20, Jooble 20, Adzuna 20, Jobicy 0.

Prova API:
- `count=100&geo=italy`: HTTP 200 e 100 annunci;
- `count=100&geo=italy&tag=lavoro%20remoto`: HTTP 200 e 0 annunci.

Il runtime backend 5.0.17 fornito dall'utente genera il secondo URL. Il runtime candidato 5.0.18.2 omette il tag sintetico remoto e genera il primo URL. La cache namespace v2 evita il riuso della precedente risposta vuota.

QA locale 5.0.18.2 rieseguito: 55/55 PASS e PHP lint PASS. Nessun deploy della patch o della 5.0.23 eseguito.

Azione: installare il solo kit full-site 5.0.23 dopo backup ROOT e file privati, quindi collaudare il conteggio Jobicy e le ricerche remote/keyword. La release contiene il fix backend, il frontend 5.0.22 cumulativo aggiornato a 5.0.23, la nuova icona azienda e rollback coordinato. Nessun deploy è stato eseguito.

Il candidato 5.0.23 e il relativo QA sono descritti in docs/25-RELEASE-5.0.23.md.

**Evidenza live aggiornata (13/12/2026 ore 15:22):** screenshot utente della pagina «Lavoro remoto» con Jobicy 100 annunci, CareerJet/Jooble/Adzuna 20 ciascuno, 160 caricati complessivamente e prima scheda Jobicy «Da remoto · Europa». Il comportamento Jobicy remoto è quindi verificato sulla pagina live. La versione pubblicata non è leggibile nello screenshot; controllare footer/metadati prima di dichiarare installata la 5.0.23.

## JN-032 — Lever ATS pilot Sysdig — candidato 5.0.24
Priorità: media. Stato: adapter implementato, QA locale superato e risultato end-to-end confermato sul portale live il 14/12/2026. La versione nel footer resta da verificare.

Il board pubblico Sysdig è stato verificato live: endpoint Lever HTTP 200, 37 posting, 6 con località esplicita «Flexible - Italy», 33 con workplaceType remote nel totale globale. La documentazione ufficiale Lever dichiara che i posting pubblicati sono pubblicamente visibili e possono essere raccolti da terze parti. La 5.0.24 abilita soltanto il site `sysdig`, filtra localmente keyword/località, mantiene solo annunci Italy-eligible, conserva hostedUrl e usa cache privata TTL 3600. Guardrail locali: daily_limit=0, total_limit=1000, min_interval=3 secondi.

QA locale: 22 test Lever PASS, 55 test regressione backend PASS, 7 test frontend PASS, PHP lint 3/3 e Node syntax PASS. QA live 14/12: ricerca «Senior Software Engineer» mostra 2 annunci Lever su 90 caricati. Il probe API Sysdig conferma esattamente due posting Italy-eligible con tale titolo: «Senior Software Engineer (Monitor Ingestion team)» e «Senior Software Engineer (Platform team)», entrambi remote in Flexible - Italy. Conteggio portale/API coerente. Il preset «Lavoro remoto» è stato poi verificato live: screenshot UI Lever 6 (166 caricati complessivi); probe API Sysdig HTTP 200, 37 posting totali, esattamente 6 Italy-eligible e tutti e sei `workplaceType=remote`. Il conteggio UI coincide. Il probe completo del board (37 posting) mostra 6 Flexible - Italy e 31 con località non italiana, inclusi 27 remote; il portale mostra Lever 6. Il filtro geografico risulta quindi coerente con l'esclusione dei posting non italiani. Restano da verificare footer/versione, isolamento errori e coerenza cache/contatori. Dettaglio: docs/26-RELEASE-5.0.24-LEVER-PILOT.md.

## JN-013 — Release unificata 5.0.25 non ancora installata

Priorità: alta. Stato: patch-root, rollback, manifest/checksum e QA locale completati; attende backup e installazione AlterVista.

La candidata parte dai sorgenti 5.0.24 caricati dall'utente. Comprende cursor pagination Jobicy fino a 500 annunci (cache risultati 1h, cursore 24h), Lever Sysdig+WorkWave con allowlist e isolamento errori, RSS Jobicy per le directory, indice privato titoli/località fisiche e aggiornamento della costante JN_VERSION. Sono inclusi sette file di patch e cinque file di rollback. Non modificare config, credenziali, quota-state, database, Cron o worker.

QA locale: 42/42 test, PHP lint 6/6, rendering directory 4/4, ZIP integrity PASS. Il container non dispone di cURL/DNS esterno: fetch RSS/cURL live e collaudo end-to-end devono essere completati su AlterVista. Non dichiarare 5.0.25 installata.

## JN-014 — RSS e directory dinamiche
Priorità: media. Stato: implementato nel candidato 5.0.25; live QA pendente.

Jobicy è la sola fonte RSS attivata. Il parser usa allowlist HTTPS jobicy.com/jobs/, rifiuta DTD/ENTITY, aggiorna al massimo ogni ora e mantiene l'ultima cache valida se il fetch fallisce. Per le directory conserva soltanto titoli, aziende, date e categorie; il link viene validato ma non persistito. Non vengono memorizzati descrizioni, URL, query utente o aree remote come località fisiche.

Le quattro directory sono arricchite dinamicamente: Ricerche frequenti usa una selezione editoriale dai titoli, Parole chiave usa titoli e categorie, Località solo sedi fisiche osservate, Aziende il catalogo esistente più aziende Jobicy non duplicate. QA locale incluso nel candidato 5.0.25: 42/42 test, PHP lint 6/6, rendering directory 4/4. Fetch RSS live su AlterVista ancora pendente.
