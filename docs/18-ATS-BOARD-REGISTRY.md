# 18 — Registro iniziale ATS board verificati

**Aggiornato:** 14 dicembre 2026  
**Stato:** Sysdig è attivo nella baseline live 5.0.24; il candidato 5.0.25 aggiunge il board WorkWave. Greenhouse e SmartRecruiters restano disabilitati.

## Scopo e distinzione

Greenhouse, Lever e SmartRecruiters sono piattaforme ATS utilizzate dalle singole aziende. Le rispettive API interrogano il board/site/company identifier di una singola azienda; non costituiscono un motore globale con tutte le offerte italiane.

Questo registro raccoglie soltanto identificativi verificati interrogando endpoint pubblici. Non è un'autorizzazione generale alla redistribuzione dei contenuti: la disponibilità tecnica dell'endpoint e il diritto di pubblicare gli annunci su un aggregatore terzo sono due verifiche distinte.

## Board verificati — snapshot 14/12/2026

| ATS | Azienda | Identificativo | Annunci totali osservati | Annunci Italia osservati | Stato |
|---|---|---|---:|---:|---|
| Greenhouse | Datadog | `datadog` | 405 | 2 | Endpoint verificato; termini di redistribuzione da verificare |
| Greenhouse | Airbnb | `airbnb` | 179 | 3 | Endpoint verificato; termini di redistribuzione da verificare |
| Lever | Sysdig | `sysdig` | 37 | 6 | API pubblica verificata; attivo in produzione 5.0.24 |
| Lever | WorkWave | `workwave` | 16 | 2 | API pubblica verificata; candidato 5.0.25, solo posting Italia e remote |
| SmartRecruiters | Everience | `EVERIENCE` | 25 | 25 | Solo posting pubblici con `destination=PUBLIC`; termini di redistribuzione da verificare |

I conteggi sono fotografie del momento della verifica, non valori garantiti. I dettagli tecnici e gli ID dei posting campione sono nel file `data/ats-board-registry.json`.

### Endpoint verificati

- Greenhouse Datadog: `https://boards-api.greenhouse.io/v1/boards/datadog/jobs`
- Greenhouse Airbnb: `https://boards-api.greenhouse.io/v1/boards/airbnb/jobs`
- Lever Sysdig: `https://api.lever.co/v0/postings/sysdig?mode=json&limit=100`
- Lever WorkWave: `https://api.lever.co/v0/postings/workwave?mode=json&limit=100`
- SmartRecruiters Everience: `https://api.smartrecruiters.com/v1/companies/EVERIENCE/postings?limit=100&q=Italy&country=it&destination=PUBLIC`

## Diritti e condizioni

- **Greenhouse:** l'endpoint pubblico Job Board API è raggiungibile senza credenziali per leggere i posting pubblicati del board. La verifica tecnica non sostituisce la revisione dei termini applicabili alla ripubblicazione da parte di Job Now. Prima dell'attivazione, conservare link originale, fonte e attribuzione e verificare i termini.
- **Lever:** la documentazione Postings API dichiara che i posting pubblicati possono essere raccolti da terze parti. Mantenere il collegamento al posting originale e rispettare condizioni e limiti correnti.
- **SmartRecruiters:** usare esclusivamente posting pubblici (`destination=PUBLIC`); non richiedere né esporre posting interni. Il diritto di redistribuzione pubblica da parte di un aggregatore terzo deve essere verificato prima dell'attivazione.

Fonti ufficiali:
- [Greenhouse Job Board API](https://developers.greenhouse.io/job-board.html)
- [Lever Postings API](https://github.com/lever/postings-api)
- [SmartRecruiters Posting API](https://developers.smartrecruiters.com/docs/posting-api)

## Prove non promosse

- **Qonto / Lever:** l'endpoint `api.lever.co/v0/postings/qonto?mode=json` ha restituito un array vuoto, nonostante la presenza di pagine Lever nei risultati di ricerca. Non aggiungere il board finché la discrepanza non è risolta.
- **Remote OK RSS:** l'endpoint RSS ha restituito HTTP 410 nel controllo diretto del 13/12/2026.
- **Remote OK JSON:** l'API è raggiungibile, ma i primi 100 record restituiti non contenevano località italiane; 63 risultavano "US Only". Non è il pilot prioritario per il mercato italiano.

## Regole di attivazione

1. Il board ID deve provenire da una career page ufficiale o da un endpoint ATS pubblico verificato.
2. Non dedurre board token dal solo nome azienda o dall'indice nomi aziendali Job Now.
3. Registrare separatamente diritti di accesso API, redistribuzione, cache, retention e attribution.
4. Ogni board deve essere disattivabile singolarmente e isolato dagli errori degli altri.
5. Le chiamate devono essere limitate e cache-ate; non interrogare decine o centinaia di board sincronicamente a ogni ricerca.
6. Nessuno scraping di LinkedIn, Monster, Glassdoor o siti che non autorizzano estrazione.

## Prossimo sviluppo

Il pilot Lever/Sysdig è attivo nella baseline live 5.0.24 e il filtro geografico è stato verificato sul preset remoto. Il candidato 5.0.25 estende la stessa allowlist al board WorkWave, verificato con 16 posting totali e 2 Italy-eligible, entrambi remote. I board non vengono esposti come fonti separate: la UI mantiene un unico provider Lever. La baseline live 5.0.24 usa Sysdig; il runtime candidato 5.0.25 consente soltanto i board allowlisted Sysdig e WorkWave. Greenhouse e SmartRecruiters non devono essere attivati finché non è completata la verifica dei diritti di redistribuzione. Il pilot Jobicy è documentato in `docs/19-BACKEND-5.0.17-JOBICY.md`.

## Stato del pilot Lever nella 5.0.24

Il probe live del 14/12/2026 ha restituito 37 posting Sysdig, di cui 6 «Flexible - Italy» (tutti remote) e 31 con località non italiana, 27 dei quali remote. La release 5.0.24 conserva soltanto posting eleggibili per l'Italia, il link originale Lever e la cache per board. La documentazione Lever afferma che i posting pubblicati sono pubblici e possono essere raccolti da terze parti; riferimento: [Lever Postings API](https://github.com/lever/postings-api). Il board Sysdig è attivo in produzione nella 5.0.24; il candidato 5.0.25 aggiunge WorkWave dopo verifica API.

## Stato del pilot Lever nella 5.0.24

Il probe live del 14/12/2026 ha restituito 37 posting Sysdig, di cui 6 «Flexible - Italy» (tutti remote) e 31 con località non italiana, 27 dei quali remote. La release 5.0.24 conserva soltanto posting eleggibili per l'Italia, il link originale Lever e la cache per board. La documentazione Lever afferma che i posting pubblicati sono pubblici e possono essere raccolti da terze parti; riferimento: [Lever Postings API](https://github.com/lever/postings-api). Il board Sysdig è attivo in produzione nella 5.0.24; il candidato 5.0.25 aggiunge WorkWave dopo verifica API.

## Verifica WorkWave — 14 dicembre 2026

Probe live `https://api.lever.co/v0/postings/workwave?mode=json&limit=100`: HTTP 200, 16 posting totali, 2 con località/country Italia; entrambi `workplaceType=remote`. Il candidato 5.0.25 aggiunge `workwave` all'allowlist rigida insieme a `sysdig`, mantiene un solo provider UI «Lever» e filtra i posting remoti city-specific: «Da remoto · Verona, Italia» non viene proposto per una ricerca locale Milano. Picus e InsiderOne non sono stati promossi: il probe API non ha fornito un board Italia utilizzabile.
