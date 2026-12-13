# 01 — Stato del progetto

Data di aggiornamento: 13 dicembre 2026  
Portale: https://jobnow.altervista.org/

## Stato versioni

| Versione | Stato documentato | Note |
|---|---|---|
| 5.0.11 | Baseline precedente | Versione di riferimento prima della patch 5.0.12. |
| 5.0.12 | Installazione confermata | Correzioni layout risultati: form sopra riepilogo, rimozione sort selector, provider status compatto, toolbar Distanza/Data, preservazione Job Alert e saved jobs. |
| 5.0.13 | Pacchetto preparato | Ulteriore compattezza, Job Alert spostato nella riga dei filtri, modifica link Iubenda. |
| 5.0.14 | Ultima versione confermata osservata in produzione | Interventi su toolbar Fonte, stato ricerca, spaziature, navbar e limite giornaliero locale. |
| 5.0.15 | Pacchetto preparato dalla 5.0.14 | Conteggio accanto ai badge provider e selezione multipla delle fonti. Installazione live non confermata. |

## Stato funzionale osservato

- Nell'ultimo screenshot fornito si vedono 60 annunci visualizzati e 60 caricati, con 20 annunci per ciascuna fonte CareerJet, Jooble e Adzuna.
- Il layout mostra sidebar filtri, colonna centrale risultati e sidebar destra per annunci salvati e avvisi email.
- Il filtro Fonte multiplo è stato implementato nel pacchetto 5.0.15, ma non è ancora confermato live.
- Il filtro Distanza non esegue un calcolo geografico affidabile: le opzioni a raggio erano disabilitate e la logica precedente si basava sulla località testuale.
- La geolocalizzazione browser ricava la città da coordinate GPS via reverse geocoding; le coordinate non vengono mantenute nel payload finale della ricerca.
- Il Job Alert è presente nell'interfaccia; la verifica end-to-end di sottoscrizione, conferma email e invio worker resta da completare.

## Provider

Provider attualmente osservati: CareerJet, Jooble, Adzuna.

Indeed: l'utente riferisce che l'accesso API è stato approvato. La documentazione Indeed mostra OAuth client credentials e GraphQL `jobSearch`, ma segnala che l'app deve avere accesso al servizio `job-retrieval-service`. Occorre verificare il prodotto/servizio abilitato nell'app specifica prima di scrivere e attivare il connettore.

ATS candidati:
- Greenhouse Job Board API: annunci pubblici per singolo board token.
- Lever Postings API: annunci pubblicati per singolo site/azienda; non offre ricerca full-text globale.
- SmartRecruiters Posting API: ricerca di annunci pubblici per singolo company identifier.

Questi ATS non forniscono, con le API esaminate, un catalogo universale di tutte le aziende. Serve un registro curato di board/tenant verificati. LinkedIn e Monster non sono da integrare tramite scraping; eventuale accesso richiede un accordo scritto che autorizzi espressamente la redistribuzione/aggregazione.

## Audit dei sorgenti backend

Sono stati esaminati gli endpoint `api/jn-aggregate-search.php`, `api/jn-search.php` e il runtime incluso nella patch 5.0.14.

- Il runtime 5.0.14 ha un registro provider codificato per CareerJet, Jooble e Adzuna, con funzioni specifiche per readiness, request building e normalizzazione.
- L'endpoint aggregato richiede `api/jn-private/aggregate.php` e invoca `jn_aggregate_search()`.
- Il file `api/jn-private/aggregate.php` non è presente nei sorgenti/kit disponibili: l'orchestrazione non può essere modificata né collaudata end-to-end senza recuperarlo.
- Il runtime standalone caricato separatamente è più vecchio del runtime contenuto nella patch 5.0.14. Differisce anche nella gestione del limite giornaliero. Per lo sviluppo usare il runtime estratto dalla patch 5.0.14, non il file standalone.
- La configurazione `api/jn-private/config.php` contiene segreti e deve restare privata, intatta e fuori dal repository pubblico.

## Problemi aperti prioritari

1. Link footer "Cerca lavoro": l'utente continua a riferire che non sono cliccabili. Un test browser automatizzato ha cliccato con successo tutti e quattro i link, ma il problema utente resta aperto.
2. Completare il filtro distanza con coordinate affidabili e inclusione dei comuni entro il raggio.
3. Confermare installazione e collaudo live 5.0.15.
4. Verificare che il limite giornaliero locale sia disattivato nel flusso completo dell'aggregatore, senza aggirare limiti esterni e senza rimuovere pacing o limiti totali.
5. Recuperare `api/jn-private/aggregate.php` e verificare il servizio Indeed effettivamente approvato.
6. Integrare Indeed e ATS board-based con adapter indipendenti.
7. Implementare caricamento progressivo di 20 annunci per volta.
