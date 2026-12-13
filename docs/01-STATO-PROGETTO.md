# 01 — Stato del progetto

Data di aggiornamento: 13 dicembre 2026  
Portale: https://jobnow.altervista.org/

## Stato versioni

| Versione | Stato documentato | Note |
|---|---|---|
| 5.0.11 | Baseline precedente | Versione di riferimento prima della patch 5.0.12. |
| 5.0.12 | Installazione confermata | Correzioni layout risultati: form sopra riepilogo, rimozione sort selector, provider status compatto, toolbar Distanza/Data, preservazione Job Alert e saved jobs. |
| 5.0.13 | Pacchetto preparato | Ulteriore compattezza, Job Alert spostato nella riga dei filtri, modifica link Iubenda. Non assumere installata. |
| 5.0.14 | Pacchetto preparato; screenshot successivo mostra 60 annunci | Interventi su fonte nella toolbar, rimozione messaggi ridondanti, spaziature, navbar e quota locale. La verifica live completa non è documentata. |
| 5.0.15 | Pacchetto preparato | Conteggio accanto ai badge provider e selezione multipla delle fonti. Installazione non confermata. |

## Stato funzionale osservato

- Nell'ultimo screenshot fornito si vedono 60 annunci visualizzati e 60 caricati, con 20 annunci per ciascuna fonte CareerJet, Jooble e Adzuna.
- Il layout mostra sidebar filtri, colonna centrale risultati e sidebar destra per annunci salvati e avvisi email.
- Il filtro Fonte multiplo è stato implementato nel pacchetto 5.0.15, ma non è ancora confermato live.
- Il filtro Distanza non esegue un calcolo geografico affidabile: le opzioni a raggio erano disabilitate e la logica precedente si basava sulla località testuale.
- La geolocalizzazione browser ricava la città da coordinate GPS via reverse geocoding; le coordinate non vengono mantenute nel payload finale della ricerca.
- Il Job Alert è presente nell'interfaccia; la verifica end-to-end di sottoscrizione, conferma email e invio worker resta da completare.

## Provider

Provider attualmente osservati: CareerJet, Jooble, Adzuna.

Indeed: l'utente riferisce che l'accesso API è stato approvato. Non sono stati ancora acquisiti in questo repository i dettagli dell'API approvata, lo schema, le policy, le quote o le credenziali. Stato: da integrare dopo audit tecnico e legale.

Altre fonti sono da valutare singolarmente: accesso API ufficiale, autorizzazione, copertura geografica, condizioni di riuso, limiti, qualità dei dati e modalità di attribuzione.

## Problemi aperti prioritari

1. Link footer "Cerca lavoro": l'utente continua a riferire che non sono cliccabili. Un test browser automatizzato del 13 dicembre ha invece cliccato con successo tutti e quattro i link e ha verificato la navigazione alle directory. Il problema non è quindi riprodotto nell'ambiente di test; serve riproduzione nel browser/dispositivo dell'utente o acquisizione di console/DOM/CSS effettivi.
2. Completare il filtro distanza con coordinate affidabili e inclusione dei comuni entro il raggio.
3. Confermare installazione e collaudo live 5.0.15.
4. Verificare che il limite giornaliero locale sia disattivato nel flusso completo dell'aggregatore, senza aggirare limiti esterni e senza rimuovere pacing o limiti totali.
5. Integrare Indeed e pianificare altre fonti tramite adapter indipendenti.
6. Implementare caricamento progressivo di 20 annunci per volta; chiarire se prima fase client-side sui risultati già caricati o paginazione lato server.
