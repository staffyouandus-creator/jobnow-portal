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
Priorità: alta. Stato: API dichiarate approvate dall'utente; documentazione tecnica non ancora acquisita.

Raccogliere documentazione, scope, auth, quote, policy, schema e sandbox. Implementare adapter indipendente e non pubblicare segreti.

## JN-004 — Altre fonti
Priorità: media. Stato: ricerca e valutazione.

Candidati da valutare con API/feed autorizzati, copertura Italia, licenza, costo, quota, qualità e attribution. Nessuno è ancora approvato per implementazione.

## JN-005 — Caricamento progressivo 20 annunci
Priorità: media. Stato: da sviluppare.

Pulsante "Carica altri 20 annunci", conteggio caricati/visualizzati, deduplicazione e ordinamento globale. Evitare nuove richieste ai provider a ogni click.

## JN-006 — QA live 5.0.15
Priorità: alta. Stato: installazione non confermata.

Verificare versione CSS/JS e markup live, quindi testare conteggio provider e multi-select su desktop/mobile.

## JN-007 — Quote locali e runtime aggregatore
Priorità: alta. Stato: audit end-to-end incompleto.

Verificare jn_reserve() e ogni eventuale secondo controllo nell'orchestratore. Daily limit locale disattivabile; pacing e quote esterne intatti; limiti totali mantenuti secondo configurazione.

## JN-008 — Job Alert e notifiche
Priorità: media. Stato: UI presente, QA end-to-end incompleto.

Verificare double opt-in, invio worker, Cron, disiscrizione e Web Push separatamente.

## JN-009 — Accesso LinkedIn
Priorità: media. Stato: non idoneo all'aggregazione ordinaria sulla base dei termini/API consultati.

Le API ufficiali individuate sono orientate alla pubblicazione/gestione annunci verso LinkedIn, non al recupero del catalogo per un aggregatore esterno. I termini API vietano scraping e commistione non autorizzata con dati di terze parti. Nessuno sviluppo scraping. Rivalutare solo con accordo scritto esplicito che autorizzi ricerca e aggregazione in Job Now.

## JN-010 — Accesso Monster
Priorità: media. Stato: partnership da esplorare.

Le guide API pubbliche sono orientate a job posting verso Monster, Easy Apply e candidate search; non è stata individuata una API pubblica per estrarre annunci Monster. I termini vietano data mining e aggregazione/copia salvo autorizzazione. Contattare platformpartners@monster.com per verificare eventuale feed in uscita/licenza per job board terzi.

## JN-011 — InfoJobs Italia
Priorità: chiusa/esclusa. Stato: piattaforma italiana cessata il 31/12/2025.

Non pianificare integrazione come fonte italiana. L'API documentata per InfoJobs Spagna è distinta e non fornisce il catalogo italiano.

## JN-012 — Glassdoor
Priorità: bassa. Stato: non disponibile per nuova integrazione API sulla base delle informazioni attuali.

Non usare endpoint legacy o scraping. Rivalutare solo con feed/licenza autorizzata e conferma contrattuale.
