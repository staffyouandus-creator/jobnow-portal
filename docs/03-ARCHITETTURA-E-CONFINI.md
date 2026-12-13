# 03 — Architettura e confini tecnici

**Stato produzione confermato dall'utente:** Job Now 5.0.23, release full-site unica, installata e riferita come funzionante. Il candidato 5.0.24 aggiunge il pilot Lever/Sysdig; non è ancora installato.

## Architettura funzionale nota

- Frontend PHP/CSS/JavaScript ospitato su AlterVista.
- Endpoint aggregato `api/jn-aggregate-search.php` per coordinare provider di offerte.
- Endpoint singolo provider `api/jn-search.php`.
- Runtime privato `api/jn-private/runtime.php` con configurazione provider e stato quote/contatori.
- Normalizzazione dei record provider in uno schema comune.
- Deduplicazione e ordinamento dei risultati nell'orchestratore privato.
- Componenti frontend per form ricerca, geolocalizzazione, filtri, annunci salvati e Job Alert.
- Servizi separati per email/worker/Cron e Web Push, da mantenere isolati dagli interventi puramente UI.

## Audit del runtime 5.0.14

Il runtime incluso nella patch 5.0.14 implementa:
- `jn_config()`: unione dei default con configurazione privata tramite `array_replace_recursive`;
- `jn_registry()`: registro statico CareerJet, Jooble e Adzuna nella baseline; il backend 5.0.17 aggiunge Jobicy;
- `jn_ready()`: verifica credenziali per provider;
- `jn_request()`: costruzione della richiesta API;
- `jn_normalize()`: conversione della risposta provider nello schema comune;
- `jn_search()`: attivazione, validazione, quota/pacing, trasporto e normalizzazione.

Il formato normalizzato comprende provider, id, title, company, location, description, date, date_type, contract e url; alcuni provider possono restituire anche salary.

## Audit dell'aggregatore recuperato

Il file originale `api/jn-private/aggregate.php` è stato ricevuto e verificato:
- `jn_aggregate_search()` itera il registro runtime e usa solo provider in modalità `public`;
- il percorso live prepara le richieste e usa cURL Multi, con timeout, limite di risposta e verifica TLS;
- il percorso con transport injection consente test deterministici;
- gli errori sono isolati per provider e il payload include stato fonti, conteggi, paginazione e flag partial;
- la deduplicazione effettiva è basata su URL normalizzato; il fallback fingerprint titolo/azienda/località è irraggiungibile per i record ammessi, perché quelli senza URL valido vengono scartati prima;
- `duplicates_removed` può sovrastimare i duplicati perché sottrae gli annunci unici da tutti i record grezzi, inclusi quelli eventualmente scartati;
- il messaggio `quota_limit` parla di limite giornaliero anche se il runtime 5.0.14 disattiva il limite giornaliero locale e conserva il limite totale;
- l'indice aziende persistente contiene nomi osservati, non identificativi ATS verificati.

Il file passa `php -l`. Test con fixture hanno verificato l'isolamento di un provider in errore e riprodotto la mancata deduplicazione quando due fonti restituiscono lo stesso annuncio con URL differenti. Il sorgente privato non è stato caricato nel repository pubblico.

L'aggregatore non richiede una riscrittura completa per aggiungere una fonte globale semplice, ma il runtime resta hard-coded per provider in `jn_registry()`, `jn_ready()`, `jn_request()` e `jn_normalize()`. Gli ATS board-based richiedono inoltre fan-out su più aziende, da progettare senza eseguire richieste incontrollate a ogni ricerca.

## Baseline e configurazione privata

- Baseline produzione: Job Now 5.0.23 full-site, secondo conferma utente.
- Backend 5.0.16 ha aggiornato l'aggregatore; runtime/configurazione privata restano fuori dal pacchetto pubblico.
- Il backend 5.0.17 è la baseline storica che ha introdotto Jobicy; il fix del filtro remoto è incluso nella 5.0.23 installata.
- Il frontend 5.0.22 è assorbito nella baseline full-site 5.0.23.
- La configurazione privata `api/jn-private/config.php` contiene credenziali e non deve essere pubblicata o sovrascritta.

I valori effettivi di quote, limiti locali e pacing dei provider esistenti sono definiti nella configurazione privata e non vanno dedotti dai default pubblici. Il backend 5.0.17 applica a Jobicy un pacing specifico di almeno un secondo e non impone un cap locale daily/total a quel provider; le impostazioni degli altri provider restano invariate.

## Confini obbligatori

Per problemi di presentazione non modificare API dei provider, credenziali o token, quote esterne, pacing e intervalli minimi, database, Cron, worker email o autenticazione.

Ogni modifica backend deve avere una motivazione funzionale precisa, audit del flusso, test isolati e rollback.

## Contratto dati normalizzato proposto

Ogni provider adapter dovrebbe restituire un record con campi equivalenti a:
- provider/source ID;
- external job ID;
- titolo;
- azienda;
- località testuale;
- indirizzo/area quando disponibile;
- coordinate lat/lon solo se fornite da fonte affidabile o geocoder autorizzato;
- descrizione/estratto;
- URL originale;
- data pubblicazione;
- tipo contratto;
- modalità lavoro;
- categoria;
- metadati di attribuzione e termini d'uso.

Non introdurre coordinate derivate da testo senza un livello di confidenza e una provenienza tracciabile.

## Provider adapter e registry

Ogni provider deve essere isolato e avere:
1. identificativo stabile e label;
2. modalità off/test/public;
3. capability dichiarate (ricerca globale o per board, paginazione, filtri);
4. configurazione e credenziali fuori dal repository pubblico;
5. verifica readiness e permessi;
6. validazione input;
7. chiamata API con timeout e pacing;
8. normalizzazione schema;
9. gestione errori/rate limit;
10. attribuzione e link originale;
11. contatori e logging senza segreti;
12. test fixture senza chiamate live.

La refactorizzazione del runtime deve preservare il contratto dei tre provider esistenti. La correzione della deduplicazione va testata prima di introdurre ulteriori fonti, per non amplificare annunci ripetuti.

## Quote e pacing
- Distinguere quota locale applicativa da quota imposta dal provider.
- Un limite locale disattivato non significa aggirare limiti esterni.
- Mantenere il pacing per provider e i contatori di consumo.
- Mantenere i limiti totali configurati finché non esiste una decisione esplicita e un'analisi di rischio.
- Registrare chiaramente la causa del blocco: quota locale, quota totale, rate limit remoto, timeout, credenziali o errore provider.

## Geolocalizzazione
- La geolocalizzazione browser attuale ricava la località da coordinate GPS mediante reverse geocoding BigDataCloud.
- Nel flusso osservato, il payload di ricerca usa la località testuale e non conserva latitudine/longitudine.
- Per il filtro a raggio occorre propagare coordinate di origine, risolvere coordinate delle località annuncio e calcolare la distanza.
- Preferire dataset geografico locale dei comuni italiani o geocoder conforme ai termini d'uso; documentare fonte, licenza, aggiornamento e copertura.
- Evitare dipendenza da geocoding ripetuto a ogni filtro; cache con scadenza e identificativo della fonte geografica.

## Paginazione
- Separare totale caricati, totale filtrati e totale visualizzati.
- Applicare deduplicazione e ordinamento prima della paginazione.
- Evitare di interrogare nuovamente tutti i provider a ogni click "Carica altri".
- Se server-side: cursor stabile, snapshot dei risultati e invalidazione controllata.


## Filtro geografico client-side — 5.0.18

Il filtro a raggio non modifica il contratto di ricerca dei provider. Il browser carica on-demand un dataset JSON versionato di 7.893 comuni italiani, con codice ISTAT, comune, provincia, regione e coordinate di riferimento. L'origine è risolta dal testo della località cercata quando il match è univoco; in alternativa è acquisita con Geolocation API dopo clic esplicito dell'utente. Le coordinate GPS rimangono in memoria client-side e non sono aggiunte al payload verso il backend.

La località testuale di ciascun annuncio è risolta sul dataset usando nome comune e, quando presenti, provincia/regione. La copertura attuale è limitata ai comuni italiani; le località estere, ambigue o troppo generiche non vengono geocodificate. Il calcolo Haversine avviene nel browser e combina il raggio con gli altri filtri esistenti. La distanza è in linea d'aria tra punti comunali indicativi, non tra indirizzi esatti.

Il dataset è servito da jsDelivr tramite commit immutabile del repository pubblico Job Now; se non è raggiungibile, i raggi restano disabilitati senza interrompere la ricerca ordinaria. Non sono stati aggiunti endpoint, richieste provider, contatori, tabelle DB, Cron o worker. Il Job Alert email non riceve il raggio: la UI blocca l'invio quando il raggio è attivo per evitare un alert con criteri diversi da quelli visualizzati.

Fonte e licenza: `data/README.md`.


## Jobicy JSON adapter — introdotto nel backend 5.0.17, attivo nella baseline 5.0.23

Il backend 5.0.17 aggiunge Jobicy al registro provider tramite l'API JSON pubblica con filtro `geo=italy` e filtro `tag` per keyword. La fonte è remota: la località normalizzata viene resa come «Da remoto · Italia/Europa/Ovunque/…», senza inventare coordinate fisiche. Il normalizer converte tipologie contrattuali comuni, salario e data, mantiene il link originale Jobicy, respinge URL non HTTPS/non appartenenti a Jobicy e scarta record scaduti.

Per ridurre le chiamate, il backend salva risultati normalizzati in `api/jn-private/jobicy-cache.php`, cache per keyword con TTL di un'ora, lock e scrittura atomica. Il file è protetto da guard PHP 404; `.jobicy-cache.lock` è un lock file vuoto. Il file cache viene creato al primo risultato valido. La cache è una persistenza file privata, non un DB e non richiede Cron. La scrittura può essere verificata solo dopo l'installazione su AlterVista; se non è disponibile, la ricerca live può comunque restituire risultati, ma il riuso cache non sarà garantito.

Jobicy restituisce al massimo 100 record nella prima richiesta; il frontend continua a mostrarli 20 per volta. Il cursore opaco `nextCursor` non è ancora attraversato. La patch non modifica il contratto degli endpoint pubblici e non cambia i limiti/pacing dei provider esistenti. QA locale iniziale: 30 test PASS. La 5.0.23 è installata e l'utente conferma la ricerca remota funzionante con 100 annunci Jobicy. Cursor pagination oltre 100 record ancora pendente.

Dettagli: `docs/19-BACKEND-5.0.17-JOBICY.md`.

## Lever ATS pilot — candidato 5.0.24

Il runtime registra Lever come provider separato e ammette soltanto il site `sysdig`. La richiesta è server-side, HTTPS, JSON, limit 100 e skip per pagine successive. L'API non offre ricerca full-text globale: Job Now filtra localmente i posting normalizzati per ruolo/località e conserva soltanto quelli esplicitamente eleggibili per l'Italia. La cache privata `lever-cache.php` ha TTL di un'ora, lock dedicato e guard 404; non richiede DB o Cron. Il provider è abilitato nel candidato 5.0.24 ma resta non attivo in produzione finché la release non viene installata. Greenhouse e SmartRecruiters restano disabilitati in attesa della verifica dei diritti di redistribuzione.

## Lever ATS pilot — candidato 5.0.24

Il runtime registra Lever come provider separato e ammette soltanto il site `sysdig`. La richiesta è server-side, HTTPS, JSON, limit 100 e skip per pagine successive. L'API non offre ricerca full-text globale: Job Now filtra localmente i posting normalizzati per ruolo/località e conserva soltanto quelli esplicitamente eleggibili per l'Italia. La cache privata `lever-cache.php` ha TTL di un'ora, lock dedicato e guard 404; non richiede DB o Cron. Il provider è abilitato nel candidato 5.0.24 ma resta non attivo in produzione finché la release non viene installata. Greenhouse e SmartRecruiters restano disabilitati in attesa della verifica dei diritti di redistribuzione.
