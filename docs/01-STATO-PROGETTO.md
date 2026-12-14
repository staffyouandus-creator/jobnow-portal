# 01 — Stato del progetto

Data di aggiornamento: 14 dicembre 2026  
Portale: https://jobnow.altervista.org/

## Stato versioni

| Versione | Stato documentato | Note |
|---|---|---|
| 5.0.11 | Baseline precedente | Versione di riferimento prima della patch 5.0.12. |
| 5.0.12 | Installazione confermata | Correzioni layout risultati: form sopra il riepilogo, rimozione sort selector, provider status compatto, toolbar Distanza/Data, preservazione Job Alert e saved jobs. |
| 5.0.13 | Pacchetto preparato | Ulteriore compattezza, Job Alert spostato nella riga dei filtri, modifica link Iubenda. |
| 5.0.14 | Ultima versione confermata osservata in produzione | Interventi su toolbar Fonte, stato ricerca, spaziature, navbar e limite giornaliero locale. |
| 5.0.15 | Inclusa cumulativamente nella 5.0.17 | Conteggio accanto ai badge provider e selezione multipla delle fonti; non richiede installazione separata. |
| 5.0.16 | Installata; funzionamento confermato dall'utente come apparentemente corretto | Hotfix backend-only su `api/jn-private/aggregate.php`. Un precedente test browser aveva rilevato un errore quota su tutte le fonti; l'utente riferisce ora che il sistema sembra funzionare. Causa radice del precedente errore non isolata. |
| 5.0.17 | Installata; funzionamento confermato dall'utente come apparentemente corretto | Include le modifiche 5.0.15 e la pulizia UI: card semplificate, heading rail uniformati, breadcrumb centralizzata e versione discreta footer. QA locale superato; retest browser indipendente post-installazione non eseguito. |
| 5.0.18 | Installazione confermata dall'utente; riferisce che sembra funzionare correttamente | Filtro Distanza Haversine con punti comunali indicativi, origine da comune o GPS esplicito, raggi 4/8/16/26/40/80 km e gestione località ambigue. QA locale PASS; retest indipendente live ancora pendente. |
| 5.0.19 | Inclusa cumulativamente nelle release successive | Caricamento progressivo manuale di 20 annunci per clic, buffer client-side, deduplicazione e ordinamento globale. L'utente conferma il funzionamento nella baseline 5.0.21. |
| 5.0.20 | Release cumulativa intermedia | Correzioni footer, collegamenti Iubenda con nuovo identificativo 67725681 e loader condiviso singolo; assorbita nella baseline successiva. |
| 5.0.21 | Installata e funzionante secondo conferma utente | Correzione del blocco click sui link footer, navigazione directory, nuove icone SVG gialle per data di pubblicazione e compenso/RAL, versione footer aggiornata e mantenimento del caricamento progressivo. QA locale PASS; conferma funzionale live dell'utente. |
| 5.0.22 frontend | Assorbita nella 5.0.23 | Pulizia placeholder descrizioni, icona jn-time.svg per contratto, rimozione «Aggiornato:», icone data e RAL preservate. |
| 5.0.17 backend | Baseline storica | Ha introdotto Jobicy; il filtro sintetico remoto è stato corretto nella 5.0.23. |
| 5.0.23 | Installata e riferita come funzionante dall'utente | Release full-site unica; fix Jobicy remoto, icona azienda, metadati e footer versione unificata. |
| 5.0.24 | Installata e confermata in produzione | Pilot Lever/Sysdig live. Screenshot utente: CareerJet 20, Jooble 20, Adzuna 20, Jobicy 100, Lever 6; 166 caricati. Meta live `jn-version=5.0.24`. Filtro geografico Sysdig verificato: 6 Italy, 31 non-Italy (27 remote). |
| 5.0.25 | Candidato preparato, NON installato | Cursor Jobicy fino a 500 annunci, Lever Sysdig+WorkWave, RSS Jobicy e directory dinamiche. QA locale 41/41 test, PHP lint 6/6 e rendering directory 4/4 PASS; fetch cURL/RSS live su AlterVista ancora da verificare. |

## Stato funzionale osservato

**Aggiornamento 13/12/2026:** l'utente conferma che la 5.0.23 sembra funzionare correttamente. Lo screenshot della ricerca «Lavoro remoto» mostra CareerJet 20, Jooble 20, Adzuna 20 e Jobicy 100; 160 caricati e 20 visualizzati. Il comportamento Jobicy è quindi confermato nella baseline di produzione dall'utente.

- Nell'ultimo screenshot della ricerca remota si vedono 20 annunci visualizzati su 160 caricati: CareerJet 20, Jooble 20, Adzuna 20 e Jobicy 100.
- Il layout mostra sidebar filtri, colonna centrale risultati e sidebar destra per annunci salvati e avvisi email.
- Il filtro Fonte multiplo è incluso nella 5.0.17 cumulativa; l'utente riferisce che la release sembra funzionare correttamente.
- Il filtro Distanza 5.0.18 usa Haversine in linea d'aria, coordinate comunali indicative e raggi 4/8/16/26/40/80 km; l'utente conferma il corretto funzionamento nella baseline 5.0.21. Retest indipendente responsive/geografico ancora utile, ma non blocca la conferma funzionale utente.
- Il caricamento progressivo è incluso nella 5.0.21: 20 card iniziali, pulsante manuale per altri 20, buffer client-side prima di nuove chiamate provider, deduplicazione e ordinamento globale prima della porzione visibile. L'utente conferma il corretto funzionamento.
- L'origine può essere risolta dal comune digitato oppure acquisita via GPS solo dopo clic esplicito. Le coordinate GPS restano in memoria nel browser e non vengono inviate al server o ai provider; il payload di ricerca continua a usare la località testuale.
- La copertura attuale è limitata ai comuni italiani. Le località estere, non riconosciute o ambigue vengono escluse e conteggiate; le coordinate comunali sono indicative, non indirizzi esatti o distanze stradali.
- Il Job Alert è presente nell'interfaccia; la verifica end-to-end di sottoscrizione, conferma email e invio worker resta da completare. Nella 5.0.18 l'invio email è bloccato se è attivo un raggio, perché il backend non supporta ancora quel criterio.

## Provider

Provider attualmente presenti in produzione nella 5.0.24: CareerJet, Jooble, Adzuna, Jobicy e Lever/Sysdig. Screenshot live utente del preset remoto: rispettivamente 20, 20, 20, 100 e 6 annunci; totale 166. Il contatore Lever coincide con il probe API Sysdig: 6 posting «Flexible - Italy», tutti remote; gli altri 31 posting non italiani sono esclusi. La 5.0.25 è un candidato non ancora installato e aggiunge WorkWave, cursor pagination Jobicy e le directory dinamiche.

### Indeed

È stato ricevuto uno screenshot dell'app denominata `JobNow Publisher`, con Client ID e Client URI oscurati e dicitura `Review Status: Approved`. Lo screenshot prova che la schermata delle credenziali/app mostra uno stato Approved, ma non contiene la lista dei servizi API provisionati. Un successivo screenshot della home Partner Integrations mostra il messaggio «Console is only available for approved partners» e indica che, se l'azienda è già approvata, il company lead deve accedere e richiedere l'aggiunta dell'utente. L'accesso APIs and Services è quindi bloccato per l'account attuale.

La documentazione Indeed distingue la scheda Credentials dalla scheda APIs and Services, dove vengono mostrati i singoli servizi e i rispettivi stati. La guida ufficiale `jobSearch` mostra un errore esplicito quando il client non dispone di `job-retrieval-service`. Quindi non è ancora possibile dichiarare autorizzata la lettura/ricerca di annunci pubblici. Occorre che il company lead Indeed richieda l'aggiunta dell'utente alla console oppure che Indeed Partner Support chiarisca il ruolo necessario.

Il prodotto Indeed Job Sync API documentato pubblicamente è invece orientato a creare, aggiornare e scadere annunci su Indeed: è un flusso di pubblicazione in uscita, non un motore per leggere annunci da aggregare.

### ATS candidati e registro iniziale verificato

- Greenhouse: Datadog (405 annunci, 2 Italia) e Airbnb (179 annunci, 3 Italia) con board token verificati.
- Lever: Sysdig (37 annunci, 6 Italia) con endpoint pubblico verificato.
- SmartRecruiters: Everience (25 annunci pubblici con country=it e destination=PUBLIC).

I conteggi sono snapshot del 13/12/2026. Nessuno dei board è ancora attivato in produzione; per Greenhouse e SmartRecruiters resta la verifica dei diritti di redistribuzione. Dettaglio: `docs/18-ATS-BOARD-REGISTRY.md`.

Questi ATS non forniscono, con le API esaminate, un catalogo universale di tutte le aziende. Serve un registro curato di board/tenant verificati. LinkedIn e Monster non sono da integrare tramite scraping; eventuale accesso richiede un accordo scritto che autorizzi espressamente la redistribuzione/aggregazione.

## Audit dei sorgenti backend

Sono stati esaminati gli endpoint `api/jn-aggregate-search.php`, `api/jn-search.php`, il runtime incluso nella patch 5.0.14 e il file originale `api/jn-private/aggregate.php` ricevuto separatamente.

- L'endpoint aggregato valida POST JSON, header `X-JN-REQUEST: aggregate-v1`, origine/contesto cross-site e i campi keyword/location/page; quindi chiama `jn_aggregate_search()`.
- L'aggregatore usa il registro runtime e interroga soltanto provider in modalità `public`.
- Le richieste sono preparate prima e inviate in parallelo tramite cURL Multi, con fallback sequenziale se cURL Multi non è disponibile.
- Gli errori dei singoli provider vengono isolati e riportati in `providers`; il risultato può essere parziale.
- La patch 5.0.16 aggiunge deduplicazione cross-provider conservativa basata su URL primario e fingerprint titolo/azienda/località corroborato da descrizioni coerenti o, in assenza di descrizione, data uguale.
- La patch distingue `raw_count`, `valid_count`, `invalid_count`, `unique_count` e `duplicates_removed`.
- Il messaggio aggregato per `quota_limit` non attribuisce più il blocco al solo limite giornaliero.
- L'indice persistente aziende contiene soltanto nomi osservati negli annunci, non board token o identificativi ATS verificati.
- PHP lint e test con il runtime 5.0.14 e transport injection hanno superato le fixture di successo, errore parziale, paginazione, deduplicazione e metriche.
- Nessuna modifica alle credenziali, alla configurazione privata o al runtime è stata eseguita. Il sorgente privato non è stato pubblicato su GitHub.

## Problemi aperti prioritari

1. Verificare nella scheda Indeed APIs and Services il servizio `job-retrieval-service` o la specifica API di lettura autorizzata.
2. Integrare Indeed e ATS board-based soltanto dopo aver verificato permessi, termini e copertura.
3. Proseguire con feed RSS/XML e pagine preset soltanto per fonti con autorizzazione e condizioni di pubblicazione chiare.
4. Completare QA end-to-end del Job Alert e delle notifiche.
5. Retest indipendente responsive desktop/mobile e resilienza provider, senza confondere la conferma utente con un test tecnico autonomo.


## RSS e pagine preset — valutazione iniziale

È stata completata una verifica documentale di Careerjet, Monster, CareerBuilder, Remote OK e Arbeitnow. Il dettaglio è in [docs/11-RSS-FEEDS-AND-PRESET-PAGES.md](11-RSS-FEEDS-AND-PRESET-PAGES.md).

- Careerjet: XML Publisher Feed dichiarato disponibile; condizioni e licenza per pagine preset da ottenere. I termini attuali della Job Search API gratuita pongono limiti alla creazione di un database/search index indipendente e alla conservazione dei dati. Verificare anche la conformità dell'uso Careerjet già attivo nel portale.
- Remote OK: i termini documentano attribuzione/link-back, ma il probe del 13/12/2026 ha restituito HTTP 410 dall'RSS e 0 località italiane nei primi 100 record JSON; non promosso a pilot Italia.
- Monster: feed pubblico outbound non verificato e termini restrittivi; serve accordo scritto.
- CareerBuilder: Jobfeed è indicato per uso interno; serve licenza per pubblicazione pubblica.
- Arbeitnow: API JSON, non RSS; chiarire le condizioni di uso pubblico/commerciale.

Jobicy è attivo in produzione tramite il backend 5.0.17. La ricerca remota generica mostrava zero risultati perché il termine sintetico veniva passato al filtro tag; il test API diretto ha restituito 100 annunci senza tag e zero con tag=lavoro remoto. Il fix è integrato nella candidata 5.0.23.


## Collaudo live 5.0.16 — 13 dicembre 2026

L'utente conferma l'installazione della patch backend 5.0.16 su AlterVista. Il collaudo browser pubblico sulla pagina /IT/Milano/#jobresults ha però rilevato un errore di quota per tutte le fonti pubbliche. CareerJet, Jooble e Adzuna risultano non disponibili e non vengono caricati annunci. Il form e la toolbar sono visibili.

La verifica pubblica iniziale non distingueva la causa tra limite giornaliero, limite totale, contatori persistenti o runtime/configurazione installata. Successivamente l'utente ha riferito che 5.0.16 e 5.0.17 sembrano funzionare correttamente; non è stato ripetuto un test browser indipendente. Vedere docs/12-QA-LIVE-5.0.16.md.

## Footer — implementato nella 5.0.17

La dicitura discreta Job Now v5.0.17 è stata inserita nella riga inferiore accanto al copyright, con stile secondario e valore derivato da un'unica costante condivisa con il cache-busting. L'utente riferisce che la release sembra funzionare correttamente.


## Release frontend 5.0.17 — 13 dicembre 2026

La patch 5.0.17 è stata preparata in modo cumulativo dalla baseline frontend 5.0.14, includendo le modifiche multi-select e conteggio provider della 5.0.15. Aggiunge CTA card «Vai all'offerta di lavoro», rimuove i link correlati, armonizza gli heading della rail destra, sposta la breadcrumb località nella colonna centrale e mostra la versione nel footer da un'unica costante. Sono inclusi cinque file frontend, rollback separati per baseline 5.0.14 e 5.0.15, manifest e checksum. QA locale superato. Installazione su AlterVista successivamente confermata dall'utente, che riferisce funzionamento apparentemente corretto; retest browser indipendente post-installazione non eseguito. Dettaglio: docs/13-UI-RELEASE-5.0.17.md.


## Filtro geografico — release 5.0.18

La patch frontend 5.0.18 introduce il calcolo Haversine in browser. L'origine è risolta dal comune cercato quando univoco oppure acquisita via GPS soltanto dopo clic esplicito dell'utente. Gli annunci sono geolocalizzati tramite comune/provincia/regione nel dataset pubblico di riferimento; le località non riconosciute o ambigue sono escluse e conteggiate. La distanza è in linea d'aria e usa coordinate comunali indicative, non indirizzi esatti. Il GPS non viene trasmesso al server o ai provider. Il Job Alert email è bloccato con messaggio esplicito se è attivo un raggio, perché il contratto backend non supporta ancora il filtro geografico. Nessuna modifica a provider, API, quote, pacing, token, DB, Cron o worker email. Dataset e attribuzione: data/README.md. Dettaglio: docs/14-GEO-DISTANCE-5.0.18.md.


## Caricamento progressivo — release frontend 5.0.19

La 5.0.19 mostra inizialmente al massimo 20 annunci e usa il pulsante manuale «Carica altri 20 annunci», senza scroll infinito. La prima fase riutilizza il buffer già ricevuto dall'aggregatore; soltanto quando il buffer è esaurito viene richiesta la pagina successiva tramite il contratto `page` già esistente. Deduplicazione e ordinamento globale per data decrescente precedono la paginazione visuale. Il conteggio distingue gli annunci effettivamente mostrati da quelli unici caricati. La patch sostituisce `index.php`, `inc/jn-search-results-v5.php` e `assets/js/jn-aggregate-search.js`; non modifica backend, provider, API, quote, pacing, token, database, Cron o worker. QA locale PASS; installazione e funzionamento confermati dall'utente nella baseline cumulativa 5.0.21. Dettaglio: docs/15-PROGRESSIVE-RESULTS-5.0.19.md.


## Aggiornamento produzione — 5.0.21

L'utente conferma che la 5.0.21 è installata su AlterVista e che ora tutto funziona correttamente. La release risolve la navigazione delle quattro directory del footer e aggiorna le icone dei metadati per data di pubblicazione e compenso/RAL. La release mantiene il caricamento progressivo da 20 annunci, il filtro geografico Haversine e le modifiche Iubenda introdotte nel passaggio precedente. Non è stato eseguito un retest browser indipendente dopo la conferma dell'utente.


## Release frontend 5.0.22 — assorbita nella baseline full-site 5.0.23

La 5.0.22 parte dalla baseline frontend 5.0.21 confermata dall'utente. Interviene soltanto su `index.php`, `assets/js/jn-aggregate-search.js` e `assets/css/jn-home-v5.css`.

- Rimuove i token template non risolti come `$[dsDettaglio]`, `$[TitleCorpo]` e varianti comuni `{{campo}}` / `[[campo]]`.
- La pulizia viene applicata quando i record entrano nel buffer, durante il merge dei duplicati, al salvataggio locale e prima del rendering. Se dopo la pulizia non resta testo utile, il paragrafo descrizione viene omesso senza inventare contenuti.
- La tipologia contrattuale usa l'asset esistente `assets/img/ico/jn-time.svg`, via `iconBase` già configurato in `inc/jn-search-results-v5.php`.
- Le icone gialle della data e del compenso/RAL restano invariate.
- `JN_VERSION` passa a 5.0.22 e aggiorna il cache-busting CSS/JS e la versione discreta nel footer.
- QA locale: PHP lint, Node syntax check e test deterministici di pulizia descrizione e riferimenti icone PASS.
- La 5.0.23 è stata installata dall'utente e riferita come funzionante; resta utile un controllo visivo dedicato dell'icona azienda sulle card live.

La 5.0.22 è stata assorbita nella release full-site 5.0.23; il backend cumulativo include i fix successivi per quote e Jobicy. Dettaglio storico: `docs/17-RELEASE-5.0.22.md`.


## Aggiornamento roadmap fonti — 13 dicembre 2026

- **Jobicy:** pilot JSON introdotto nel backend 5.0.17 e attivo nella baseline 5.0.23; l'utente conferma 100 annunci nella ricerca remota. Cursor pagination oltre i primi 100 ancora pendente.
- **ATS:** registro iniziale con endpoint pubblici verificati per Datadog, Airbnb, Sysdig ed Everience. Non sono ancora integrati nel motore live; occorre completare la revisione dei diritti per Greenhouse e SmartRecruiters e implementare un fan-out con cache controllata.
- **Indeed:** accesso alla Partner Console non disponibile per l'account attuale; il messaggio indica che il company lead deve richiedere l'aggiunta dell'utente. `job-retrieval-service` non verificato.
- **Remote OK:** RSS endpoint 410; API JSON raggiungibile ma nessuna località italiana nei primi 100 record del test. Non promosso a pilot.
- **Icona azienda:** SVG dell'utente integrato nei metadati delle card nella release full-site 5.0.23; verifica visiva live dedicata ancora utile.

## Backend 5.0.18 — API Recovery & Search Relevance (13 dicembre 2026)

La patch backend 5.0.18 è stata preparata dalla baseline backend 5.0.17, verificata confrontando i due sorgenti scaricati da AlterVista con il pacchetto 5.0.17. Interviene soltanto su `api/jn-private/runtime.php` e `api/jn-private/aggregate.php`.

- Corretto `daily_limit=0`: disattiva il solo tetto giornaliero locale; i contatori continuano a registrarsi.
- Policy locale effettiva per CareerJet, Jooble e Adzuna: `daily_limit=0`, `total_limit=1000`, `min_interval=3` secondi.
- La policy è applicata dal runtime dopo il caricamento della configurazione privata; `config.php` e le credenziali non vengono sostituiti.
- Nessun reset di `quota-state.php`. Contatori letti: CareerJet 446, Jooble 507, Adzuna 255 chiamate totali; tutti sotto il nuovo limite.
- Jobicy viene escluso dalle ricerche per città fisica, incluso per query esplicitamente remote, ricerche generiche senza località e ricerche nazionali Italia.
- 43 test deterministici PASS; PHP lint PASS.
- Patch, rollback 5.0.17, istruzioni, QA, manifest e checksum preparati.
- Nessun deploy autonomo della patch backend-only 5.0.18 è stato eseguito: le correzioni sono confluite nella 5.0.23 installata dall'utente.

Dettaglio: `docs/20-BACKEND-5.0.18-API-RECOVERY.md`.

## Verifica screenshot e hotfix Jobicy 5.0.18.1 — 13 dicembre 2026

L'utente ha fornito due screenshot dopo la verifica delle ricerche:
- Ricerca fisica Milano: CareerJet 20, Jooble 20, Adzuna 20; Jobicy non mostrato, coerente con la regola di esclusione delle fonti remote dalle ricerche per città.
- Ricerca «Lavoro remoto»: CareerJet 20, Jooble 20, Adzuna 20, Jobicy visibile ma con 0 annunci.

L'audit del runtime 5.0.18 ha individuato che il testo sintetico «Lavoro remoto» veniva passato a Jobicy come parametro full-text `tag`. La documentazione API Jobicy definisce `tag` come filtro testuale su contenuti/titolo/descrizione; la modalità remota è invece una condizione di inclusione del provider. Preparato hotfix backend 5.0.18.1: omette `tag` per le etichette sintetiche remote e rimuove i soli termini di modalità da query miste, preservando la parola chiave effettiva.

QA locale 49 test PASS e PHP lint PASS. Patch runtime-only, rollback runtime 5.0.18, manifest e checksum preparati. Installazione e verifica live 5.0.18.1 ancora pendenti; il conteggio Jobicy live non è ancora stato riconfermato dopo la correzione.

## Backend 5.0.18.2 — Jobicy cache invalidation (13 dicembre 2026)

Una verifica live indipendente della pagina `/IT/+/Lavoro-remoto` ha rilevato CareerJet 20, Jooble 20, Adzuna 20 e Jobicy 0; Jobicy era presente nel filtro fonte ma senza annunci. La ricerca Field account, invece, aveva restituito 19 annunci Jobicy.

L'audit del codice ha individuato che la 5.0.18.1 corregge il parametro `tag`, ma mantiene la stessa chiave di cache della 5.0.18. Poiché l'aggregatore memorizza anche risposte valide con zero annunci, una risposta vuota ottenuta con il vecchio tag letterale può restare servita per il TTL di un'ora. Causa altamente probabile e riprodotta con fixture, non ancora confermata osservando il contenuto della cache live.

Preparata la 5.0.18.2 cumulativa dalla baseline 5.0.18: include runtime 5.0.18.1 (tag sintetico remoto non inviato) e aggregate.php con namespace `jobicy-cache-v2`. Patch e rollback sostituiscono entrambi i file; config.php e quota-state.php restano intatti.

55 test deterministici PASS, PHP lint PASS. Nessuna chiamata API reale e nessun deploy 5.0.18.2 eseguiti. QA live pendente installazione su AlterVista.

Nota semantica: l'API Jobicy restituisce già annunci remote; `jobGeo` descrive l'area geografica di eleggibilità (Italia, Europa, Ovunque, EMEA ecc.), non una distinzione remote/in presenza. Non filtrare via le località diverse da Anywhere: tutte le offerte restano remote e vanno mostrate con la loro area originale.

## Decisione vincolante: release unificata per tutto il sito

Su richiesta esplicita dell'utente del 13 dicembre 2026, viene eliminata la distinzione tra release frontend e release backend. Da questo momento Job Now avrà una sola versione pubblica e un solo pacchetto di rilascio per tutto il sito.

- Non consegnare né chiedere installazioni di patch denominate «Backend x.y.z» o «Frontend x.y.z».
- Le modifiche tecniche già sviluppate per backend 5.0.18, 5.0.18.1 e 5.0.18.2 sono work package interni, non release autonome.
- La correzione Jobicy/cache 5.0.18.2 confluisce nella prossima release full-site.
- La prossima versione pubblica pianificata è **Job Now 5.0.23**.
- 5.0.23 dovrà includere i fix backend Jobicy/quote/cache validati, le modifiche frontend pendenti (inclusa l'icona azienda accodata) e ogni altra correzione approvata pronta al collaudo.
- Un solo ZIP installabile, un solo manifest SHA-256, un solo QA report integrato, un solo set di istruzioni e un rollback coordinato.
- Il footer, dashboard e qualsiasi versione visibile all'utente mostreranno solo «Job Now 5.0.23» (o la versione unificata successiva).
- Non dichiarare 5.0.23 pronta finché il collaudo integrato e la verifica su AlterVista non sono superati.

Il pacchetto tecnico backend 5.0.18.2 già preparato non va installato separatamente: viene assorbito nella build unificata.

## Prova API Jobicy e diagnosi confermata — 13 dicembre 2026, ore 14:52

Screenshot live: «Lavoro remoto» mostra CareerJet 20, Jooble 20, Adzuna 20, Jobicy 0.

API pubblica Jobicy:
- `count=100&geo=italy`: HTTP 200, 100 annunci;
- `count=100&geo=italy&tag=lavoro%20remoto`: HTTP 200, 0 annunci.

I file backend caricati dall'utente corrispondono al contenuto applicativo Backend 5.0.17 dopo normalizzazione della sola spaziatura. Il runtime 5.0.17 costruisce `tag=Lavoro%20remoto`; il runtime candidato 5.0.18.2 costruisce la richiesta senza `tag`. La causa primaria è confermata a livello API e codice.

QA locale della patch 5.0.18.2 rieseguito: 55/55 PASS; PHP lint runtime, aggregate e QA harness PASS. Nessun deploy 5.0.23 eseguito.

Per completare la release unica 5.0.23 serve il release kit frontend 5.0.22 effettivamente installato (o un backup ROOT aggiornato), così da aggiornare versione/footer e integrare l'icona azienda sui sorgenti reali senza ricostruire il frontend da HTML pubblico.

## Stato release unificata 5.0.23 — 13 dicembre 2026

Il kit frontend 5.0.22 fornito dall'utente è stato verificato e usato come baseline. I sorgenti backend forniti dall'utente corrispondono al codice 5.0.17 dopo la sola rimozione delle righe vuote aggiuntive; il rollback conserva i byte originali.

La release unificata 5.0.23 è stata costruita con sei file di produzione: index.php, JS aggregatore, CSS, runtime.php, aggregate.php e nuova icona azienda SVG. Il pacchetto include rollback coordinato a frontend 5.0.22 + backend 5.0.17, manifest e checksum.

QA locale: 55/55 test backend PASS, test frontend PASS, PHP lint 3/3 PASS, Node syntax PASS, ZIP patch/rollback e SHA-256 PASS. Nessun deploy remoto eseguito; QA live su AlterVista ancora pendente. Dettaglio: docs/25-RELEASE-5.0.23.md.

### Evidenza live successiva — 13 dicembre 2026, ore 15:22

Screenshot utente della pagina /IT/+/Lavoro-remoto: CareerJet 20, Jooble 20, Adzuna 20, Jobicy 100; 160 annunci caricati e 20 visualizzati. La prima card Jobicy riporta «Da remoto · Europa». Il test conferma che Jobicy sta fornendo risultati per il preset remoto sulla pagina pubblica. Lo screenshot non include il footer o i metadati di versione: non attribuire questo esito alla 5.0.23 finché la versione live non è verificata.

## Release 5.0.24 — stato operativo

Il candidato unificato 5.0.24 aggiunge il board Lever Sysdig con allowlist rigida, filtro Italy-only, link originale e cache privata TTL 1h. QA locale: backend regressione 55/55, Lever 22/22, frontend 7/7, PHP lint 3/3 e Node syntax PASS. L'evidenza live del 14/12/2026 conferma il connettore operativo: ricerca «Senior Software Engineer» con Lever 2 annunci e 90 caricati complessivi. Il footer/versione non è visibile nello screenshot, quindi il comportamento del provider è verificato ma non è stata verificata visivamente la versione pubblicata. Dettaglio: docs/26-RELEASE-5.0.24-LEVER-PILOT.md.

### Evidenza live Lever — 14 dicembre 2026, ore 07:23

Screenshot utente della ricerca «Senior Software Engineer»: CareerJet 20, Jooble 20, Adzuna 20, Jobicy 28, Lever 2; totale 90 annunci caricati, 20 visualizzati. Il probe live ripetuto sul board Sysdig restituisce HTTP 200 e 37 posting complessivi, di cui 6 con località «Flexible - Italy». Tra questi, esattamente due hanno titolo «Senior Software Engineer»: «Senior Software Engineer (Monitor Ingestion team)» e «Senior Software Engineer (Platform team)», entrambi remote e con località Flexible - Italy. I due link originali Lever sono stati verificati. La corrispondenza tra API e contatore mostrato dal portale conferma il funzionamento end-to-end del pilot. La versione nel footer non è visibile nello screenshot e resta da controllare.

### QA live Lever — preset «Lavoro remoto» — 14 dicembre 2026, ore 07:59

Screenshot utente della pagina `/IT/+/Lavoro-remoto`: CareerJet 20, Jooble 20, Adzuna 20, Jobicy 100 e Lever 6; totale 166 annunci caricati, 20 visualizzati. Il probe live immediatamente successivo sul board Sysdig restituisce HTTP 200 e 37 posting totali. Tutti i 6 posting con località esplicita «Flexible - Italy» hanno `workplaceType=remote`; coincidono quindi con il contatore Lever 6 mostrato dal portale. Esito PASS per il preset remoto e per il filtro Italy-only sul board Sysdig. La schermata non mostra il footer/versione; la verifica visiva della release pubblicata resta aperta.

### Verifica distribuzione geografica Lever — 14 dicembre 2026

Nuovo probe del board Sysdig: 37 posting totali. Distribuzione località: Flexible - Italy 6; Flexible - USA 14; San Francisco 4; Flexible - Japan 2; Flexible - Germany 2; New York City 2; Flexible - Denmark 1; Flexible - United Kingdom 1; Flexible, Spain 2; Flexible - Serbia 3. I posting non italiani sono 31, di cui 27 marcati remote. La UI Job Now nel preset remoto mostra Lever 6, in corrispondenza esatta dei soli sei posting Flexible - Italy; non include i 31 posting con località non italiana. Esito PASS per il filtro geografico osservato sul board Sysdig.

## Candidato 5.0.25 — 14 dicembre 2026

La baseline 5.0.24 è confermata in produzione; la 5.0.25 è preparata ma NON installata. La candidata integra cursor pagination Jobicy (massimo 5 pagine/500 annunci, cache risultati 1h e stato cursore 24h), Lever Sysdig+WorkWave con allowlist e isolamento errori, RSS Jobicy per arricchire le directory e indice privato di titoli/località fisiche. Il feed RSS conserva soltanto titolo, azienda, data e categoria; il link viene usato per validare la provenienza e non viene persistito. Le directory non raccolgono query utente e non trattano le aree remote come località fisiche.

La versione viene aggiornata tramite la costante centrale JN_VERSION in index.php; inc/footer.php già usa tale costante e non viene sostituito. La patch comprende sette file; il rollback ripristina i cinque file sostituiti. Nessuna modifica a credenziali, config, quote, database, Cron o worker.

QA locale: 41/41 test automatici, PHP lint 6/6, rendering delle quattro directory 4/4 e integrità ZIP PASS. Il container locale non dispone di cURL né DNS esterno: il fetch RSS/cURL live resta da confermare su AlterVista. Nessun deploy remoto eseguito. Dettaglio: docs/27-RELEASE-5.0.25.md.
