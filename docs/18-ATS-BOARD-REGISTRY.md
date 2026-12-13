# 18 — Registro iniziale ATS board verificati

**Aggiornato:** 13 dicembre 2026  
**Stato:** endpoint pubblici verificati; nessun board ATS ancora attivato in produzione.

## Scopo e distinzione

Greenhouse, Lever e SmartRecruiters sono piattaforme ATS utilizzate dalle singole aziende. Le rispettive API interrogano il board/site/company identifier di una singola azienda; non costituiscono un motore globale con tutte le offerte italiane.

Questo registro raccoglie soltanto identificativi verificati interrogando endpoint pubblici. Non è un'autorizzazione generale alla redistribuzione dei contenuti: la disponibilità tecnica dell'endpoint e il diritto di pubblicare gli annunci su un aggregatore terzo sono due verifiche distinte.

## Board verificati — snapshot 13/12/2026

| ATS | Azienda | Identificativo | Annunci totali osservati | Annunci Italia osservati | Stato |
|---|---|---|---:|---:|---|
| Greenhouse | Datadog | `datadog` | 405 | 2 | Endpoint verificato; termini di redistribuzione da verificare |
| Greenhouse | Airbnb | `airbnb` | 179 | 3 | Endpoint verificato; termini di redistribuzione da verificare |
| Lever | Sysdig | `sysdig` | 37 | 6 | API pubblica verificata; documentazione Lever consente scraping dei posting pubblicati da terzi |
| SmartRecruiters | Everience | `EVERIENCE` | 25 | 25 | Solo posting pubblici con `destination=PUBLIC`; termini di redistribuzione da verificare |

I conteggi sono fotografie del momento della verifica, non valori garantiti. I dettagli tecnici e gli ID dei posting campione sono nel file `data/ats-board-registry.json`.

### Endpoint verificati

- Greenhouse Datadog: `https://boards-api.greenhouse.io/v1/boards/datadog/jobs`
- Greenhouse Airbnb: `https://boards-api.greenhouse.io/v1/boards/airbnb/jobs`
- Lever Sysdig: `https://api.lever.co/v0/postings/sysdig?mode=json`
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

Il registro iniziale è pronto. Il passo successivo è implementare il fan-out ATS con cache/refresh controllato e health status per board, dopo aver chiuso il gate sui termini di redistribuzione. Il pilot Jobicy è separato e documentato in `docs/19-BACKEND-5.0.17-JOBICY.md`.
