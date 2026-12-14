# 27 — Release unificata Job Now 5.0.25

**Data:** 14 dicembre 2026  
**Baseline di produzione:** 5.0.24, confermata dall'utente.  
**Stato:** candidato 5.0.25 preparato e QA locale superato; **NON installato su AlterVista**.

## Obiettivo

Una sola release cumulativa full-site che estende Jobicy oltre i primi 100 annunci, aggiunge il board Lever WorkWave accanto a Sysdig e popola dinamicamente le quattro directory esistenti usando gli annunci aggregati e il feed RSS ufficiale Jobicy.

## Modifiche

### 1. Jobicy API — cursor pagination
- Usa nextCursor e hasMore con lo stesso filtro e lo stesso geo=italy.
- Massimo 5 pagine da 100 annunci (fino a 500 per ricerca).
- Cache dei risultati di pagina: 1 ora; stato cursore recuperabile fino a 24 ore.
- Cache limitata a 20 pagine complessive; chiavi separate per query, geografia, count e pagina.
- Il cursore è opaco, conservato solo nella cache privata e mai esposto nella risposta pubblica.
- HTTP 400 su una pagina successiva produce un messaggio di riavvio ricerca.
- jobCount non viene presentato come totale globale.

### 2. Lever — Sysdig + WorkWave
Allowlist rigida dei soli board verificati:
- Sysdig: 37 posting totali, 6 Italy-eligible.
- WorkWave: 16 posting totali, 2 Italy-eligible, entrambi remote.

I due board sono aggregati sotto un unico provider UI «Lever», con cache separata per board e pagina. Le offerte non eleggibili per l'Italia sono escluse. La località originale viene mantenuta internamente per non includere un annuncio remote legato a Verona in una ricerca fisica Milano. Un errore di un board non blocca l'altro né gli altri provider. Tenant Lever non allowlisted rifiutati.

### 3. RSS ufficiale Jobicy
Feed: https://jobicy.com/jobs/feed?geo=italy.

- Refresh server-side massimo una volta ogni ora.
- Cache privata con lock e scrittura atomica; in caso di errore mantiene l'ultima copia valida.
- Parser limitato a RSS 2.0; rifiuta DTD/ENTITY e accetta link HTTPS soltanto da jobicy.com/jobs/.
- Estrae titoli, aziende, date e categorie per le directory.
- Il link del feed è usato per validare la provenienza ma non viene persistito; descrizioni, URL, query utente e aree remote non vengono salvati.
- La pagina directory mostra l'attribuzione e il link al feed ufficiale.

### 4. Quattro directory
- **Ricerche frequenti:** selezione editoriale dai titoli statici, dagli annunci recenti e dal feed Jobicy; la pagina chiarisce che non sono statistiche delle query utente.
- **Parole chiave:** categorie esistenti, titoli/ruoli osservati e categorie/titoli Jobicy.
- **Località:** località fisiche osservate; remote, worldwide, EMEA/APAC/LATAM e paesi generici esclusi.
- **Aziende:** indice privato esistente più aziende Jobicy non duplicate.

Il nuovo indice privato conserva soltanto titoli e località fisiche per 180 giorni, con massimo 1.000 voci per elenco. Non contiene query utente, descrizioni o URL. La cartella ha un file .htaccess dedicato.

### 5. Versionamento e UI
- index.php aggiorna la costante centrale JN_VERSION a 5.0.25.
- inc/footer.php già legge JN_VERSION: non viene sostituito.
- Le quattro rotte e il layout directory sono preservati; sono aggiornati soltanto testi informativi e sezioni dati.
- Nessun CSS o JavaScript modificato.

## File della PATCH-ROOT

1. index.php
2. api/jn-private/runtime.php
3. api/jn-private/aggregate.php
4. api/jn-private/directory-index/.htaccess (nuovo)
5. inc/jn-directory-data.php
6. inc/jn-directory-page.php
7. inc/jn-directory-feed.php (nuovo)

## Rollback

JobNow-5.0.25-ROLLBACK-5.0.24.zip ripristina i cinque file sostituiti: index.php, runtime.php, aggregate.php, jn-directory-data.php, jn-directory-page.php.

I due nuovi file inc/jn-directory-feed.php e api/jn-private/directory-index/.htaccess possono rimanere sul server: la 5.0.24 ripristinata non li richiama. Cache, indice e lock creati dalla 5.0.25 possono rimanere; non effettuare pulizie massive.

## QA

- PHP lint: 6/6 PASS.
- Test automatici: 42/42 PASS.
- Rendering isolato delle quattro directory: 4/4 PASS.
- ZIP patch/rollback: test integrità PASS.
- Verificati cursore opaco, recupero pagina 2, retention cursore 24h, errore cursore scaduto, privacy cursore, allowlist Lever, isolamento errori, filtro Italia/città, parser/cache RSS, fallback stale, merge directory e protezione indice privato.

**Limite ambiente:** il PHP CLI locale non dispone dell'estensione cURL e il container non ha accesso DNS esterno. Le chiamate sono state esercitate con transport injection; il fetch RSS/cURL live deve essere confermato su AlterVista dopo l'installazione. Nessun deploy remoto è stato eseguito.

## Installazione

1. Backup completo ROOT WEB e api/jn-private.
2. Verificare che la versione live sia esattamente 5.0.24.
3. Estrarre la PATCH-ROOT nella ROOT WEB mantenendo i percorsi.
4. Sostituire soltanto i cinque file esistenti e aggiungere i due nuovi file.
5. Trasferire anche il file nascosto api/jn-private/directory-index/.htaccess.
6. Non sovrascrivere configurazioni private, credenziali, quota-state, database, Cron o worker.
7. Verificare footer 5.0.25, ricerca remota, Jobicy pagina 2, provider Lever, quattro directory e responsive desktop/mobile.

Dettagli della roadmap: docs/06-ROADMAP.md; valutazione RSS: docs/11-RSS-FEEDS-AND-PRESET-PAGES.md.
