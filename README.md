# Job Now

Documentazione tecnica, architettura, decisioni UX/UI, roadmap e cronologia rilasci del portale https://jobnow.altervista.org/.

> Repository pubblico di documentazione. Non contiene credenziali, token, configurazioni private, database, dati personali o sorgenti backend riservati.

## Stato sintetico — 13 dicembre 2026

- **Produzione:** la versione 5.0.14 è l'ultima baseline confermata osservata su AlterVista.
- **5.0.15:** pacchetto incrementale preparato dalla 5.0.14; installazione live non confermata.
- **Ricerca geografica:** filtro chilometrico reale non completato.
- **Provider:** CareerJet, Jooble e Adzuna sono le fonti attuali osservate.
- **Indeed:** l'utente riferisce che le API sono state approvate; serve verificare che l'app includa il servizio di ricerca/recupero annunci (`job-retrieval-service`).
- **ATS:** Greenhouse, Lever e SmartRecruiters sono candidati board-based; richiedono l'identificativo delle singole aziende e non equivalgono a un aggregatore globale.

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
