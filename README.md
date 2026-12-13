# Job Now

Documentazione tecnica, architettura, decisioni UX/UI, roadmap e cronologia rilasci del portale https://jobnow.altervista.org/.

> Repository pubblico di documentazione. Non contiene credenziali, token, configurazioni private, database, dati personali o sorgenti backend riservati.

## Stato operativo — 13 dicembre 2026

- **Baseline di produzione:** Job Now 5.0.23, release full-site unica, installata dall'utente e riferita come funzionante.
- **Ricerca remota live:** ultimo screenshot dell'utente: CareerJet 20, Jooble 20, Adzuna 20, Jobicy 100; 160 annunci caricati, 20 visualizzati. Una card Jobicy mostra «Da remoto · Europa».
- **Fix Jobicy:** integrato nella 5.0.23. La causa era l'invio della label sintetica «Lavoro remoto» come filtro `tag`; l'API rispondeva 0 risultati con quel filtro e 100 senza. Il comportamento live Jobicy è stato poi confermato dall'utente.
- **Release successiva:** Job Now 5.0.24 è stata preparata come unico pacchetto full-site. Aggiunge un pilot ATS Lever per il solo board Sysdig, con filtro Italia, cache privata di un'ora e link originale. **Non è ancora installata.**
- **QA locale 5.0.24:** 55 test regressione backend + 22 test Lever + 7 controlli frontend PASS; PHP lint 3/3 e Node syntax PASS. Il probe live separato del board Lever ha restituito 37 posting, 6 esplicitamente eleggibili per l'Italia e 33 con workplaceType remote.
- **Provider in produzione nella 5.0.23:** CareerJet, Jooble, Adzuna e Jobicy. Lever è soltanto nel candidato 5.0.24, non ancora in produzione.
- **Quote provider esistenti:** la policy locale autorizzata per CareerJet, Jooble e Adzuna è daily_limit=0, total_limit=1000, min_interval=3 secondi. Il fix 5.0.24 non modifica credenziali, contatori o limiti dei quattro provider esistenti.
- **Jobicy:** il cursore opaco oltre i primi 100 record non è ancora attraversato; resta un'attività futura.
- **Indeed:** la Partner Console resta bloccata per l'account corrente. Il company lead deve richiedere l'aggiunta dell'utente; il servizio `job-retrieval-service` non è ancora verificato.
- **ATS:** Lever/Sysdig è integrato nel candidato 5.0.24; Greenhouse e SmartRecruiters restano in attesa di verifica dei diritti di redistribuzione. LinkedIn, Monster e Glassdoor non vanno integrati tramite scraping non autorizzato.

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
- [Release frontend 5.0.21](docs/16-RELEASE-5.0.21.md)
- [Release frontend 5.0.22](docs/17-RELEASE-5.0.22.md)
- [Registro iniziale ATS board verificati](docs/18-ATS-BOARD-REGISTRY.md)
- [Backend 5.0.17: pilot Jobicy](docs/19-BACKEND-5.0.17-JOBICY.md)
- [Politica release unificata 5.0.23](docs/23-UNIFIED-RELEASE-POLICY-5.0.23.md)
- [Diagnosi API Jobicy](docs/24-JOBICY-LIVE-API-REPRO.md)
- [Release unificata 5.0.23](docs/25-RELEASE-5.0.23.md)
- [Release unificata 5.0.24 — pilot Lever/Sysdig](docs/26-RELEASE-5.0.24-LEVER-PILOT.md)
- [Dati macchina ATS board](data/ats-board-registry.json)
- [Dataset coordinate comunali](data/README.md)
- [Sicurezza e gestione segreti](SECURITY.md)

## Principi di rilascio

1. Una sola versione pubblica full-site: frontend e backend vengono rilasciati insieme.
2. Baseline di partenza verificata prima di ogni patch.
3. Ogni rilascio include un solo kit, manifest, checksum SHA-256, QA e rollback coordinato.
4. Distinguere sempre QA locale, test live e deploy effettivamente eseguito.
5. Nessun segreto deve essere committato nel repository pubblico.
6. Non modificare API, provider, quote, pacing, token, database, Cron o worker email per risolvere problemi esclusivamente presentazionali.
7. Il footer mostra soltanto la versione pubblica unificata del sito.

## Dati geografici

Il dataset compatto dei comuni italiani è pubblicato in `data/it-comuni-geo.json`, con fonte, licenza CC BY 4.0 e trasformazioni documentate in [data/README.md](data/README.md).

## Portale

https://jobnow.altervista.org/

## Licenza

La pubblicazione di questa documentazione non concede automaticamente diritti sui sorgenti, marchi, contenuti o servizi di terze parti. Licenza del software da definire separatamente.
