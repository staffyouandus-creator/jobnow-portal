# 06 — Roadmap

Aggiornata al 14 dicembre 2026 dopo la conferma live della 5.0.24 e la preparazione/QA locale del candidato unificato 5.0.25. Gli stati indicano ciò che è verificato; le percentuali qualitative non vengono usate come misura di completamento.

## P0 — Stabilità e consolidamento
- [x] Aggregazione di CareerJet, Jooble e Adzuna (funzionamento osservato).
- [x] Normalizzazione e deduplicazione URL.
- [x] Baseline 5.0.14 confermata osservata in produzione.
- [x] Installazione frontend cumulativa 5.0.17 confermata dall'utente; release successive 5.0.18–5.0.21 installate e confermate funzionanti dall'utente.
- [x] Recuperare e revisionare il file originale `api/jn-private/aggregate.php`.
- [x] Eseguire lint PHP e test deterministici dell'orchestrazione con fixture.
- [x] Preparare hotfix 5.0.16 per deduplicazione cross-provider conservativa e metriche raw/valid/invalid/unique/duplicate.
- [x] Preparare correzione del messaggio quota incoerente con il runtime 5.0.14.
- [x] Installazione backend 5.0.16 confermata dall'utente.
- [x] L'utente riferisce che il backend 5.0.16 sembra funzionare correttamente; il precedente errore quota non è stato riferito nelle verifiche successive. Causa radice non isolata.
- [ ] Retest indipendente dei limiti locali, totali e dei contatori persistenti per provider; mantenere il precedente errore quota nel registro storico.
- [ ] QA live su errori provider, timeout e rate limit.
- [ ] Audit sicurezza credenziali e rotazione chiavi esposte.
- [ ] Collaudo mobile/tablet.

## P1 — Pagina risultati
- [x] Form ricerca sopra il riepilogo.
- [x] Rimozione selettore ordinamento manuale.
- [x] Ordinamento automatico data decrescente.
- [x] Provider status compatto.
- [x] Toolbar Distanza/Data/Fonte nel pacchetto 5.0.14.
- [x] Job Alert in riga toolbar nel pacchetto 5.0.13/5.0.14.
- [x] Preparare la 5.0.17 cumulativa con conteggio provider e multi-select 5.0.15.
- [x] Conferma utente: installazione 5.0.17 e funzionamento apparentemente corretto.
- [x] L'utente conferma che la 5.0.21 funziona correttamente, incluse le modifiche UI cumulative.
- [ ] Retest indipendente responsive desktop/mobile di conteggio provider, multi-select, card/CTA e breadcrumb.
- [x] Implementare filtro distanza Haversine nella 5.0.18 con coordinate comunali indicative, origine da comune o GPS esplicito e raggi 4/8/16/26/40/80 km.
- [x] Installazione 5.0.18 confermata dall'utente; riferisce che il filtro geografico sembra funzionare correttamente.
- [x] L'utente conferma che il filtro geografico continua a funzionare correttamente nella baseline 5.0.21.
- [ ] Retest indipendente live: casi Milano/Sesto San Giovanni/Monza/Bergamo, località non riconosciute, desktop e smartphone.
- [x] Escludere e conteggiare località non riconosciute o ambigue; disambiguare tramite provincia/regione quando disponibili.
- [ ] Migliorare copertura con coordinate specifiche dell'annuncio quando i provider le rendono disponibili.
- [x] Implementare nella 5.0.19 il caricamento progressivo manuale di 20 annunci per clic, prima fase client-side sul buffer aggregato.
- [x] Caricamento progressivo 5.0.19 incluso cumulativamente nella 5.0.21; installazione e funzionamento confermati dall'utente.
- [ ] Paginazione server-side efficiente, se necessaria.
- [ ] Completare test accessibilità e responsive.

## P2 — Footer, navigazione e directory
- [x] Individuare e correggere il listener delegato che intercettava i link del footer e chiamava `preventDefault()`.
- [x] Correggere la navigazione delle quattro directory nella 5.0.21; l'utente conferma che ora funziona.
- [x] Aggiornare Privacy Policy e Cookie Policy Iubenda all'identificativo 67725681, con loader condiviso singolo.
- [x] Versione discreta nel footer alimentata da JN_VERSION; installazione 5.0.21 confermata.
- [x] Aggiornare icone metadati data e compenso/RAL con SVG gialli forniti dall'utente.
- [ ] QA indipendente responsive del footer a quattro colonne e verifica accessibilità.

## P3 — Ecosistema fonti lavoro
- [x] Recuperare e sottoporre ad audit l'orchestratore aggregato.
- [ ] Sbloccare l'accesso alla Partner Console Indeed: la schermata attuale dice «Console is only available for approved partners» e indica che il company lead deve richiedere l'aggiunta dell'utente. Solo dopo verificare `job-retrieval-service` o API di lettura equivalente.
- [ ] Implementare adapter Indeed con OAuth server-side, token cache e GraphQL, inizialmente disabilitato e solo dopo conferma del permesso.
- [ ] Aggiungere fixture e test di normalizzazione/errore/paginazione per Indeed.
- [x] Costruire il registro iniziale di board ATS con endpoint pubblici verificati: Datadog/Airbnb (Greenhouse), Sysdig (Lever), Everience (SmartRecruiters). Nessun board ancora attivato in produzione; diritti di redistribuzione da verificare per provider.
- [ ] Implementare Greenhouse Job Board API per board token aziendali verificati, dopo conferma diritti di redistribuzione.
- [x] Implementare il pilot Lever Postings API per Sysdig con allowlist, filtro Italy-only, cache e link originale nella 5.0.24; installazione e filtro remoto Italia confermati live il 14/12.\n- [x] Verificare WorkWave: API Lever HTTP 200, 16 posting totali, 2 Italia (entrambi remote); aggiunto all'allowlist del candidato 5.0.25.\n- [x] Isolare gli errori per board Lever: il fallimento WorkWave non blocca Sysdig né gli altri provider; test deterministici PASS.
- [ ] Implementare SmartRecruiters Posting API per company identifier verificati, solo annunci pubblici e dopo conferma diritti di redistribuzione.
- [x] Verificare Remote OK: RSS endpoint 410 e JSON attivo ma 0 località italiane nei primi 100 record; non promosso a pilot.
- [x] Verificare Jobicy API pubblica e preparare il pilot backend 5.0.17 con attribuzione, cache 1h e pacing 1 req/sec; installazione confermata dall'utente.
- [x] Verificare il feed RSS ufficiale Jobicy `jobs/feed?geo=italy`; parser, attribuzione e refresh massimo orario implementati nel candidato 5.0.25.\n- [ ] Valutare CareerJet XML Publisher, Arbeitnow e altri feed soltanto dopo conferma scritta di riutilizzo pubblico/commerciale.
- [ ] Implementare provider registry/capabilities senza cambiare il contratto dei provider esistenti.
- [x] Preparare deduplicazione cross-provider conservativa in 5.0.16.
- [ ] Verificare live la deduplicazione dopo aver ripristinato il funzionamento delle fonti.
- [ ] Test di resilienza: una fonte/board guasta non deve impedire risultati delle altre.
- [ ] Monster: verificare eventuale accordo dati in uscita per job board terzi.
- [ ] LinkedIn: nessuno scraping o adapter ordinario; rivalutare solo con autorizzazione scritta specifica.
- [x] Esclusa InfoJobs Italia come fonte attiva: servizio chiuso il 31/12/2025.
- [ ] Glassdoor: non usare endpoint legacy o scraping; rivalutare solo con feed/licenza autorizzata.

## P4 — Notifiche e funzioni avanzate
- [ ] Verifica end-to-end Job Alert email e worker.
- [ ] Web Push: progettazione, consenso, sottoscrizioni e revoca.
- [ ] Eventuale area personale e sincronizzazione annunci salvati, previa decisione prodotto.

## Ordine di esecuzione consigliato
1. [x] Installare e collaudare la release unificata 5.0.23: l'utente conferma che sembra funzionare.
2. [x] Correggere e verificare Jobicy nella ricerca remota: screenshot live con 100 annunci Jobicy.
3. [ ] Completare QA live di icona azienda, metadati, footer 5.0.23, directory, saved jobs e responsive.
4. [x] Preparare il pilot Lever/Sysdig nel candidato unificato 5.0.24; [ ] installazione e QA live su AlterVista.
5. [ ] Sbloccare Indeed Partner Console tramite company lead e verificare `job-retrieval-service`.
6. [ ] Espandere ATS solo dopo revisione diritti: Greenhouse/SmartRecruiters ancora sospesi; valutare altri board Lever verificati.
7. [ ] Implementare cursor pagination Jobicy oltre i primi 100 annunci e valutare landing preset editoriale «Lavoro da remoto».
8. [ ] Misurare qualità, copertura, duplicati, freschezza e latenza; completare QA responsive e resilienza.


## P3.1 — Feed RSS/XML e pagine preset
- [x] Verificare le fonti pubbliche e le condizioni documentate di Careerjet, Monster, CareerBuilder, Remote OK e Arbeitnow.
- [ ] Ottenere da Careerjet conferma scritta su XML Publisher Feed, storage, attribution, aggregazione multi-provider e pagine preset.
- [ ] Verificare la conformità dell'attuale Job Search API Careerjet rispetto al modello multi-provider di Job Now.
- [ ] Ottenere da Monster/CareerBuilder un accordo per feed outbound e pubblicazione pubblica, se disponibile.
- [ ] Chiarire i diritti API di Arbeitnow.
- [ ] Implementare Feed Adapter Registry e parser RSS/Atom/XML server-side per le fonti che autorizzano l'uso; il pilot Jobicy è JSON API e usa l'adapter aggregatore esistente.
- [x] Pilot Jobicy JSON API con attribution e link originale installato nella baseline 5.0.23; ricerca remota confermata funzionante dall'utente.
- [ ] Implementare preset registry e prima landing page "Lavoro da remoto".
- [ ] Aggiungere preset stage, full-time, categorie e località dopo QA qualità/SEO.

La roadmap dettagliata, inclusi i vincoli di sicurezza e caching, è in `docs/11-RSS-FEEDS-AND-PRESET-PAGES.md`.


## P0.1 — Diagnosi live 5.0.16
- [x] Installazione backend 5.0.16 confermata dall'utente.
- [x] Collaudo browser pubblico eseguito.
- [x] Conferma utente successiva: il backend 5.0.16 sembra funzionare correttamente.
- [ ] Retest browser indipendente dei risultati, provider e contatori dopo la conferma utente.
- [ ] Se il blocco quota ricompare, confrontare runtime/configurazione/contatori live prima di intervenire.

Il test del 13/12/2026 aveva rilevato un errore quota; successivamente l'utente ha riferito funzionamento apparentemente corretto. La causa radice del precedente evento non è stata isolata.

## Requisito UX/UI footer — completato nella 5.0.17
- [x] Aggiungere Job Now v5.0.17 in modo discreto nella riga copyright, alimentato da JN_VERSION.

  
## P1.1 — Release UI 5.0.17
- [x] Rimuovere i link correlati dalle card e aggiornare la CTA a «Vai all'offerta di lavoro».
- [x] Conservare il toggle di espansione delle descrizioni lunghe con wrapper dedicato.
- [x] Uniformare lo stile di jn5-saved-rail-heading a jn5-alert-rail-heading.
- [x] Spostare jn5-location-hierarchy nella colonna centrale come breadcrumb.
- [x] Aggiungere la versione footer da costante unica e riusarla per cache-busting CSS/JS.
- [x] QA locale e pacchetti rollback/manifest/checksum.
- [x] Installazione della patch 5.0.17 confermata dall'utente; riferisce che sembra funzionare.
- [ ] Completare retest indipendente desktop/mobile e delle card quando disponibile.

La 5.0.17 risulta installata secondo conferma dell'utente e sembra funzionare. Il precedente test browser con errore quota è storico; retest indipendente post-installazione non ancora eseguito. Dettaglio: docs/13-UI-RELEASE-5.0.17.md.


## Aggiornamento stato — 13 dicembre 2026
L'utente conferma che 5.0.16 backend e 5.0.17 frontend sono installate e sembrano funzionare correttamente. Il precedente blocco quota non è attualmente riportato dall'utente. Non considerare completato il retest indipendente desktop/mobile, né attribuire una causa radice al precedente errore quota.


## P1.2 — Filtro geografico 5.0.18
- [x] Dataset JSON compatto di 7.893 comuni con attribuzione e licenza documentate.
- [x] Risoluzione dell'origine dal comune della ricerca; fallback GPS su clic esplicito.
- [x] Haversine in linea d'aria per raggi 4/8/16/26/40/80 km.
- [x] Disambiguazione con provincia/regione e conteggio località non risolvibili.
- [x] Nessun invio delle coordinate GPS al server o ai provider.
- [x] Blocco esplicito del Job Alert email quando è attivo un raggio non supportato dal backend.
- [x] QA locale PHP/JS/CSS e test algoritmo.
- [x] Installazione su AlterVista confermata dall'utente; riferisce che sembra funzionare correttamente.
- [ ] QA live indipendente desktop/mobile e verifica dei casi geografici.

La 5.0.18 è installata e mantenuta nella baseline 5.0.21 secondo conferma dell'utente. La distanza è indicativa tra coordinate comunali, non distanza stradale né indirizzo esatto. Dettaglio: docs/14-GEO-DISTANCE-5.0.18.md.


## P1.3 — Caricamento progressivo 5.0.19
- [x] Prima visualizzazione limitata a 20 annunci.
- [x] Pulsante manuale «Carica altri 20 annunci»; rimosso il caricamento automatico via IntersectionObserver.
- [x] Utilizzo del buffer già caricato prima di richiedere nuove pagine ai provider.
- [x] Deduplicazione cross-page prima della paginazione visuale.
- [x] Ordinamento globale per data decrescente prima dello slice.
- [x] Conteggio distinto tra annunci visualizzati e caricati finora.
- [x] QA locale con fixture: 45 risultati iniziali, 5 duplicati + 30 nuovi nella pagina successiva, incremento massimo di 20 per clic.
- [x] Installazione e funzionamento del caricamento progressivo 5.0.19 confermati nella release cumulativa 5.0.21.

La patch 5.0.19 sostituisce soltanto `index.php`, `inc/jn-search-results-v5.php` e `assets/js/jn-aggregate-search.js`. Il backend e il contratto `page` esistente restano invariati. La vera paginazione server-side/cursor resta un'ottimizzazione futura, non necessaria per la prima fase.


## P1.4 — Consolidamento release frontend 5.0.21
- [x] Correggere il blocco della navigazione dei link directory nel footer causato dal listener delegato.
- [x] Aggiornare Privacy Policy e Cookie Policy Iubenda con ID 67725681 e loader condiviso.
- [x] Aggiornare le icone SVG di data pubblicazione e compenso/RAL usando gli asset forniti dall'utente.
- [x] Mantenere il versioning discreto nel footer.
- [x] QA locale, manifest, checksum e rollback.
- [x] Installazione su AlterVista e funzionamento confermati dall'utente.
- [ ] Completare retest indipendente responsive e accessibilità.


## P1.5 — Pulizia descrizioni e icona contratto 5.0.22
- [x] Recuperare la patch-root 5.0.21 e verificare la baseline dei file.
- [x] Rimuovere i placeholder template `$[campo]`, `{{campo}}`, `[[campo]]` all'ingresso e al rendering.
- [x] Gestire descrizioni composte soltanto da placeholder senza inventare un fallback.
- [x] Usare `assets/img/ico/jn-time.svg` per il metadato della tipologia contrattuale.
- [x] Preservare l'icona gialla della data e l'icona gialla del compenso/RAL.
- [x] Rimuovere il prefisso testuale «Aggiornato:» dai metadati della data, anche durante il refresh dei tempi relativi.
- [x] Aggiungere dimensionamento CSS e aggiornare JN_VERSION a 5.0.22.
- [x] QA locale, manifest, checksum e rollback 5.0.21.
- [x] 5.0.22 assorbita nella release full-site 5.0.23 e installata dall'utente; la pulizia descrizioni e le icone metadati restano nella baseline.

La baseline di produzione è ora la release unificata 5.0.23, installata e riferita come funzionante dall'utente.


## P3.2 — Registro ATS e pilot Jobicy (13 dicembre 2026)

- [x] Verificare endpoint Greenhouse Datadog e Airbnb: rispettivamente 405/2 e 179/3 annunci totali/Italia nel campione.
- [x] Verificare endpoint Lever Sysdig: 37 annunci totali, 6 località Italia nel campione.
- [x] Verificare endpoint SmartRecruiters Everience: 25 annunci pubblici con country=it e destination=PUBLIC.
- [x] Pubblicare il registro di ricerca senza credenziali: `data/ats-board-registry.json` e `docs/18-ATS-BOARD-REGISTRY.md`.
- [ ] Completare la revisione dei termini di redistribuzione Greenhouse e SmartRecruiters prima di attivare i board.
- [x] Implementare il primo fan-out ATS Lever/Sysdig con cache/refresh controllato e isolamento errori nel candidato 5.0.24; [ ] installazione e health check live.
- [x] Implementare il pilot Jobicy nel backend storico 5.0.17 e mantenerlo nella baseline full-site 5.0.23: API JSON geo=italy, tag keyword, normalizzazione, cache TTL 1h, pacing 1 req/sec, link/attribuzione.
- [x] QA locale Jobicy: 30 test deterministici PASS, regressione CareerJet/Jooble/Adzuna PASS.
- [x] Jobicy installato nella release full-site 5.0.23; screenshot live utente con 100 annunci per «Lavoro remoto».
- [ ] Implementare cursor pagination oltre i primi 100 annunci Jobicy.
- [ ] Valutare landing preset «Lavoro da remoto» dopo il QA live e una soglia minima di qualità/volume.

## P3.3 — Accesso Indeed Partner Console
- [x] App `JobNow Publisher` mostra Review Status Approved nella schermata Credentials.
- [x] Verificare la schermata Partner Integrations: l'account corrente vede «Console is only available for approved partners».
- [ ] Chiedere al company lead di accedere alla console e richiedere l'aggiunta dell'utente, oppure ottenere da Indeed Support l'abilitazione del ruolo.
- [ ] Verificare `job-retrieval-service` nella scheda APIs and Services.
- [ ] Solo dopo il provisioning implementare l'adapter Indeed in modalità test.

## P1.6 — Prossima release frontend: icona azienda
- [x] Ricevuto e versionato SVG azienda dell'utente ([asset pending 5.0.23](../assets/pending/jn-company-v5.0.23.svg), viewBox 18×18, colore originale).
- [x] Integrare l'asset versionato accanto al nome azienda nei metadati delle card nella release unificata 5.0.23.
- [x] Mantenere allineamento/dimensioni 14×14 coerenti con le altre icone.
- [x] QA locale, manifest e rollback inclusi nella release 5.0.23; [ ] verifica visiva live dedicata ancora utile.

## P0.2 — Ripristino backend 5.0.18 (13 dicembre 2026)

- [x] Verificare che runtime.php e aggregate.php scaricati da AlterVista corrispondano alla baseline backend 5.0.17.
- [x] Correggere la semantica di daily_limit=0: nessun limite giornaliero locale, contatori sempre registrati.
- [x] Applicare il limite totale locale di 1.000 chiamate a CareerJet, Jooble e Adzuna.
- [x] Conservare pacing 3 secondi, contatori e gestione delle risposte HTTP dei provider esterni.
- [x] Correggere pertinenza Jobicy: esclusione dalle ricerche per città fisica; inclusione per ricerche remote, generiche e nazionali Italia.
- [x] QA locale 43 test deterministici PASS e PHP lint PASS.
- [x] Preparare patch backend-only, rollback 5.0.17, istruzioni, manifest e SHA-256.
- [x] Assorbire le correzioni 5.0.18 nel backend della release unificata 5.0.23 senza installare patch separate.
- [x] Collaudare la ricerca remota Jobicy live: 100 annunci Jobicy e 20 per ciascuna delle altre fonti nello screenshot utente.
- [ ] Completare retest indipendente live di ricerche città, Italia-wide, contatori e quote senza reset.

La patch non contiene config.php o quota-state.php. La policy 5.0.18 viene applicata dal runtime senza sovrascrivere credenziali o azzerare persistenze. Dettaglio: docs/20-BACKEND-5.0.18-API-RECOVERY.md.

## P0.3 — Hotfix Jobicy query remota 5.0.18.1

- [x] Analizzare gli screenshot live: Milano restituisce CareerJet/Jooble/Adzuna; Jobicy escluso. Ricerca «Lavoro remoto» mostra Jobicy con 0 annunci.
- [x] Individuare che la stringa sintetica «Lavoro remoto» veniva inoltrata come filtro full-text `tag` a Jobicy.
- [x] Omettere il parametro `tag` quando la query è solo una modalità remota generica.
- [x] Rimuovere i termini sintetici remote/lavoro da query miste preservando le keyword effettive.
- [x] QA locale 49 test PASS, PHP lint PASS.
- [x] Preparare hotfix runtime-only 5.0.18.1, rollback runtime 5.0.18, istruzioni, manifest e checksum.
- [ ] Installare runtime.php 5.0.18.1 su AlterVista.
- [ ] Ripetere ricerca «Lavoro remoto» e verificare conteggio Jobicy.
- [ ] Verificare «Sviluppatore remoto» e confermare che Jobicy riceva solo la keyword «Sviluppatore».

Il fix rimuove un filtro improprio, ma non garantisce un numero minimo di offerte: il feed pubblico Jobicy può legittimamente non contenere annunci eleggibili nel periodo disponibile.

## P0.4 — Jobicy cache invalidation 5.0.18.2

- [x] Verificare live «Lavoro remoto»: Jobicy 0, altre tre fonti 20 ciascuna.
- [x] Confrontare con «Field account»: Jobicy 19 annunci.
- [x] Individuare la possibile cache vuota legacy: stessa chiave cache tra richiesta con tag precedente e richiesta corretta senza tag; TTL 1 ora.
- [x] Versionare la chiave come `jobicy-cache-v2`, senza cancellare o azzerare il file cache.
- [x] Rendere la patch cumulativa includendo runtime 5.0.18.1 e aggregate 5.0.18.2.
- [x] Preparare rollback 5.0.18, manifest, checksum e QA.
- [x] QA locale 55 test PASS e PHP lint PASS.
- [ ] Installare 5.0.18.2 su AlterVista (runtime.php + aggregate.php).
- [ ] Verificare live «Lavoro remoto» e una keyword reale «Sviluppatore remoto».
- [ ] Confermare che le località Jobicy restino etichette remote e non vengano scambiate per città fisiche.

L'API Jobicy restituisce già remote listings; `jobGeo` rappresenta la loro area di eleggibilità geografica. Non aggiungere filtri che escludano Europe/Anywhere/EMEA o Italia solo perché differenti dalla città fisica cercata.

## Regola trasversale — release unificata full-site

Dal 13 dicembre 2026 non si pianificano più release separate frontend/backend. Tutte le attività confluiscono in una sola release pubblica del sito. La prossima release è **Job Now 5.0.23**.

### 5.0.23 — unico rilascio full-site

- [ ] Integrare la correzione quote del work package backend 5.0.18.
- [ ] Integrare la correzione keyword remota Jobicy del work package 5.0.18.1.
- [ ] Integrare il namespace cache v2 del work package 5.0.18.2.
- [ ] Verificare che CareerJet, Jooble e Adzuna funzionino con la policy locale autorizzata e senza azzeramento contatori.
- [ ] Verificare Jobicy per query generica remota, keyword ruolo + remoto, ricerca nazionale e ricerca per città (esclusione prevista).
- [ ] Integrare le modifiche frontend pendenti, inclusa l'icona azienda accanto al nome e le correzioni UI già approvate.
- [ ] Allineare footer, dashboard, manifest e documentazione a un'unica versione pubblica 5.0.23.
- [ ] Eseguire QA integrato frontend/backend, test regressione e collaudo su AlterVista.
- [ ] Produrre un solo ZIP full-site, un solo manifest SHA-256, un solo QA report, istruzioni uniche e rollback coordinato.
- [ ] Installare e verificare la 5.0.23 come singola operazione.

**Blocco installazione:** non installare separatamente i pacchetti backend 5.0.18, 5.0.18.1 o 5.0.18.2. Sono riferimenti tecnici interni e i relativi fix confluiranno nel pacchetto unico 5.0.23.

## Diagnosi Jobicy confermata — 13 dicembre 2026

- [x] Prova API senza `tag`: 100 annunci.
- [x] Prova API con `tag=lavoro remoto`: 0 annunci.
- [x] Confronto runtime fornito dall'utente con Backend 5.0.17: corrispondenza esatta dopo normalizzazione spaziatura.
- [x] Riprodotto URL errato del runtime 5.0.17 e URL corretto della patch 5.0.18.2.
- [x] Rieseguito QA 5.0.18.2: 55/55 PASS; PHP lint PASS.
- [x] Integrare fix runtime/aggregatore nella sola release full-site 5.0.23.
- [x] Importare i sorgenti frontend 5.0.22 installati, integrare icona azienda e allineare footer/versione.
- [x] QA integrato locale, manifest, SHA-256 e rollback coordinato full-site; [ ] installazione e QA live su AlterVista.

I work package backend 5.0.18.x non vanno installati separatamente.

## Aggiornamento release 5.0.23 — 13 dicembre 2026

- [x] Recuperato e verificato il kit frontend 5.0.22; checksum e struttura ZIP validi.
- [x] Verificata la baseline backend 5.0.17 sui file runtime.php e aggregate.php forniti dall'utente.
- [x] Integrato il fix Jobicy remoto e cache v2 nel backend cumulativo.
- [x] Integrata l'icona azienda SVG accanto al nome e aggiornato JN_VERSION/footer a 5.0.23.
- [x] Creati un solo PATCH-ROOT full-site (6 file) e un solo rollback a 5.0.22 + 5.0.17 (5 file).
- [x] QA locale: backend 55/55, frontend PASS, PHP lint 3/3, Node syntax PASS, checksum/ZIP PASS.
- [x] Collaudo live parziale Jobicy remoto: screenshot utente 100 annunci Jobicy, totale 160 caricati; [ ] verificare footer/versione 5.0.23 e completare regressione live.

La release 5.0.23 è installata e riferita come funzionante dall'utente. Dettaglio: docs/25-RELEASE-5.0.23.md.

### QA live parziale — 13 dicembre 2026, ore 15:22

- [x] La pagina pubblica «Lavoro remoto» mostra 100 annunci Jobicy (CareerJet 20, Jooble 20, Adzuna 20; totale 160 caricati).
- [x] Una scheda Jobicy mostra una località remota «Europa».
- [x] L'utente conferma la 5.0.23 come release funzionante; verifica visiva dedicata del footer resta utile.
- [ ] Completare test live di ricerche città, keyword reali, contratto/metadati, icona azienda, footer e directory.

## Aggiornamento roadmap — baseline 5.0.23 e candidato 5.0.24 (13 dicembre 2026)

### Completato
- [x] L'utente conferma che Job Now 5.0.23 sembra funzionare correttamente.
- [x] Ricerca «Lavoro remoto»: screenshot live con CareerJet 20, Jooble 20, Adzuna 20, Jobicy 100; 160 caricati, 20 visualizzati.
- [x] Fix Jobicy remoto e cache v2 inclusi nella baseline 5.0.23.
- [x] Verificato live il board Lever Sysdig: HTTP 200, 37 posting, 6 Italy-eligible, 33 remote nel totale globale.
- [x] Implementato adapter Lever/Sysdig nel candidato 5.0.24 con board allowlist, filtro Italia, link originale, cache 1h e pacing/limite locale.
- [x] QA locale 5.0.24: 55 test regressione backend + 22 test Lever + 7 test frontend PASS; PHP lint 3/3 e Node syntax PASS.

### Prossimi passi
1. [ ] Installare il solo kit unificato 5.0.24 dopo backup completo e verificare footer/versione 5.0.24.
2. [ ] Collaudare Lever in ricerca remota, keyword reali e località italiane; confermare esclusione di posting remote per paesi non italiani.
3. [ ] Verificare che un errore Lever non interrompa gli altri provider e che i contatori/cache siano coerenti.
4. [ ] Completare QA live delle card, icone, metadati, footer, directory, saved jobs e responsive.
5. [ ] Sbloccare Indeed tramite company lead e confermare il servizio di lettura annunci prima di sviluppare/attivare l'adapter.
6. [ ] Completare revisione diritti Greenhouse e SmartRecruiters; non attivarli prima della conferma.
7. [ ] Implementare cursor pagination Jobicy oltre i primi 100 record.
8. [ ] Espandere il registro Lever con ulteriori board solo dopo verifica da career page ufficiale e probe Italia.
9. [ ] Progettare landing editoriale SEO «Lavoro da remoto» con canonical/noindex e soglie qualità.

La funzionalità Lever della 5.0.24 è verificata sul portale live il 14/12/2026; il footer/versione 5.0.24 resta da verificare visivamente. Dettagli: docs/26-RELEASE-5.0.24-LEVER-PILOT.md.

### Evidenza live aggiuntiva — 14 dicembre 2026
- [x] Screenshot «Senior Software Engineer»: CareerJet 20, Jooble 20, Adzuna 20, Jobicy 28, Lever 2; 90 caricati.
- [x] Probe live Sysdig: 37 posting totali, 6 Italy-eligible, 2 corrispondenze esatte «Senior Software Engineer» con località Flexible - Italy e workplace remote.
- [x] Conteggio del portale (2) coerente con i due posting correnti dell'API Lever.
- [x] Test del preset «Lavoro remoto»: Lever 6, 166 annunci complessivi; API Sysdig conferma tutti e sei i posting italiani come remote.
- [ ] Controllo visivo del footer/versione.
- [x] Verifica geografica Sysdig: i 31 posting non italiani, inclusi 27 remote, non aumentano il conteggio UI oltre i 6 italiani.
- [ ] Test d'isolamento errori Lever e regressione provider.

### QA live Lever — preset remoto — 14 dicembre 2026, ore 07:59
- [x] Screenshot: CareerJet 20, Jooble 20, Adzuna 20, Jobicy 100, Lever 6; 166 caricati, 20 mostrati.
- [x] Probe Sysdig: HTTP 200, 37 posting totali; i 6 con località «Flexible - Italy» sono tutti remote.
- [x] Conteggio UI Lever 6 coerente con i 6 posting italiani e remoti dell'API.
- [ ] Test esplicito di esclusione dei posting remote non italiani.
- [ ] Footer/versione live e isolamento errori.

### Distribuzione geografica board Sysdig — 14 dicembre 2026
- [x] 37 posting totali; 6 Flexible - Italy.
- [x] 31 posting con località non italiana, di cui 27 workplaceType=remote.
- [x] Il portale mostra Lever 6 nel preset remoto: conteggio coerente con l'esclusione delle località non italiane.
- [ ] Test isolato di errore Lever e verifica che gli altri provider continuino a restituire risultati.

## P4 — Directory dinamiche, RSS e paginazione — candidato 5.0.25

- [x] Jobicy cursor pagination con nextCursor/hasMore, massimo 5 pagine da 100 record (500 annunci).
- [x] Cache dei risultati pagina 1h e stato cursore recuperabile fino a 24h; massimo 20 pagine cache.
- [x] Lever Sysdig + WorkWave sotto un unico provider UI, allowlist rigida, cache per board e isolamento errori.
- [x] Filtro Italy-only; le offerte remote legate a una città specifica non vengono attribuite a un'altra città.
- [x] RSS Jobicy ufficiale con allowlist HTTPS, parser RSS 2.0, rifiuto DTD/ENTITY, refresh massimo orario e fallback stale.
- [x] Ricerche frequenti: suggerimenti editoriali dai titoli, senza memorizzare query utente.
- [x] Parole chiave: categorie e titoli osservati, inclusi titoli/categorie Jobicy.
- [x] Località: solo località fisiche osservate; remote e geografie generiche escluse.
- [x] Aziende: catalogo esistente preservato, aziende RSS non duplicate.
- [x] Versione centrale JN_VERSION=5.0.25; footer già collegato alla costante, senza sostituire inc/footer.php.
- [x] QA locale: 42/42 test, PHP lint 6/6, rendering directory 4/4, ZIP integrity PASS.
- [ ] Installare 5.0.25 su AlterVista dopo backup ROOT e file privati.
- [ ] QA live: Jobicy pagina 2, fetch RSS/cURL, board WorkWave, isolamento errori, quattro directory, footer 5.0.25 e responsive.

Il container locale non dispone dell'estensione cURL e di DNS esterno: il percorso HTTP reale e il fetch RSS devono essere verificati su AlterVista. La candidata non è installata.
