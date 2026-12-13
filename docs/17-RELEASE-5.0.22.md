# 17 — Release frontend 5.0.22: pulizia descrizioni e icona contratto

Data: 13 dicembre 2026  
Portale: https://jobnow.altervista.org/

## Stato release

**Preparata e sottoposta a QA locale; installazione su AlterVista pendente.**

- Baseline frontend: 5.0.21, installata e funzionante secondo conferma utente.
- Backend: 5.0.16, invariato.
- Nuova versione: 5.0.22.
- Nessun deploy remoto eseguito.

## 1. Problema osservato

Nella card fornita dall'utente, il testo descrittivo iniziava con placeholder di template non risolti:

`$[dsDettaglio]$[TitleCorpo]`

Questi token sono dati tecnici di template e non devono essere visibili nella descrizione dell'offerta.

Nella stessa card il metadato della tipologia contrattuale («Tempo pieno») era preceduto da un glifo testuale. L'utente ha richiesto l'uso dell'icona già presente:

`https://jobnow.altervista.org/assets/img/ico/jn-time.svg`

## 2. Pulizia delle descrizioni

È stata aggiunta la funzione frontend `cleanJobDescription()`, che rimuove i formati di placeholder:

- `$[campo]`, inclusi `$[dsDettaglio]` e `$[TitleCorpo]`;
- `{{campo}}`;
- `[[campo]]`.

La pulizia è applicata:
1. quando gli annunci entrano nel buffer del frontend;
2. prima di unire i dati di annunci duplicati;
3. quando un annuncio viene salvato nel browser;
4. quando vengono letti annunci salvati;
5. immediatamente prima del rendering della card.

Se dopo la pulizia non rimane testo, il paragrafo descrizione viene omesso. Non viene inventato un testo sostitutivo né vengono alterati titolo, azienda, località o link originale.

Il filtro è conservativo: non rimuove normali parentesi graffe singole o stringhe come `${HOME}` che possono essere contenuto legittimo.

## 3. Icona tipologia contrattuale

La riga che mostrava un glifo testuale per `job.contract` ora usa:

`metaItem('jn5-meta-contract', 'jn-time.svg', job.contract)`

Il helper `metaItem` costruisce il percorso usando `cfg.iconBase`, già configurato in `inc/jn-search-results-v5.php` come directory `/assets/img/ico`. La risorsa risultante è quindi la URL esistente indicata dall'utente.

La nuova regola CSS imposta l'icona a 14 × 14 px, coerente con gli altri metadati.

## 4. Icone preservate

- Data di pubblicazione/aggiornamento: resta `jn-time-v5.0.21.svg`, l'icona gialla fornita e integrata nella 5.0.21.
- Compenso/RAL: resta `jn-salary-v5.0.21.svg`, senza modifiche al testo del compenso.
- Tipologia contrattuale: usa il distinto asset esistente `jn-time.svg`.

La risorsa `jn-time.svg` non viene copiata né modificata dalla patch. Il browser di verifica ha visitato l'URL ma non ha restituito il contenuto SVG o le dimensioni naturali; pertanto la resa grafica non viene marcata come verificata e dovrà essere controllata dopo l'installazione.

## 5. File della patch

La patch contiene tre file:
1. `index.php` — `JN_VERSION` passa da 5.0.21 a 5.0.22; aggiorna versioning footer e cache-busting.
2. `assets/js/jn-aggregate-search.js` — pulizia descrizioni e uso dell'icona `jn-time.svg` per il contratto.
3. `assets/css/jn-home-v5.css` — dimensione 14 × 14 px per l'icona del contratto.

Il CSS era stato aggiornato l'ultima volta nella 5.0.18 e non è stato incluso nelle patch 5.0.19, 5.0.20 o 5.0.21; è quindi il CSS della baseline 5.0.21.

## 6. QA locale

- PHP lint su `index.php`: PASS.
- Node syntax check su `jn-aggregate-search.js`: PASS.
- Test deterministico rimozione `$[dsDettaglio]` e `$[TitleCorpo]`: PASS.
- Test varianti `{{campo}}` e `[[campo]]`: PASS.
- Test descrizione composta soltanto da placeholder: restituisce stringa vuota: PASS.
- Test preservazione descrizione normale: PASS.
- Test preservazione di `${HOME}` e `{codice}`: PASS.
- Verifica statica dell'uso di `jn-time.svg` per `job.contract`: PASS.
- Rimozione del prefisso «Aggiornato:» sia al rendering iniziale sia al refresh dei tempi relativi: PASS.
- Verifica che le icone data e RAL restino invariate: PASS.
- Verifica regola CSS 14 × 14 px: PASS.
- Verifica `JN_VERSION=5.0.22`: PASS.
- Integrità ZIP patch, rollback e release kit: PASS.

**QA live:** PENDING — deve essere eseguito dopo l'installazione su AlterVista.

## 7. Rollback e confini tecnici

Il pacchetto contiene rollback 5.0.21 per i tre file sostituiti. Il backend 5.0.16 resta invariato.

Non vengono modificati:
- API o provider;
- quote, pacing o contatori;
- token o credenziali;
- database;
- Cron o worker email;
- Iubenda, navigazione footer o icone data/RAL.

## 8. Collaudo richiesto dopo l'installazione

1. Footer e meta versione mostrano 5.0.22.
2. Una card con i token dello screenshot non mostra più `$[dsDettaglio]` o `$[TitleCorpo]`.
3. Le descrizioni valide restano leggibili e non vengono tagliate.
4. Una descrizione composta soltanto da token non genera un paragrafo vuoto.
5. «Tempo pieno», «Part time» e altri valori presenti in `job.contract` mostrano `jn-time.svg`.
6. La data mostra soltanto il valore temporale, senza «Aggiornato:», e conserva l'icona gialla.
7. Compenso/RAL conserva la propria icona gialla e il testo.
8. Ricerca, filtri, annunci salvati e caricamento progressivo continuano a funzionare.

La baseline di produzione resta frontend 5.0.21 + backend 5.0.16 fino alla conferma dell'utente.
