# Job Now

Documentazione tecnica, architettura, decisioni UX/UI, roadmap e cronologia rilasci del portale https://jobnow.altervista.org/.

> Repository pubblico di documentazione. Non contiene credenziali, token, configurazioni private, database, dati personali o sorgenti backend riservati.

## Stato sintetico — 13 dicembre 2026

- Produzione: la baseline 5.0.12 è stata confermata installata. In seguito è stato fornito uno screenshot live con 60 annunci visualizzati e i provider CareerJet, Jooble e Adzuna; l'esatta versione installata in quel momento non è stata riconfermata esplicitamente.
- 5.0.13 e 5.0.14: pacchetti incrementali preparati in conversazione; la 5.0.14 ha introdotto interventi su UI, toolbar, footer e limite giornaliero locale. La verifica live completa non è documentata.
- 5.0.15: pacchetto incrementale generato dalla baseline 5.0.14, con conteggio accanto ai provider e selezione multipla delle fonti. Installazione su AlterVista non confermata.
- Ricerca geografica: filtro chilometrico reale non completato; le coordinate GPS vengono convertite in località e non risultano conservate nel flusso di ricerca.
- Nuove fonti: l'utente riferisce che le API Indeed sono state approvate. Occorre acquisire documentazione, credenziali e condizioni tecniche ufficiali prima dell'integrazione.

## Documenti

- [Stato del progetto](docs/01-STATO-PROGETTO.md)
- [Decisioni UX/UI](docs/02-DECISIONI-UX-UI.md)
- [Architettura e confini tecnici](docs/03-ARCHITETTURA-E-CONFINI.md)
- [Cronologia rilasci](docs/04-CRONOLOGIA-RILASCI.md)
- [QA e collaudo](docs/05-QA-E-COLLAUDO.md)
- [Roadmap e prossimi passi](docs/06-ROADMAP.md)
- [Strategia provider e integrazione Indeed](docs/07-PROVIDER-AND-INDEED.md)
- [Registro problemi aperti](docs/08-ISSUES-APERTI.md)
- [Sicurezza e gestione segreti](SECURITY.md)

## Principi di rilascio

1. Rilasci incrementali e ripetibili.
2. Baseline di partenza verificata prima di ogni patch.
3. Ogni rilascio deve includere rollback, manifest e checksum SHA-256.
4. Distinguere sempre QA locale, test live e deploy effettivamente eseguito.
5. Nessun segreto deve essere committato nel repository pubblico.
6. Non modificare API, provider, quote, pacing, token, database, Cron o worker email per risolvere problemi esclusivamente presentazionali.

## Portale

https://jobnow.altervista.org/

## Licenza

La pubblicazione di questa documentazione non concede automaticamente diritti sui sorgenti, marchi, contenuti o servizi di terze parti. Licenza del software da definire separatamente.
