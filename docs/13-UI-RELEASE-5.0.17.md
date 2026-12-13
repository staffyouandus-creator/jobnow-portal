# 13 — Release UI 5.0.17

**Data:** 13 dicembre 2026  
**Tipo:** patch frontend incrementale e cumulativa  
**Baseline supportate:** frontend 5.0.14 o 5.0.15  
**Backend:** la 5.0.16 resta invariata e non viene inclusa.

## Stato

Pacchetto 5.0.17 preparato e QA locale superato. Non installato su AlterVista; nessun deploy remoto eseguito.

La 5.0.15 frontend non risultava confermata installata. Per evitare un passaggio intermedio, la 5.0.17 include cumulativamente le modifiche 5.0.15 (conteggio provider e filtro Fonte multi-selezione) oltre alle modifiche UI descritte qui.

## Modifiche

### Card annunci
- Rimossi i link correlati «Offerte simili per…» e «Altre offerte a…».
- Rimossa la classe `jn5-job-card-links`.
- Il controllo di espansione «Altro… / Mostra meno» per descrizioni lunghe resta disponibile con wrapper `jn5-job-description-more`.
- CTA primaria `jn5-job-open`: «Vai all'offerta di lavoro ↗».
- URL originale, apertura in nuova scheda, rel di sicurezza e badge delle fonti preservati.

### Sidebar destra
- `jn5-saved-rail-heading` uniformato allo stile di `jn5-alert-rail-heading`: colore, tipografia, spaziatura, allineamento e ingombro icona.
- Contatore e pulsante «Mostra annunci salvati» invariati.

### Breadcrumb località
- `jn5-location-hierarchy` spostato dalla sidebar sinistra all'inizio della colonna centrale risultati.
- Markup semantico `nav`, `aria-label="Percorso geografico"` e `aria-current="page"` sulla località corrente.
- Link di gerarchia continuano a mantenere l'eventuale parola chiave nella ricerca.
- Breadcrumb non mostrata se la ricerca non ha una località.
- Rimossa la sezione duplicata «Percorso località» dalla sidebar.

### Versione footer
- Unica costante `JN_VERSION` definita in `index.php`, valore `5.0.17`.
- Cache-busting CSS e JS derivato dalla stessa costante.
- Footer: dicitura discreta «Job Now v5.0.17» accanto al copyright, 11 px circa, colore secondario, senza nuova riga o colonna.
- Aggiunto meta tecnico `jn-version` per facilitare la verifica della versione live.

## File inclusi

1. `index.php`
2. `inc/jn-search-results-v5.php`
3. `assets/css/jn-home-v5.css`
4. `assets/js/jn-aggregate-search.js`
5. `inc/footer.php`

Nessun file sotto `api/jn-private/` è incluso. La patch non cambia aggregatore, runtime, credenziali, quote, pacing, contatori, database, Cron o worker email.

## QA locale

- PHP lint su tutti e tre i file PHP: PASS.
- Node.js syntax check sul JavaScript: PASS.
- CSS parsing con tinycss2 e bilanciamento parentesi graffe: PASS.
- Rendering PHP della pagina risultati con fixture Milano: breadcrumb nella colonna centrale, link gerarchici e aria-current corretti; sezione sidebar rimossa: PASS.
- Rendering PHP footer: «Job Now v5.0.17» presente: PASS.
- Controlli statici: classe `jn5-job-card-links` assente da JS/CSS; link correlati rimossi; toggle descrizione conservato: PASS.
- Cache-busting CSS/JS e footer leggono la stessa costante: PASS.
- ZIP patch e rollback testati; manifest e checksum generati: PASS.

## QA live e limiti

Il controllo browser pubblico del 13/12/2026 continua a mostrare un errore quota per tutte le fonti pubbliche. La lista `jn5-job-list` è vuota e non sono presenti card nel DOM: il comportamento live della nuova CTA e della card non può quindi essere confermato fino al ripristino delle fonti.

Il browser non ha esposto un identificativo certo della versione frontend: non sono stati rilevati meta/version marker né query string cache-busting sugli asset locali osservati. La struttura DOM dei blocchi `jn5-location-hierarchy`, `jn5-saved-rail-heading` e `jn5-alert-rail-heading` è stata osservata, ma prima del deploy va comunque verificata la corrispondenza dei file live con una delle baseline supportate.

## Installazione e rollback

Prima di installare:
1. Backup completo della ROOT WEB.
2. Verificare che il frontend corrisponda a 5.0.14 o 5.0.15.
3. Caricare soltanto i cinque file elencati nel manifest.
4. Non sovrascrivere file backend o dati privati.

Rollback:
- usare il pacchetto rollback 5.0.14 se quella era la baseline;
- usare il pacchetto rollback 5.0.15 se quella era la baseline;
- in caso di dubbio ripristinare il backup completo eseguito prima dell'installazione.

**Stato al momento della preparazione:** 5.0.17 preparata, QA locale PASS; QA live parziale/bloccato dal precedente errore quota, installazione non ancora confermata in quel momento.

## Aggiornamento installazione — 13 dicembre 2026

L'utente ha successivamente confermato che la 5.0.17 è stata installata su AlterVista e che, insieme alla 5.0.16 backend, sembra funzionare correttamente. La precedente indisponibilità delle fonti non è stata riferita dall'utente dopo l'installazione. Non è stato eseguito un nuovo test browser indipendente dopo tale conferma: il risultato viene quindi registrato come conferma funzionale dell'utente, non come QA live autonomo.

Le modifiche incluse restano: CTA «Vai all'offerta di lavoro», rimozione link correlati, heading rail uniformati, breadcrumb località nella colonna centrale e versione discreta nel footer alimentata da JN_VERSION.
