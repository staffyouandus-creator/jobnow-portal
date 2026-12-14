# 26 — Release unificata Job Now 5.0.24: pilot ATS Lever/Sysdig

**Data:** 13 dicembre 2026  
**Baseline:** Job Now 5.0.24, installata e confermata live dall'utente il 14 dicembre 2026.  
**Stato 5.0.24:** installata e confermata in produzione il 14 dicembre 2026; screenshot utente e meta versione live `5.0.24` verificati.

## Obiettivo

Proseguire l'ecosistema fonti di lavoro con un primo connettore ATS board-based, senza introdurre un motore di ricerca globale inesistente e senza chiamate incontrollate a decine di aziende. Il pilot usa esclusivamente il board pubblico Sysdig su Lever.

## Verifica live del board

Endpoint verificato:
`https://api.lever.co/v0/postings/sysdig?mode=json&limit=100`

Probe live del 13/12/2026:
- HTTP 200;
- 37 posting pubblicati restituiti;
- 6 posting con località esplicitamente «Flexible - Italy»;
- 33 posting con `workplaceType=remote` nel campione globale.

La documentazione ufficiale Lever dichiara che i posting in stato `published` sono pubblicamente visibili e possono essere raccolti da terze parti. L'API è per singolo company site, non un indice full-text cross-company. Riferimento: [Lever Postings API](https://github.com/lever/postings-api).

## Implementazione 5.0.24

- Registro runtime: aggiunto provider `lever`.
- Allowlist rigida: unico site consentito `sysdig`; nessun tenant arbitrario da query o configurazione.
- Richiesta server-side HTTPS a `api.lever.co/v0/postings/sysdig`, JSON, `limit=100`, paginazione `skip`.
- Normalizzazione: ID, titolo, azienda Sysdig, località, descrizione, data da timestamp millisecondi, contratto, salario quando disponibile e URL originale `hostedUrl`.
- Sicurezza URL: accettati soltanto host Lever ufficiali e path del board Sysdig.
- Copertura Italia: mantenuti soltanto posting con country IT o località che dichiara esplicitamente Italy/Italia. Le posizioni remote straniere non vengono presentate come offerte eleggibili in Italia.
- Filtro ricerca: l'API Lever non offre ricerca full-text globale; il backend filtra localmente per ruolo e località sul board scaricato.
- Cache: file privato `lever-cache.php`, lock separato, TTL 3600 secondi, scrittura atomica, guard PHP 404 e permessi restrittivi.
- Guardrail locali Lever: `daily_limit=0`, `total_limit=1000`, `min_interval=3` secondi.
- Error isolation: un errore Lever non interrompe CareerJet, Jooble, Adzuna o Jobicy.
- Nessuna credenziale, tabella DB, Cron, worker email o configurazione privata modificata.

## QA locale

- Regressione backend esistente: 55/55 PASS.
- Nuovi test Lever: 22/22 PASS.
- Controlli frontend: 7/7 PASS.
- PHP lint: index.php, runtime.php, aggregate.php — 3/3 PASS.
- Node `--check`: PASS.
- ZIP patch e rollback: PASS.
- SHA-256 dei file di produzione: verificati.

I test deterministici usano fixture e trasporto simulato; non effettuano chiamate live. Il probe API descritto sopra è separato dal QA automatico.

## Contenuto del release kit unico

- `JobNow-5.0.24-PATCH-ROOT.zip`: tre file di produzione aggiornati (index.php, runtime.php, aggregate.php).
- `JobNow-5.0.24-ROLLBACK-5.0.23.zip`: snapshot esatto degli stessi tre file della baseline 5.0.23.
- README, manifest, QA report, SHA-256 e script di regressione.

CSS, JS e icona azienda non cambiano rispetto alla 5.0.23; l'aggiornamento della costante `JN_VERSION` a 5.0.24 aggiorna il cache-busting degli asset esistenti. `config.php`, `quota-state.php`, database, Cron e worker email sono esclusi.

## Gate successivo

La 5.0.24 è stata installata dall'utente e confermata live tramite screenshot del preset remoto, meta versione e file backend caricati. La verifica end-to-end del filtro Sysdig Italia è PASS. La checklist seguente è lo storico gate pre-installazione, ora superato:
1. conteggio Lever nella ricerca «Lavoro remoto»;
2. risultati Sysdig Italia e link originale;
3. esclusione di remote jobs per Giappone/USA/Germania e altre località non italiane;
4. ricerca per keyword reali;
5. isolamento degli errori e regressione delle altre quattro fonti;
6. footer con versione unica 5.0.24.

## Roadmap successiva

- Cursor pagination Jobicy oltre i primi 100 annunci.
- Espansione del registro board Lever soltanto con identificativi verificati da career page ufficiali e test di pertinenza Italia.
- Greenhouse e SmartRecruiters restano bloccati fino alla revisione dei diritti di redistribuzione.
- Indeed resta bloccato fino all'aggiunta dell'utente alla Partner Console e alla conferma di `job-retrieval-service`.
- Landing preset editoriale «Lavoro da remoto» dopo verifica qualità/SEO e regole canonical/noindex.

## Evidenza live — 14 dicembre 2026

L'utente ha fornito uno screenshot della ricerca «Senior Software Engineer». I contatori mostrano CareerJet 20, Jooble 20, Adzuna 20, Jobicy 28, Lever 2; 90 annunci caricati complessivamente. Un nuovo probe live del board Sysdig restituisce HTTP 200, 37 posting totali e 6 con località «Flexible - Italy». Tra questi, esattamente due corrispondono al titolo cercato: «Senior Software Engineer (Monitor Ingestion team)» e «Senior Software Engineer (Platform team)», entrambi `workplaceType=remote`. I link originali Lever restituiti dall'API sono stati verificati. Il conteggio del portale coincide con quello della fonte: QA end-to-end PASS per questa query.

Quella specifica schermata non mostra il footer/versione. La verifica live successiva del 14/12/2026 sulla homepage ha confermato il meta `jn-version=5.0.24` e il footer «Job Now v5.0.24».

## QA live preset «Lavoro remoto» — 14 dicembre 2026

Lo screenshot utente delle 07:59 mostra CareerJet 20, Jooble 20, Adzuna 20, Jobicy 100 e Lever 6; 166 annunci caricati complessivamente e 20 visualizzati. Il probe live del board Sysdig restituisce HTTP 200 e 37 posting; i sei con località «Flexible - Italy» hanno tutti `workplaceType=remote`. Il contatore Lever 6 mostrato dalla UI coincide quindi esattamente con i sei annunci italiani remoti dell'API. Esito PASS per il preset remoto. Il controllo footer/versione è stato verificato live: `Job Now v5.0.24`. Il filtro geografico Sysdig è PASS; l'isolamento errori per board e l'estensione WorkWave sono inclusi nella release candidata 5.0.25.

## Verifica geografica board Sysdig — 14 dicembre 2026

Il probe completo dell'API restituisce 37 posting: 6 con località «Flexible - Italy» e 31 con località non italiana. Le località non italiane comprendono USA, San Francisco, Giappone, Germania, New York City, Danimarca, Regno Unito, Spagna e Serbia; 27 dei 31 sono `workplaceType=remote`. Il portale nel preset «Lavoro remoto» mostra Lever 6, coerente con l'inclusione dei sei posting Italy-eligible e l'esclusione dei posting remoti non italiani. Esito PASS sul board Sysdig. Resta da completare il test d'isolamento errori e la verifica di cache/contatori in caso di errore.

## Installazione e QA live confermati — 14 dicembre 2026

L'utente ha fornito i file backend live `runtime.php` e `aggregate.php`; il loro contenuto coincide con i file 5.0.24 del release kit dopo normalizzazione delle terminazioni di riga. La homepage live espone `<meta name=\"jn-version\" content=\"5.0.24\">` e il footer mostra «Job Now v5.0.24». Lo screenshot del preset remoto mostra CareerJet 20, Jooble 20, Adzuna 20, Jobicy 100 e Lever 6 (166 caricati complessivamente). Il probe Sysdig restituisce 37 posting: 6 «Flexible - Italy» (tutti remote) e 31 località non italiane; il portale mostra soltanto i 6 italiani. Il filtro geografico osservato è PASS.

La release successiva è 5.0.25 e aggiunge il board WorkWave, cursor pagination Jobicy, RSS Jobicy e directory dinamiche; vedere `docs/27-RELEASE-5.0.25.md`.
