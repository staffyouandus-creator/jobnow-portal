# Job Now

Documentazione tecnica, architettura, decisioni UX/UI, roadmap e cronologia rilasci del portale https://jobnow.altervista.org/.

> Repository pubblico di documentazione. Non contiene credenziali, token, configurazioni private, database, dati personali o sorgenti backend riservati.

## Stato sintetico — 13 dicembre 2026

- **Produzione:** l'utente conferma l'installazione backend della 5.0.16; il collaudo live pubblico del 13/12/2026 è fallito per un errore di quota che blocca tutte le fonti. La baseline frontend 5.0.15 non è ancora confermata installata.
- **5.0.15:** pacchetto incrementale frontend preparato dalla 5.0.14; installazione live non confermata.
- **5.0.16:** hotfix backend-only installato secondo conferma dell'utente; il QA live ha rilevato un blocco quota per CareerJet, Jooble e Adzuna. Causa radice da diagnosticare.
- **5.0.17:** patch frontend cumulativa preparata (include le modifiche 5.0.15 e la pulizia UI richiesta); QA locale superato, installazione live non confermata.
- **Ricerca geografica:** filtro chilometrico reale non completato.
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
- [Sicurezza e gestione segreti](SECURITY.md)

## Principi di rilascio

1. Rilasci incrementali e ripetibili.
2. Baseline di partenza verificata prima di ogni patch.
3. Ogni rilascio deve includere rollback, manifest e checksum SHA-256.
4. Distinguere sempre QA locale, test live e deploy effettivamente eseguito.
5. Nessun segreto deve essere committato nel repository pubblico.
6. Non modificare API, provider, quote, pacing, token, database, Cron o worker email per risolvere problemi esclusivamente presentazionali.
7. La release frontend 5.0.17 introduce la versione discreta nel footer, alimentata da un'unica costante; installazione live ancora pendente.

## Portale

https://jobnow.altervista.org/

## Licenza

La pubblicazione di questa documentazione non concede automaticamente diritti sui sorgenti, marchi, contenuti o servizi di terze parti. Licenza del software da definire separatamente.
