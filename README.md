# Job Now

Documentazione tecnica, architettura, decisioni UX/UI, roadmap e cronologia rilasci del portale https://jobnow.altervista.org/.

> Repository pubblico di documentazione. Non contiene credenziali, token, configurazioni private, database, dati personali o sorgenti backend riservati.

## Stato sintetico — 13 dicembre 2026 (aggiornato dopo conferma 5.0.21)

- **Produzione:** backend 5.0.16 + frontend 5.0.21 installati su AlterVista; l'utente conferma che ora tutto funziona correttamente. La 5.0.21 resta la baseline di produzione fino all'installazione della 5.0.22.
- **Prossima release:** frontend 5.0.22 preparata dalla baseline 5.0.21; installazione pendente. Pulisce placeholder di descrizione non risolti e usa `jn-time.svg` per il metadato della tipologia contrattuale.
- **5.0.15:** modifiche frontend incluse cumulativamente nella 5.0.17; non richiede installazione separata.
- **5.0.16:** hotfix backend-only installato; l'utente riferisce che sembra funzionare correttamente. Il blocco quota rilevato in un precedente test resta registrato come evento storico.
- **5.0.17:** release storica cumulativa, superata dalle successive patch frontend.
- **Ricerca geografica:** filtro Haversine a livello comunale introdotto nella 5.0.18 e mantenuto nelle release successive; l'utente ne conferma il corretto funzionamento. Le coordinate sono indicative, non indirizzi esatti.
- **Caricamento progressivo:** introdotto nella 5.0.19 e incluso nella baseline 5.0.21; pulsante manuale «Carica altri 20 annunci», buffer client-side, deduplicazione prima della paginazione visuale e ordinamento globale. Installazione confermata dall'utente.
- **Provider:** CareerJet, Jooble e Adzuna sono le fonti attuali osservate.
- **Aggregatore:** file privato recuperato e sottoposto a audit. La patch 5.0.16 corregge deduplicazione cross-provider, metriche e messaggio quota; QA locale superato.
- **Indeed:** screenshot dell'app `JobNow Publisher` con Review Status Approved ricevuto; non mostra però la scheda APIs and Services né prova l'accesso a `job-retrieval-service`.
- **ATS:** Greenhouse, Lever e SmartRecruiters sono candidati board-based; richiedono gli identificativi delle singole aziende e non equivalgono a un aggregatore globale.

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
- [Dataset coordinate comunali](data/README.md)
- [Sicurezza e gestione segreti](SECURITY.md)

## Principi di rilascio

1. Rilasci incrementali e ripetibili.
2. Baseline di partenza verificata prima di ogni patch.
3. Ogni rilascio deve includere rollback, manifest e checksum SHA-256.
4. Distinguere sempre QA locale, test live e deploy effettivamente eseguito.
5. Nessun segreto deve essere committato nel repository pubblico.
6. Non modificare API, provider, quote, pacing, token, database, Cron o worker email per risolvere problemi esclusivamente presentazionali.
7. La versione discreta nel footer viene mantenuta e aggiornata con le release frontend successive; la 5.0.21 è confermata installata dall'utente.

## Dati geografici

Il dataset compatto dei comuni italiani è pubblicato in `data/it-comuni-geo.json`, con fonte, licenza CC BY 4.0 e trasformazioni documentate in [data/README.md](data/README.md).

## Portale

https://jobnow.altervista.org/

## Licenza

La pubblicazione di questa documentazione non concede automaticamente diritti sui sorgenti, marchi, contenuti o servizi di terze parti. Licenza del software da definire separatamente.


## Stato operativo successivo — 5.0.21

L'utente ha confermato che dopo l'installazione della 5.0.21 tutto funziona correttamente. La conferma comprende la navigazione delle directory dal footer e le icone aggiornate per data di pubblicazione e compenso/RAL. La 5.0.21 è registrata come baseline frontend in produzione secondo conferma utente; non si dichiara un retest browser indipendente se non eseguito.


## Stato operativo successivo — 5.0.22

La patch frontend 5.0.22 è stata preparata e sottoposta a QA locale. Non è installata su AlterVista: la baseline di produzione resta frontend 5.0.21 + backend 5.0.16 fino alla conferma dell'utente. Il pacchetto contiene patch incrementale, rollback 5.0.21, manifest e checksum SHA-256.
