# 19 — Backend 5.0.17: pilot Jobicy

**Data:** 13 dicembre 2026  
**Componente:** backend-only  
**Baseline storica:** backend 5.0.16; frontend 5.0.21. **Stato attuale:** Job Now 5.0.23 full-site installata e funzionante secondo conferma utente.  
**Stato:** pacchetto preparato e QA locale superato; installazione su AlterVista pendente.

## Perché Jobicy

La documentazione Jobicy consultata descrive la propria API come utilizzabile da job board e aggregatori, anche per progetti commerciali, con attribuzione e link-back a Jobicy. La prova diretta dell'endpoint pubblico è riuscita il 13/12/2026.

Endpoint usato:

`https://jobicy.com/api/jobs?count=100&geo=italy`

La risposta di prova ha restituito:
- HTTP/JSON valido e `success=true`;
- 100 record;
- corpo JSON di circa 759 KB;
- 13 record con `jobGeo=Italy`;
- 26 con `jobGeo=Anywhere`;
- 25 con `jobGeo=Europe`;
- ulteriori record con aree multi-paese.

La query `geo=italy` viene interpretata come eleggibilità al lavoro dall'Italia. Non si trasformano le etichette Anywhere/Europe in città italiane: le card mostrano esplicitamente «Da remoto · …».

## Integrazione

Il backend aggiunge Jobicy al registro provider esistente. La UI 5.0.21/5.0.22 costruisce dinamicamente i filtri fonte dai dati `providers`, quindi non serve una modifica frontend per esporre il nuovo badge.

### Richiesta
- `count=100`;
- `geo=italy`;
- `tag=keyword` quando è presente una parola chiave reale;
- nessun `tag=lavoro` per le ricerche con sola località, perché `lavoro` è il termine sintetico dell'aggregatore.

### Normalizzazione
- titolo, azienda, descrizione/estratto e data pubblicazione;
- località esplicita «Da remoto · Italia/Europa/Ovunque/…»;
- Full-Time → Tempo pieno, Part-Time → Part time, Internship → Tirocinio;
- fascia salariale con valuta e periodo quando presente;
- URL Jobicy originale come link della fonte.

Gli URL annuncio sono accettati soltanto su HTTPS e sugli host `jobicy.com` / `www.jobicy.com`. Gli annunci con `expiryDate` trascorsa vengono esclusi.

### Cache e pacing
- cache normalizzata per keyword e filtro geo, TTL 3600 secondi;
- cache condivisa tra ricerche città con la stessa keyword, perché Jobicy filtra per eleggibilità remota Italia e non per comune;
- massimo 8 chiavi, scrittura atomica, lock file e guard PHP 404;
- pacing di almeno 1 secondo tra richieste Jobicy;
- nessun cap locale daily/total per Jobicy; i contatori tentativi continuano a essere registrati;
- quote/pacing dei provider già esistenti non vengono modificati.

La cache viene creata al primo risultato valido in `api/jn-private/jobicy-cache.php` e usa `.jobicy-cache.lock`. La scrittura è best-effort: se il filesystem AlterVista non consente la scrittura, la risposta live può comunque essere mostrata ma il riuso cache non è garantito; va verificata via FTP/File Manager dopo la prima ricerca. Non vengono introdotti DB o Cron.

### Paginazione
L'API restituisce un cursore opaco `nextCursor`. Il primo pilot espone i primi 100 record e lascia al frontend il caricamento progressivo di 20 annunci per clic. Non dichiara una pagina successiva quando il cursore non viene ancora gestito. La traversata del cursore persistente è un passaggio successivo.

## QA locale

30 test deterministici superati:
- default Jobicy public senza modificare config privata;
- nessuna credenziale richiesta;
- normalizzazione dei campi reali;
- allowlist HTTPS/host;
- esclusione annunci scaduti;
- tipologie e salari;
- cache TTL, condivisione tra città e chiave senza collisioni C#/C++;
- pacing 1 secondo;
- nessun cap daily/total per Jobicy;
- quote giornaliere degli altri provider ancora applicate;
- regressione normalizzatori CareerJet, Jooble e Adzuna;
- integrazione transport injection con il contratto aggregatore esistente;
- provider Jobicy presente dinamicamente nello status.

PHP lint su `runtime.php`, `aggregate.php` e test: PASS.

Il PHP locale non dispone dell'estensione cURL; perciò l'integrazione è stata collaudata tramite transport injection. L'endpoint Jobicy è stato verificato esternamente, ma non tramite PHP/AlterVista.

## Pacchetto

Il release kit privato contiene:
- patch ROOT con due file;
- rollback backend 5.0.16;
- istruzioni installazione;
- QA report;
- manifest e checksum SHA-256;
- test PHP deterministico.

Il sorgente backend privato non viene pubblicato nel repository GitHub.

Checksum SHA-256 dei pacchetti distribuiti:
- Release Kit: `4b27193715f09aa8c466203761ae00fe6461428ce95f08a42916e44d91a655d9`
- Patch ROOT: `b590d5370e27d477f78bdbc4d8a5d0baabdb07666a9c3714556e39c6b5e1bdce`
- Rollback 5.0.16: `5195745be2403df405ecf9226143adadb458c6446205df88b1e9038dcda25f40`

## QA live pendente

Dopo installazione verificare:
1. badge Jobicy nella toolbar e nel filtro Fonte;
2. annunci con etichetta «Da remoto · …»;
3. apertura della scheda Jobicy originale;
4. salario e tipologia contrattuale;
5. buffer 20 annunci per clic;
6. filtro Distanza: gli annunci remote non hanno coordinate fisiche e non devono essere presentati come risultati entro un raggio;
7. cache riutilizzata nelle ricerche ripetute entro un'ora.

Non dichiarare il pilot live finché questi controlli non sono eseguiti su AlterVista.

## Correzione successiva — Backend 5.0.18

L'audit dei file scaricati da AlterVista ha confermato che runtime.php e aggregate.php corrispondono alla baseline 5.0.17. La 5.0.18 corregge la semantica del limite giornaliero locale, applica il limite totale autorizzato di 1.000 chiamate per CareerJet/Jooble/Adzuna e mantiene il pacing di 3 secondi. I contatori persistenti non vengono azzerati.

Inoltre Jobicy non viene più interrogato nelle ricerche per città fisica; resta incluso per query esplicitamente remote, ricerche senza località e ricerche nazionali Italia. Il pilot 5.0.17 resta la base dell'integrazione Jobicy; la 5.0.18 ne corregge la pertinenza e non modifica il contratto di normalizzazione.

QA locale: 43 test deterministici PASS. Installazione e QA live pendenti. Vedere `docs/20-BACKEND-5.0.18-API-RECOVERY.md`.

## Stato live aggiornato — 13 dicembre 2026

Il pilot Jobicy è incluso nella release unificata 5.0.23 installata dall'utente. Lo screenshot della pagina «Lavoro remoto» mostra 100 annunci Jobicy e la card remota «Da remoto · Europa». La correzione del filtro sintetico remoto è quindi confermata funzionalmente dall'utente. La cursor pagination oltre i primi 100 record resta rinviata.
