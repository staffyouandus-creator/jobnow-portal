# 05 — QA e collaudo

## Livelli di test

### QA locale
- PHP lint su tutti i file PHP modificati.
- JavaScript syntax check.
- Parsing CSS e verifica media query.
- Test strutturali su ID, classi, ordine markup e riferimenti.
- Test unitari per selezione provider, deduplicazione, filtri, distanze e paginazione.
- Test fixture provider senza credenziali reali.
- Verifica ZIP, manifest, rollback e SHA-256.

### Test live
- Pagina risultati desktop e mobile.
- Ricerca con tutte le fonti e combinazioni provider.
- Errori/timeout/rate limit per provider.
- Filtri contratto, orario, azienda, località, fonte, data e distanza.
- Job Alert: form, consenso, double opt-in, conferma, disiscrizione, invio.
- Saved jobs: salva, rimuovi, persistenza.
- Link footer e navbar.
- Verifica log e contatori senza esporre credenziali.

## Test aggregatore 13 dicembre 2026 — hotfix 5.0.16

QA locale eseguito con il runtime estratto dal pacchetto 5.0.14, configurazione fittizia e transport injection. Nessuna chiamata API reale e nessun deploy AlterVista.

### Risultati
- PHP lint su `aggregate.php` e runtime 5.0.14: PASS.
- CareerJet, Jooble e Adzuna normalizzati con fixture: PASS.
- Tutti i provider disponibili, payload e ordinamento: PASS.
- Provider Adzuna HTTP 503 isolato, risultati CareerJet/Jooble mantenuti e `partial=true`: PASS.
- Paginazione `has_next` propagata: PASS.
- `daily_limit=0` continua a consentire richieste con runtime 5.0.14: PASS.
- URL equivalenti dopo rimozione parametri tracking: deduplicati: PASS.
- URL differenti con fingerprint titolo/azienda/località e descrizioni coerenti: deduplicati; link di entrambe le fonti mantenuti: PASS.
- Stesso titolo/azienda/località ma descrizioni incompatibili: non fusi: PASS.
- Due annunci dello stesso provider con URL diversi: non fusi dal fingerprint: PASS.
- `source_count` conta le fonti distinte e gli URL originali restano in `sources`: PASS.
- Metriche: fixture con 4 record grezzi, 2 validi, 2 non validi, 1 unico e 1 duplicato: PASS.
- Invarianti `raw_count = valid_count + invalid_count` e `valid_count = unique_count + duplicates_removed`: PASS.
- Limite totale raggiunto: messaggio aggregato non dichiara erroneamente un limite giornaliero: PASS.
- ZIP patch/rollback: percorso interno verificato; il patch ZIP contiene soltanto `api/jn-private/aggregate.php`: PASS.
- SHA-256, manifest e release kit verificati: PASS.

### Stato
<badge color="success">QA locale superato</badge>

**Non ancora verificato:** installazione su AlterVista, comportamento live dei tre provider, tempi reali, OPcache e compatibilità con eventuali differenze tra il file live e il sorgente caricato.

## Test footer 13 dicembre 2026
È stata eseguita una sessione browser automatizzata sulla pagina:
https://jobnow.altervista.org/IT/Milano

I quattro link nella colonna "Cerca lavoro" sono stati cliccati e hanno navigato correttamente:
- Ricerche frequenti → https://jobnow.altervista.org/ricerche-frequenti/
- Offerte di lavoro per parola chiave → https://jobnow.altervista.org/parole-chiave/
- Offerte di lavoro per luogo → https://jobnow.altervista.org/localita/
- Offerte di lavoro per azienda → https://jobnow.altervista.org/aziende/

Il test non chiude la segnalazione dell'utente, perché il problema non è stato riprodotto nell'ambiente automatizzato.


## Collaudo live 13 dicembre 2026 — patch backend 5.0.16

L'utente ha confermato l'installazione su AlterVista. È stata eseguita una sessione browser pubblica su https://jobnow.altervista.org/IT/Milano/#jobresults.

**Esito: FAIL.** La pagina si apre e form/toolbar sono visibili, ma la ricerca mostra: «Non è stato possibile completare la ricerca. Il limite di richieste configurato per tutte le fonti pubbliche è stato raggiunto. Verifica i contatori e i limiti impostati.» CareerJet, Jooble e Adzuna sono tutte non disponibili; nessun annuncio o conteggio viene restituito. Il pulsante Cerca e Riprova non risolve il problema. I moduli Saved Jobs e Job Alert sono presenti; Job Alert non è stato attivato.

Il test browser non permette di identificare da solo la causa esatta della quota. Non è stato eseguito alcun intervento su configurazione, contatori, runtime, credenziali o provider. Dettaglio: docs/12-QA-LIVE-5.0.16.md.

  
## QA locale release frontend 5.0.17 — 13 dicembre 2026

- PHP lint su index.php, inc/footer.php e inc/jn-search-results-v5.php: PASS.
- Node.js syntax check su assets/js/jn-aggregate-search.js: PASS.
- Parsing CSS con tinycss2 e parentesi graffe bilanciate: PASS.
- Rendering PHP fixture Milano: breadcrumb nella colonna centrale, link gerarchici e aria-current=page; sezione percorso rimossa dalla sidebar: PASS.
- Rendering PHP footer: «Job Now v5.0.17» presente: PASS.
- Controlli statici: jn5-job-card-links assente da JS/CSS; link correlati rimossi; toggle descrizione conservato: PASS.
- Cache-busting CSS/JS e footer alimentati dalla stessa costante JN_VERSION: PASS.
- ZIP patch e rollback verificati; manifest e SHA-256 generati: PASS.

**QA live al momento della preparazione:** il controllo browser del 13/12/2026 mostrava la ricerca bloccata dall'errore quota per tutte le fonti; la nuova CTA e le card non erano quindi verificabili. Successivamente l'utente ha confermato l'installazione di 5.0.16 e 5.0.17 e riferisce che entrambe sembrano funzionare correttamente. Non è stato eseguito un nuovo test browser indipendente dopo tale conferma.

Dettaglio: docs/13-UI-RELEASE-5.0.17.md.


## Aggiornamento QA utente — 13 dicembre 2026

L'utente comunica che la 5.0.16 backend e la 5.0.17 frontend sono installate su AlterVista e «sembra funzioni tutto correttamente». Registrare come conferma funzionale dell'utente, non come esito di un nuovo collaudo browser autonomo. Il precedente errore quota resta nel log storico; non è stata determinata la sua causa radice. Da completare quando utile: retest indipendente post-installazione, verifica card/CTA, breadcrumb, footer versione e responsive desktop/mobile.


## QA locale release frontend 5.0.18 — 13 dicembre 2026

- PHP lint su `index.php` e `inc/jn-search-results-v5.php`: PASS.
- Node syntax check su `assets/js/jn-distance-core.js` e `assets/js/jn-aggregate-search.js`: PASS.
- Test unitari core: risoluzione comuni, disambiguazione provincia/regione, località generiche/ambigue, coordinate invalide e Haversine: PASS.
- Fixture Milano: Sesto San Giovanni 8,27 km; Monza 14,60 km; Bergamo 44,97 km. Verificate le soglie 8/16, 26 e 40/80 km: PASS.
- PHP fixture: sei raggi, pulsante GPS, stato accessibile e caricamento del core prima dell'aggregatore: PASS.
- Parsing CSS con tinycss2, parentesi bilanciate e regola mobile: PASS.
- Dataset CDN fissato al commit `29b70c017f63f9f101606befb88bb6e1996bb7ec`: fetch verificato; JSON valido, 7.893 record, licenza CC BY 4.0 e metadati trasformazione: PASS.
- Nessun file backend, provider, API, quote, pacing, token, DB, Cron o worker email modificato: PASS.

**QA live storico:** la 5.0.18 è stata installata secondo conferma utente; l'utente ha successivamente confermato il corretto funzionamento della baseline 5.0.21. Resta utile un retest indipendente desktop/mobile e dei casi geografici.

Dettaglio: `docs/14-GEO-DISTANCE-5.0.18.md`.


## Conferma funzionale utente — release 5.0.21

Dopo l'installazione della 5.0.21 su AlterVista, l'utente comunica: «Adesso funziona tutto correttamente».

La conferma chiude sul piano operativo utente le segnalazioni relative a:
- navigazione delle quattro directory nella colonna footer «Cerca lavoro»;
- integrazione dei link Privacy Policy e Cookie Policy con il nuovo identificativo Iubenda `67725681` e loader condiviso;
- visualizzazione della versione aggiornata nel footer;
- nuove icone gialle SVG per data di pubblicazione e compenso/RAL;
- caricamento progressivo di 20 annunci per clic, incluso cumulativamente;
- mantenimento del filtro geografico Haversine.

**Classificazione:** conferma funzionale dell'utente su produzione. Non equivale a un nuovo test browser autonomo né a un test responsive completo, che non vengono dichiarati eseguiti in questa sessione.


## QA locale release frontend 5.0.22 — 13 dicembre 2026

- PHP lint su `index.php`: PASS.
- Node syntax check su `assets/js/jn-aggregate-search.js`: PASS.
- Test deterministici per `$[dsDettaglio]`, `$[TitleCorpo]`, `{{TitleCorpo}}` e `[[Dettaglio]]`: PASS.
- Descrizione composta soltanto da placeholder: restituisce stringa vuota e non genera un paragrafo: PASS.
- Test di preservazione di descrizioni normali e stringhe legittime `${HOME}` / `{codice}`: PASS.
- Verifica statica dell'uso di `jn-time.svg` per `job.contract`: PASS.
- Verifica rimozione «Aggiornato:» al rendering iniziale e al refresh dei tempi relativi: PASS.
- Verifica che le icone gialle data e RAL restino invariate: PASS.
- Verifica regola CSS 14×14 per l'icona contratto: PASS.
- Verifica versione `JN_VERSION=5.0.22`: PASS.

**Limiti del QA:** il browser di verifica non ha restituito il contenuto SVG né le dimensioni naturali della URL fornita per `jn-time.svg`; il riferimento viene usato tramite `iconBase`, ma la resa visiva va verificata dopo l'installazione. QA live su AlterVista: PENDING.

Il pacchetto include patch ROOT, rollback 5.0.21, istruzioni, manifest, checksum e test deterministico. La patch è frontend-only e non modifica il backend 5.0.16.


## QA locale backend 5.0.17 — pilot Jobicy — 13 dicembre 2026

### Probe esterno API
- Endpoint: `https://jobicy.com/api/jobs?count=100&geo=italy`.
- Risposta JSON valida, `success=true`, 100 record.
- Dimensione risposta campione: circa 759 KB, inferiore al limite di 2 MB dell'aggregatore.
- Campi verificati: `id`, `url`, `jobTitle`, `companyName`, `jobType`, `jobGeo`, `jobExcerpt`, `jobDescription`, `pubDate`, `expiryDate`, `salaryMin`, `salaryMax`, `salaryCurrency`, `salaryPeriod`.
- Distribuzione campione: 13 `Italy`, 26 `Anywhere`, 25 `Europe`, altri multi-paese.

### Test deterministici
- 30 test PHP PASS.
- Jobicy attivato dal default pubblico senza modificare la configurazione privata; nessuna credenziale richiesta.
- Normalizzazione titolo, azienda, descrizione, data, tipologia, località remota, salario e URL originale: PASS.
- Host allowlist HTTPS e rifiuto URL esterni/non HTTPS: PASS.
- Esclusione annunci con `expiryDate` trascorsa: PASS.
- `Full-Time` → `Tempo pieno`, `Part-Time` → `Part time`, `Internship` → `Tirocinio`: PASS.
- Cache TTL 3600 secondi, condivisa tra ricerche di comuni diversi per la stessa keyword, chiave che preserva punteggiatura C#/C++: PASS.
- Cache file PHP con guard 404, lock e scrittura atomica: PASS.
- Pacing Jobicy 1 secondo; limiti locali daily/total non applicati a Jobicy: PASS.
- Limiti esistenti di Jooble ancora applicati: PASS.
- Normalizzazione CareerJet, Jooble e Adzuna invariata: PASS.
- Transport injection e contratto aggregatore: PASS.
- Provider Jobicy presente dinamicamente nello status: PASS.
- Buffer massimo 100 record; `nextCursor` non viene simulato: PASS.
- PHP lint su runtime, aggregatore e test: PASS.

### Limiti e stato
Il PHP locale non dispone dell'estensione cURL; l'integrazione è stata verificata con transport injection. L'endpoint Jobicy è stato verificato esternamente, ma non tramite PHP/AlterVista.

**QA live:** PENDING installazione backend 5.0.17 su AlterVista. Verificare badge Jobicy, offerte remote, link originale, filtro Distanza, cache e caricamento progressivo 20-per-clic.

Il sorgente backend privato non viene pubblicato su GitHub. Dettagli: `docs/19-BACKEND-5.0.17-JOBICY.md`.

## QA locale backend 5.0.18 — API Recovery & Search Relevance — 13 dicembre 2026

- PHP lint su runtime.php, aggregate.php e QA script: PASS.
- Policy effettiva CareerJet/Jooble/Adzuna: daily_limit=0, total_limit=1000, min_interval=3: PASS.
- Conservazione mode e credenziali dal config privato: PASS.
- Contatori esistenti CareerJet 446, Jooble 507, Adzuna 255 incrementati senza reset: PASS.
- Blocco al totale 1.000 e enforcement di un eventuale limite giornaliero positivo: PASS.
- Pacing a +1 secondo bloccato e +3 secondi consentito: PASS.
- Jobicy mantiene il proprio pacing di 1 secondo; HTTP 429 esterno continua a essere restituito come errore: PASS.
- Jobicy escluso dalle ricerche per città fisica e incluso per ricerche remote, generiche e Italia-wide: PASS.
- Aggregatore con trasporto simulato: tre provider location-aware per città e quattro provider per ricerca remote: PASS.
- 43 test deterministici complessivi superati.

Nessuna chiamata reale ai provider, nessun deploy e nessun collaudo browser live eseguiti. Il QA live resta pendente dopo l'installazione su AlterVista.

Dettaglio: `docs/20-BACKEND-5.0.18-API-RECOVERY.md`.

## QA backend hotfix 5.0.18.1 — Jobicy remote query — 13 dicembre 2026

- PHP lint su runtime.php: PASS.
- 49 test deterministici complessivi PASS, inclusi i 43 test della 5.0.18 e sei nuovi casi di costruzione della richiesta Jobicy.
- «Lavoro remoto», «Lavoro da remoto» e «Lavoro» sintetico: nessun parametro `tag`.
- «Sviluppatore remoto»: `tag=Sviluppatore`.
- «Lavoro remoto marketing»: `tag=marketing`.
- Keyword reale «marketing»: preservata senza modifiche.
- Policy quote 5.0.18, contatori senza reset, pacing, HTTP 429 e fan-out geografico: regressione PASS.
- Pacchetto release, rollback 5.0.18, manifest e checksum verificati.

Nessuna chiamata API reale; nessun deploy o QA live 5.0.18.1 eseguito. I test usano transport e risposte simulate.

## QA backend 5.0.18.2 — Jobicy cache invalidation — 13 dicembre 2026

- PHP lint su runtime.php, aggregate.php e QA script: PASS.
- 55 test deterministici PASS.
- Namespace cache v2 differente dalla chiave legacy 5.0.18/5.0.18.1: PASS.
- Fixture di cache con risposta vuota legacy: la nuova chiave non la riutilizza: PASS.
- Nuova risposta Jobicy non vuota memorizzata e riletta dalla cache v2: PASS.
- Ricerca sintetica «Lavoro remoto» non invia `tag`: PASS.
- Ricerca generica «Lavoro remoto» include Jobicy nel fan-out: PASS.
- Keyword di ruolo/skill reali preservate: PASS.
- Regressione quote, contatori, pacing, HTTP 429 e filtro città: PASS.

La patch è cumulativa: runtime.php include il fix 5.0.18.1 e aggregate.php introduce la chiave cache v2. Il rollback ripristina entrambi i file backend 5.0.18.

Nessuna chiamata API reale; nessun deploy 5.0.18.2 e nessun QA live eseguiti.

## QA release unificata 5.0.24 — pilot Lever/Sysdig (13 dicembre 2026)

- Regressione backend preesistente: 55/55 test PASS.
- Nuovi test Lever: 22/22 PASS (allowlist Sysdig, request HTTPS/JSON, limit/skip, normalizzazione, filtro Italia, remote intent, cache/TTL, pacing, error isolation).
- Controlli frontend: 7/7 PASS (descrizioni, icone metadati, icona azienda, versione unica e cache-busting).
- PHP lint: index.php, runtime.php, aggregate.php — 3/3 PASS.
- Node `--check`: PASS.
- ZIP patch/rollback e SHA-256: PASS.

Probe live separato: `https://api.lever.co/v0/postings/sysdig?mode=json&limit=100` ha restituito HTTP 200, 37 posting, 6 Italy-eligible e 33 con workplaceType remote nel totale globale. Il probe non equivale a QA live sul portale. La 5.0.24 è preparata ma non installata; installazione e collaudo AlterVista pendenti.

## QA live Lever — 14 dicembre 2026

- Ricerca sul portale: «Senior Software Engineer».
- Contatori UI: CareerJet 20, Jooble 20, Adzuna 20, Jobicy 28, Lever 2; 90 caricati complessivamente.
- Probe live `api.lever.co/v0/postings/sysdig?mode=json&limit=100`: HTTP 200, 37 posting totali, 6 Italy-eligible.
- Corrispondenze esatte per titolo nella popolazione Italy-eligible: 2, entrambe `workplaceType=remote`, località `Flexible - Italy`.
- Titoli: «Senior Software Engineer (Monitor Ingestion team)»; «Senior Software Engineer (Platform team)».
- I due link originali Lever sono validi e coerenti con i posting restituiti dall'API.
- Esito: PASS end-to-end per query ruolo e conteggio Lever. La versione nel footer non è visibile nello screenshot. Ricerche remote/località, isolamento errori e test cache/contatori restano da completare.

## QA live Lever — preset «Lavoro remoto» — 14 dicembre 2026, ore 07:59

- Screenshot del portale: CareerJet 20, Jooble 20, Adzuna 20, Jobicy 100, Lever 6.
- Totale UI: 166 annunci caricati, 20 visualizzati.
- Probe live API Lever Sysdig: HTTP 200, 37 posting totali.
- Annunci con località esplicita «Flexible - Italy»: 6.
- `workplaceType` per tutti e sei gli annunci italiani: `remote`.
- Esito: PASS. Il conteggio Lever della UI (6) coincide con il numero di posting Sysdig Italia remoti restituiti dall'API.
- Non ancora verificati: esclusione esplicita dei posting remote non italiani, isolamento degli errori, cache/contatori sotto errore e footer/versione live.

## QA geografico Lever — board Sysdig — 14 dicembre 2026

- Posting API totali: 37.
- Località «Flexible - Italy»: 6.
- Località non italiane: 31, incluse Flexible - USA (14), San Francisco (4), Flexible - Japan (2), Flexible - Germany (2), New York City (2), Flexible - Denmark (1), Flexible - United Kingdom (1), Flexible, Spain (2), Flexible - Serbia (3).
- Dei 31 posting non italiani, 27 sono marcati `workplaceType=remote`.
- Il preset remoto sul portale mostra Lever 6, corrispondenti ai soli sei posting Italy-eligible.
- Esito PASS per la distribuzione osservata e per il filtro geografico Sysdig; il conteggio non include i posting remote con località non italiana.
- Isolamento errori, cache/contatori sotto errore e footer/versione restano da verificare.

## QA locale release unificata 5.0.25 — 14 dicembre 2026

### Baseline e sorgenti
- I file backend caricati dall'utente (`runtime.php`, `aggregate.php`) coincidono con i sorgenti della patch-root 5.0.24 dopo normalizzazione CRLF/LF: PASS.
- Homepage live verificata: meta `jn-version=5.0.24`; footer «Job Now v5.0.24»: PASS per la baseline.

### Verifiche esterne
- Jobicy API `count=1&geo=italy`: risposta JSON con `hasMore` e `nextCursor`; seconda pagina recuperata usando il cursore restituito: PASS.
- Jobicy RSS `jobs/feed?geo=italy`: feed RSS 2.0 live, campi `job_listing:location`, `job_type`, `category`, `company`, link originale: PASS.
- WorkWave Lever: HTTP 200, 16 posting totali, 2 Italy-eligible, entrambi remote: PASS.
- Sysdig Lever: 37 posting, 6 «Flexible - Italy», 31 località non italiane (27 remote); UI 5.0.24 mostra Lever 6: PASS.

### Test locali
- Backend regressione 5.0.18.2: 55/55 PASS.
- Nuovi test 5.0.25: 29/29 PASS, inclusi cursor page 1/2, expiry, WorkWave Italy-only, remote city scope, isolamento errori board, aggregatore parziale, indice directory, parser RSS, throttle orario, stale-cache-on-failure, wrapper directory e footer.
- PHP lint su `index.php`, `runtime.php`, `aggregate.php`, `jn-directory-feed.php`, `jn-directory-page-v5.0.25.php`, `jn-footer-version-v5.0.25.php`: 6/6 PASS.
- Node `--check` su aggregatore JS: PASS.
- Frontend regression: descrizioni, icone, metadati, cache-busting, wrapper directory/footer e versione 5.0.25: PASS.

### Limiti
- Il PHP locale non dispone di cURL; i test PHP usano transport injection. Le API esterne sono state verificate separatamente tramite browser live. Non è stato eseguito alcun deploy PHP su AlterVista.
- La 5.0.25 è un candidato preparato, NON installato. Restano da eseguire dopo l'installazione: paginazione Jobicy oltre 100 sul portale, WorkWave live nel conteggio Lever, quattro directory dinamiche, footer 5.0.25, responsive e isolamento errori reale.
