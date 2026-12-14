# 27 — Release unificata Job Now 5.0.25

**Data:** 14 dicembre 2026  
**Baseline di produzione:** 5.0.24, confermata live tramite meta `jn-version`, footer e file backend caricati dall'utente.  
**Stato:** candidato 5.0.25 preparato e QA locale superato; NON installato su AlterVista.

## Obiettivo

Proseguire dal backend e frontend live 5.0.24 con una release unica e cumulativa che:
1. supera il limite iniziale di 100 annunci Jobicy usando la cursor pagination ufficiale;
2. estende il pilot Lever dal solo board Sysdig al board WorkWave, mantenendo un unico provider UI;
3. isola gli errori per board e per fonte;
4. usa il feed RSS ufficiale Jobicy per arricchire le directory;
5. popola dinamicamente le quattro pagine preset esistenti;
6. sincronizza la versione del footer con la costante centrale `JN_VERSION`.

I file `runtime.php` e `aggregate.php` caricati dall'utente sono stati confrontati con la patch-root 5.0.24: il contenuto coincide dopo normalizzazione CRLF/LF. Costituiscono quindi la base backend della 5.0.25.

## Modifiche incluse

### 1. Jobicy API — cursor pagination

- L'API restituisce al massimo 100 annunci per pagina e usa `nextCursor`/ `hasMore`.
- Il cursore viene passato indietro senza decodifica o modifica, con gli stessi filtri.
- Stato cursore conservato fino a 24 ore; cache dei risultati di pagina per 1 ora.
- Massimo 5 pagine per query, cioè fino a 500 annunci; massimo 4 query recenti nella cache.
- Il cursore è privato e non viene esposto al browser.
- Se il cursore scade, il backend restituisce un errore esplicito che invita a riavviare la ricerca.

### 2. Lever — Sysdig + WorkWave

Allowlist rigida dei soli board verificati:
- Sysdig: 37 posting totali, 6 Italy-eligible, tutti e sei remote.
- WorkWave: 16 posting totali, 2 Italy-eligible, entrambi remote.

I due board sono aggregati sotto un unico provider UI «Lever». I posting non italiani sono esclusi. Le posizioni remote legate a una città specifica, ad esempio Verona, non vengono proposte per una ricerca fisica Milano. Un errore WorkWave non impedisce di mostrare i risultati Sysdig e non blocca gli altri provider.

Picus e InsiderOne non sono inclusi: i probe API effettuati non hanno fornito un board Italia utilizzabile.

### 3. RSS Jobicy

Feed ufficiale:
`https://jobicy.com/jobs/feed?geo=italy`

- RSS 2.0 verificato live.
- Campi letti: titolo, ID, link, data, azienda, area remota, tipologia e categoria.
- Link originale mantenuto; allowlist HTTPS limitata a `jobicy.com/jobs/`.
- DTD/ENTITY rifiutati.
- Nessuna descrizione completa memorizzata.
- Refresh server-side massimo una volta ogni ora; cache precedente mantenuta se il feed non risponde.
- Il campo Jobicy `location` descrive l'eleggibilità remota, non una sede fisica: non viene usato per la directory «Località».

### 4. Quattro directory dinamiche

Il wrapper mantiene integralmente il template statico esistente e aggiunge sezioni dinamiche prima del disclaimer.

| Pagina | Popolamento aggiuntivo |
|---|---|
| Ricerche frequenti | Fino a 24 suggerimenti basati sui titoli degli annunci recenti e Jobicy RSS |
| Parole chiave | Fino a 240 ruoli/titoli osservati negli annunci aggregati e Jobicy RSS |
| Località | Fino a 200 città/località fisiche osservate; remote e aree geografiche generiche escluse |
| Aziende | Catalogo esistente fino a 1.200 aziende, più fino a 100 aziende Jobicy non duplicate |

«Ricerche frequenti» è usato in senso editoriale: non vengono raccolte o memorizzate le query degli utenti e non si dichiarano conteggi di popolarità. L'indice privato aggiuntivo conserva solo titoli e località fisiche per 180 giorni, senza query utente, descrizioni o URL.

### 5. Footer

`inc/footer.php` non viene sostituito. Un wrapper conserva il markup, i link e l'integrazione Iubenda e aggiorna la sola stringa «Job Now v…» usando `JN_VERSION`. La versione centrale diventa 5.0.25.

## File della patch

`JobNow-5.0.25-PATCH-ROOT.zip` contiene sei file:

1. `index.php` — versione 5.0.25 e inclusione dei wrapper directory/footer.
2. `api/jn-private/runtime.php` — cursor Jobicy, allowlist WorkWave e normalizzazione Lever multi-board.
3. `api/jn-private/aggregate.php` — cache cursori, fetch multi-board isolato e indice directory privato.
4. `inc/jn-directory-feed.php` — parser RSS Jobicy, cache oraria e rendering dati directory.
5. `inc/jn-directory-page-v5.0.25.php` — wrapper delle quattro directory.
6. `inc/jn-footer-version-v5.0.25.php` — sincronizzazione della versione footer.

Non sono sostituiti `inc/footer.php`, `inc/jn-directory-page.php`, CSS, JavaScript, icone, `config.php`, credenziali, quota-state, database, Cron o worker email.

## Rollback

`JobNow-5.0.25-ROLLBACK-5.0.24.zip` ripristina i tre file sostituiti della baseline 5.0.24:
- `index.php`
- `api/jn-private/runtime.php`
- `api/jn-private/aggregate.php`

I tre nuovi include file possono rimanere sul server: la 5.0.24 ripristinata non li richiama. I nuovi file cache/indice privati generati dalla 5.0.25 possono rimanere: la 5.0.24 li ignora. Non effettuare cancellazioni massive o pulizie manuali di lock/cache.

## QA

- Backend regression 5.0.18.2: 55/55 PASS.
- Nuovi test 5.0.25: 29/29 PASS.
- PHP lint: 6/6 PASS.
- Node syntax check: PASS.
- Frontend regression: PASS.
- Jobicy API cursor: prima pagina e pagina successiva verificate live.
- Jobicy RSS: feed live e struttura RSS 2.0 verificati.
- WorkWave: HTTP 200, 16 posting, 2 Italia remote.
- Sysdig: filtro Italia verificato con contatore UI Lever 6.

Il PHP locale non dispone dell'estensione cURL: i test PHP usano transport injection; le API esterne sono state verificate separatamente tramite browser live. Nessun deploy PHP su AlterVista è stato eseguito durante la preparazione.

## Procedura installazione

1. Eseguire backup ROOT completo e backup dei file privati.
2. Caricare i sei file della PATCH-ROOT nei percorsi esatti, sostituendo soltanto `index.php`, `runtime.php`, `aggregate.php` e aggiungendo i tre nuovi include.
3. Non modificare o sovrascrivere `config.php`, credenziali, quota-state, database, Cron o worker.
4. Verificare versione footer 5.0.25, le quattro directory, ricerca «Lavoro remoto», pagina 2 Jobicy oltre i primi 100, conteggio Lever e board WorkWave.
5. In caso di regressione, ripristinare i tre file dal rollback 5.0.24 e lasciare intatti i nuovi include/cache non referenziati.

## Gate post-installazione

- [ ] Footer mostra «Job Now v5.0.25».
- [ ] Ricerche frequenti e Parole chiave mostrano le sezioni dinamiche.
- [ ] Località mostra soltanto sedi fisiche, senza etichette remote.
- [ ] Aziende integra le aziende RSS non duplicate.
- [ ] Jobicy carica correttamente la seconda pagina oltre 100.
- [ ] Lever mostra Sysdig e WorkWave come un unico provider.
- [ ] Errore di un board non blocca gli altri provider.
- [ ] Layout responsive desktop/mobile senza regressioni.

