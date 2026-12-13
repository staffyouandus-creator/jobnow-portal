# 16 — Release frontend 5.0.21: footer, Iubenda e icone metadati

Data di aggiornamento: 13 dicembre 2026  
Portale: https://jobnow.altervista.org/

## Stato

**Installazione su AlterVista confermata dall'utente.** Dopo l'installazione della 5.0.21, l'utente ha comunicato: «Adesso funziona tutto correttamente».

Questa è una conferma funzionale dell'utente. Non viene presentata come risultato di un nuovo collaudo browser indipendente post-installazione.

Baseline backend: 5.0.16, invariata.  
Baseline frontend: 5.0.21, secondo conferma dell'utente.

## Problemi corretti

### 1. Navigazione dei link directory nel footer

I quattro link della colonna «Cerca lavoro» risultavano cliccabili ma non navigavano correttamente nell'ambiente dell'utente.

La diagnosi ha individuato un listener delegato in `assets/js/app.js` che intercettava i link del footer e chiamava `preventDefault()` quando il plugin `scrollTo` era disponibile. Il precedente uso di `target="_top"` non era sufficiente a superare il blocco dell'evento.

La 5.0.21 aggiunge una correzione mirata alla navigazione del footer, preservando il comportamento degli anchor interni. L'utente conferma che i collegamenti ora funzionano.

Destinazioni:
- Ricerche frequenti → `/ricerche-frequenti/`
- Offerte per parola chiave → `/parole-chiave/`
- Offerte per luogo → `/localita/`
- Offerte per azienda → `/aziende/`

### 2. Iubenda

I link Privacy Policy e Cookie Policy usano il nuovo identificativo comunicato dall'utente:

- Privacy Policy: `https://www.iubenda.com/privacy-policy/67725681`
- Cookie Policy: `https://www.iubenda.com/privacy-policy/67725681/cookie-policy`

L'integrazione usa le classi ufficiali `iubenda-white no-brand iubenda-noiframe iubenda-embed` e un loader condiviso `https://cdn.iubenda.com/iubenda.js`, inserito una sola volta per evitare duplicazioni dello script.

L'aggiornamento è stato introdotto nella sequenza di release 5.0.20–5.0.21 ed è compreso nella baseline che l'utente riferisce funzionante.

### 3. Icone metadati

Sono stati ricevuti due SVG dall'utente e integrati come asset distinti e versionati:

- Data di pubblicazione: icona orologio gialla, fill `#FA9F00`, dimensione originale 18 × 18.
- Compenso/RAL: icona compenso gialla, fill `#FA9F00`, dimensione originale 11 × 14.

Il testo del compenso resta invariato; cambia soltanto l'icona associata al metadato. Gli asset versionati evitano collisioni con la cache dei vecchi file.

### 4. Versione e funzionalità precedenti

La baseline frontend mantiene la versione discreta nel footer, il filtro geografico Haversine della 5.0.18 e il caricamento progressivo introdotto nella 5.0.19, con pulsante manuale per altri 20 annunci.

L'utente conferma il corretto funzionamento complessivo dopo l'installazione della 5.0.21.

## File della patch 5.0.21

Il pacchetto consegnato comprendeva cinque file frontend:
- `index.php`
- `assets/js/jn-aggregate-search.js`
- `assets/js/jn5-footer-navigation-fix.js` (nuovo)
- `assets/img/ico/jn-time-v5.0.21.svg` (nuovo)
- `assets/img/ico/jn-salary-v5.0.21.svg` (nuovo)

Il footer PHP live era stato verificato prima della preparazione della patch e non era incluso nella lista di sostituzione 5.0.21.

## Confini tecnici

La 5.0.21 è una release frontend. Non modifica:
- API o provider;
- quote, pacing o contatori;
- token o credenziali;
- database;
- Cron o worker email.

Il backend resta alla 5.0.16.

## QA e stato finale

QA locale dichiarato nel release kit:
- PHP lint: PASS;
- JavaScript syntax check: PASS;
- verifica della correzione di navigazione: PASS;
- verifica asset SVG e riferimenti: PASS;
- manifest, rollback e checksum: inclusi nel pacchetto.

**Conferma live utente:** dopo l'installazione, l'utente riferisce che tutto funziona correttamente.

**Non dichiarato:** un nuovo test browser indipendente post-installazione, un audit completo responsive/accessibilità o una verifica end-to-end delle notifiche email.

## Prossime priorità di progetto

Con la baseline 5.0.21 confermata dall'utente, il prossimo lavoro funzionale riguarda le fonti:
1. verificare in Indeed Partner Integrations la presenza del servizio `job-retrieval-service` o di un'API di lettura annunci autorizzata;
2. implementare Indeed soltanto dopo la conferma dei permessi;
3. costruire un registro verificato di board ATS aziendali (Greenhouse, Lever, SmartRecruiters);
4. proseguire con feed RSS/XML e pagine preset soltanto per fonti che autorizzano aggregazione, caching e pubblicazione.

