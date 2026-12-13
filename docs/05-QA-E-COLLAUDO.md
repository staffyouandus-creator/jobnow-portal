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

**QA live parziale/bloccato:** il controllo browser del 13/12/2026 mostra la ricerca bloccata dall'errore quota per tutte le fonti. La lista è vuota e non sono presenti card nel DOM; la nuova CTA e la card non possono essere collaudate live finché il blocco quota non viene risolto. La versione frontend attualmente installata non è stata identificata con certezza dal markup osservato. La 5.0.17 è preparata, non installata.

Dettaglio: docs/13-UI-RELEASE-5.0.17.md.
