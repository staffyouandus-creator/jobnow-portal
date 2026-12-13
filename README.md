# Job Now

Documentazione tecnica, architettura, decisioni UX/UI, roadmap e cronologia rilasci del portale https://jobnow.altervista.org/.

> Repository pubblico di documentazione. Non contiene credenziali, token, configurazioni private, database, dati personali o sorgenti backend riservati.

## Stato sintetico — 13 dicembre 2026 (baseline produzione e roadmap fonti)

- **Produzione dichiarata dall'utente:** backend 5.0.17 + frontend 5.0.22 installati su AlterVista.
- **Work package successivi:** backend 5.0.18, 5.0.18.1 e 5.0.18.2 preparati ma non confermati installati; non vanno installati separatamente, confluiscono nella release full-site 5.0.23.
- **Frontend 5.0.22:** installazione dichiarata dall'utente; pulisce placeholder descrizione, usa `jn-time.svg` per il contratto e rimuove «Aggiornato:» dai metadati data.
- **5.0.15:** modifiche frontend incluse cumulativamente nella 5.0.17; non richiede installazione separata.
- **5.0.16:** hotfix backend-only installato; l'utente riferisce che sembra funzionare correttamente. Il blocco quota rilevato in un precedente test resta registrato come evento storico.
- **Backend 5.0.17:** baseline dichiarata installata; Jobicy contribuisce per keyword reali (es. Field account), ma il preset generico remoto resta affetto dal filtro `tag` improprio.
- **Ricerca geografica:** filtro Haversine a livello comunale introdotto nella 5.0.18 e mantenuto nelle release successive; l'utente ne conferma il corretto funzionamento. Le coordinate sono indicative, non indirizzi esatti.
- **Caricamento progressivo:** introdotto nella 5.0.19 e incluso nella baseline 5.0.21; pulsante manuale «Carica altri 20 annunci», buffer client-side, deduplicazione prima della paginazione visuale e ordinamento globale. Installazione confermata dall'utente.
- **Provider in produzione:** CareerJet, Jooble, Adzuna e Jobicy; screenshot utente conferma 19 annunci Jobicy per «Field account» ma 0 per «Lavoro remoto».
- **Jobicy:** API pubblica verificata: `count=100&geo=italy` restituisce 100 annunci, mentre `tag=lavoro remoto` restituisce 0. La causa è confermata nel runtime 5.0.17; il fix 5.0.18.2 ha superato 55 test locali, ma il deploy resta pendente.
- **Feed:** Remote OK RSS ha restituito HTTP 410 nel test diretto; il JSON è attivo ma i primi 100 record non hanno località Italia. Non è il pilot prioritario.
- **Indeed:** l'app mostra Review Status Approved, ma l'account non riesce ad accedere alla Partner Console: la schermata indica che la console è disponibile solo ai partner approvati e che il company lead deve richiedere l'aggiunta dell'utente. Il servizio `job-retrieval-service` resta non verificato.
- **ATS:** registro iniziale verificato per endpoint pubblici Datadog/Airbnb (Greenhouse), Sysdig (Lever) ed Everience (SmartRecruiters). Nessun board è ancora attivato in produzione; per Greenhouse e SmartRecruiters resta la verifica dei diritti di redistribuzione.

## Documenti

- [Stato del progetto](docs/01-STATO-PROGETTO.md)
- [Decisioni UX/UI](docs/02-DECISIONI-UX-UI.md)
- [Architettura e confini tecnici](docs/03-ARCHITETTURA-E-CONFINI.md)
- [Cronologia rilasci](docs/04-CRONOLOGIA-RILASCI.md)
- [QA e collaudo](docs/05-QA-E-COLLAUDO.md)
- [Roadmap e prossimi passi](docs/06-ROADMAP.md)
- [Strategia provider e integrazione Indeed](docs/07-PROVIDER-AND-INDEED.md)
- [Registro problemi aperti](docs/08-ISSUES-APERTI.md)
- [Blueprint tecnico integrazione provider](docs/09-IMPLEMENTATION-BLUEPRINT.md)
- [Audit dell'aggregatore](docs/10-AUDIT-AGGREGATOR.md)
- [RSS/XML feeds e pagine preset](docs/11-RSS-FEEDS-AND-PRESET-PAGES.md)
- [Collaudo live 5.0.16](docs/12-QA-LIVE-5.0.16.md)
- [Release UI 5.0.17](docs/13-UI-RELEASE-5.0.17.md)
- [Filtro geografico e release 5.0.18](docs/14-GEO-DISTANCE-5.0.18.md)
- [Caricamento progressivo e release 5.0.19](docs/15-PROGRESSIVE-RESULTS-5.0.19.md)
- [Release frontend 5.0.21: footer, Iubenda e icone metadati](docs/16-RELEASE-5.0.21.md)
- [Release frontend 5.0.22: pulizia descrizioni e icona contratto](docs/17-RELEASE-5.0.22.md)
- [Registro iniziale ATS board verificati](docs/18-ATS-BOARD-REGISTRY.md)
- [Backend 5.0.17: pilot Jobicy](docs/19-BACKEND-5.0.17-JOBICY.md)
- [Dati macchina ATS board](data/ats-board-registry.json)
- [Dataset coordinate comunali](data/README.md)
- [Sicurezza e gestione segreti](SECURITY.md)

## Principi di rilascio

1. Rilasci incrementali e ripetibili.
2. Baseline di partenza verificata prima di ogni patch.
3. Ogni rilascio deve includere rollback, manifest e checksum SHA-256.
4. Distinguere sempre QA locale, test live e deploy effettivamente eseguito.
5. Nessun segreto deve essere committato nel repository pubblico.
6. Non modificare API, provider, quote, pacing, token, database, Cron o worker email per risolvere problemi esclusivamente presentazionali.
7. Job Now usa una sola versione pubblica full-site: frontend e backend vengono rilasciati insieme con un unico pacchetto, manifest, QA e rollback coordinato. Il footer mostra soltanto la versione unificata.

## Dati geografici

Il dataset compatto dei comuni italiani è pubblicato in `data/it-comuni-geo.json`, con fonte, licenza CC BY 4.0 e trasformazioni documentate in [data/README.md](data/README.md).

## Portale

https://jobnow.altervista.org/

## Licenza

La pubblicazione di questa documentazione non concede automaticamente diritti sui sorgenti, marchi, contenuti o servizi di terze parti. Licenza del software da definire separatamente.


## Stato operativo successivo — 5.0.21

L'utente ha confermato che dopo l'installazione della 5.0.21 tutto funziona correttamente. La conferma comprende la navigazione delle directory dal footer e le icone aggiornate per data di pubblicazione e compenso/RAL. La 5.0.21 è registrata come baseline frontend in produzione secondo conferma utente; non si dichiara un retest browser indipendente se non eseguito.


## Stato operativo successivo — patch preparate

- Baseline dichiarata dall'utente: Job Now 5.0.22 installata lato interfaccia e backend con Jobicy 5.0.17; i successivi work package backend 5.0.18.x non sono confermati installati.
- I fix tecnici backend 5.0.18, 5.0.18.1 e 5.0.18.2 confluiscono nella prossima release full-site; non vanno installati separatamente.
- La nuova icona azienda allegata è accodata alla prossima release unica Job Now 5.0.23.

## Politica release unificata — obbligatoria

Job Now utilizza una sola numerazione pubblica e una sola release per l'intero sito. Non vengono più pubblicate, consegnate o installate release separate «frontend» e «backend».

- Ogni rilascio ha un unico numero di versione del sito (es. 5.0.23).
- Ogni release kit è unico e include tutte le modifiche previste per il sito, sia frontend sia backend, insieme a un solo manifest, checksum, QA report, istruzioni e rollback coordinato.
- Le versioni dei singoli componenti possono comparire soltanto come riferimenti tecnici interni, mai come release autonome da installare.
- Le patch tecniche già preparate (inclusa la correzione Jobicy 5.0.18.2) sono work package interni e non devono essere installate separatamente: confluiscono nella prossima release unificata.
- Ogni deploy deve essere atomico a livello di release: backup completo dei file interessati, installazione del kit unico, verifica integrata di frontend/backend e rollback coordinato.
- Il footer e tutti i riferimenti UI devono mostrare unicamente la versione pubblica unificata del sito.

**Job Now 5.0.23:** release unificata full-site preparata, QA locale superato; installazione e QA live su AlterVista ancora pendenti.


- [Politica release unificata e piano Job Now 5.0.23](docs/23-UNIFIED-RELEASE-POLICY-5.0.23.md)

- [Verifica API Jobicy e riproduzione live del problema remoto](docs/24-JOBICY-LIVE-API-REPRO.md)
- [Release unificata 5.0.23: baseline, manifest, QA e deploy](docs/25-RELEASE-5.0.23.md)
